# Logistics Tracking Integration: On-Demand Query, Code Mapping and State Convergence

> 物流轨迹查询集成：同步查询、快递编码映射与状态收敛

## Problem

订单详情页几乎都要展示物流轨迹。这看起来是个小功能，做起来却是一整套第三方集成问题：

1. 轨迹数据在快递公司 / 轨迹服务平台手里，系统必须调第三方接口才能拿到；
2. 每个快递公司在服务平台里有一个"编码"（如中通 `ZTO`、圆通 `YTO`），商城自己的快递公司表里存的是中文名，两边对不上就查不到；
3. 轨迹状态码各家不一致，前端不能直接展示原始码；
4. 轨迹查询接口按次计费、有限流，用户每次刷新都实查一次，成本和稳定性都撑不住；
5. 签名、鉴权、异常响应的格式都是第三方定义的，处理不好就是把"查询失败"当成"没有轨迹"展示给用户。

这一篇拆解这些问题：同步查询与订阅推送怎么选、快递编码映射怎么做、签名怎么算、第三方异常状态怎么收敛成自己系统的状态。

## Business Scenario

一个 B2C / 多商户商城的发货链路：

- 商家在后台发货，填写快递公司与运单号，系统落一条订单物流记录；
- 买家在订单详情、小程序、短信里点"查看物流"，系统实时向轨迹服务平台查询；
- 售后退款流程里，系统需要判断"包裹是否已签收""是否拒收退回"来决定退款节奏。

参考实现来自随商开源 Go 商城 [shsuishang/golershop](https://github.com/shsuishang/golershop)（LGPL-3.0），以下涉及该仓库行为的描述均已核对源码（`internal/logic/trade/order_logistics.go`、`internal/model/entity/order_logistics.go`、`internal/model/entity/express_base.go`），标注 **Recommended Design** 的部分是基于这些现状给出的设计方案，不代表任何已上线产品的既有能力。

## Why It Happens

物流集成做不好，通常不是接口调不通，而是下面几个环节想当然：

**编码映射靠名字。** 商城后台维护的快递公司是给人看的（中文名、官网、排序），轨迹平台要的是机器编码。最省事的做法是"用快递公司名称去匹配"，一旦商家手填了一个不在映射表里的名字，查询直接失败，而且失败点在用户下单几天后的物流页才暴露，排查成本很高。

**把轨迹查询当成免费无限接口。** 轨迹查询是第三方按次服务的接口，如果每次页面刷新都实查，热门订单一次售前咨询能打出几十次查询；高峰期限流被触发，物流页集体白屏。

**第三方状态码直接透传。** 轨迹平台的 `State` 是 0/1/2/3/4 的大类，`StateEx` 是细分扩展码（到达目的城市、快递柜签收、超时未更新……）。前端拿原始码画图标，每次平台新增一个码就多一种空白状态。

**签名算法抄错。** 这类平台的签名通常是 `md5(业务内容 + AppKey) → base64` 再 URL 编码，拼错一处（少了 URL 编码、md5 取了摘要字节而不是 hex 字符串）就是持续的 `DataSign 校验失败`，而且报错不会告诉你差在哪一步。

## Design

### 同步查询 vs 订阅推送

两种获取轨迹的模式，选型决定了后面所有设计：

| 维度 | 同步查询（on-demand） | 订阅推送（subscription push） |
| --- | --- | --- |
| 触发方式 | 用户看物流页时实时调第三方 | 发货时订阅，平台轨迹变更时回调商城 |
| 轨迹数据是否落库 | 通常不落库，每次实查 | 落库，本地有完整轨迹历史 |
| 第三方调用次数 | 与页面访问量成正比 | 与物流事件数成正比（少一个数量级） |
| 实现成本 | 低：一个查询函数 + 状态映射 | 高：订阅接口 + 回调鉴权 + 重试补偿 |
| 典型风险 | 限流、成本随流量增长 | 回调丢失需对账补偿、回调伪造需验签 |

golershop 的现状是同步查询模式：`OrderOnlineByJson` 在用户查询时实时调用轨迹平台接口，轨迹不落库。这是小规模下的合理选择；订单量上来后建议迁移到订阅推送 + 本地落库（见下文 **Recommended Design**）。

### 快递编码映射

**Example（golershop 现状）**：`express_base` 表同时预留了两个编码字段：

```go
type ExpressBase struct {
    ExpressId        uint   `json:"express_id"         ` // 快递编号
    ExpressName      string `json:"express_name"       ` // 快递名称
    ExpressPinyin    string `json:"express_pinyin"     ` // 快递编码
    ExpressPinyin100 string `json:"express_pinyin_100" ` // 快递公司100
    ExpressSite      string `json:"express_site"       ` // 快递官网
    ExpressIsFav     bool   `json:"express_is_fav"     ` // 是否常用
    ExpressOrder     uint   `json:"express_order"      ` // 快递排序:越小越靠前
    ExpressEnable    bool   `json:"express_enable"     ` // 启用状态(BOOL):0-禁用;1-启用
}
```

`ExpressPinyin` 存轨迹平台（快递鸟）编码，`ExpressPinyin100` 存快递 100 编码——即同一快递公司在不同轨迹平台下编码可能不同，映射表按"平台维度"各存一列，而不是全局一个编码字段。

查询入口 `ReturnLogistics` 按快递公司**名称**查 `express_base`，取 `ExpressPinyin` 作为 `shipperCode`：

```go
expressBase, err := dao.ExpressBase.FindOne(ctx, &do.ExpressBaseListInput{
    Where: do.ExpressBase{ ExpressName: returnTrackingName },
})
if expressBase == nil {
    return nil, gerror.New("系统中未配置该物流信息，请检查发货信息是否正确！")
}
```

这个"按名称反查"的路径是脆弱点：商家填的快递名与表内名称差一个字（"中通快递" vs "中通"），查询就失败。**Recommended Design**：发货时让商家从 `express_base` 下拉选择（持久化 `express_id`），物流单只存 `express_id`，查询时按主键取编码，从根上消灭名称匹配。

### 签名与请求组装

**Example（golershop 现状）**，快递鸟即时查询接口（RequestType `8002`）的签名算法：

```go
// Encrypt: md5(业务内容 + AppKey) 的 hex 字符串再 base64
func Encrypt(content, keyValue, charset string) (string, error) {
    if keyValue != "" {
        return base64Encode(md5Hash(content+keyValue, charset), charset)
    }
    return base64Encode(md5Hash(content, charset), charset)
}
```

请求参数组装：

```go
params := g.Map{}
appId := service.ConfigBase().GetStr(ctx, "kuaidiniao_e_business_id", "")
appKey := service.ConfigBase().GetStr(ctx, "kuaidiniao_app_key", "")

params["RequestData"] = urlEncoder(requestData, "UTF-8")  // 业务 JSON URL 编码
params["EBusinessID"] = appId
params["RequestType"] = "8002"                             // 即时查询指令
dataSign, err := Encrypt(requestData, appKey, "UTF-8")
params["DataSign"] = urlEncoder(dataSign, "UTF-8")         // 签名同样 URL 编码
params["DataType"] = "2"                                   // 2 = JSON
```

两个容易踩的点，源码里都能看到对应处理：

1. **参与签名的是原始业务内容**（`requestData`），不是 URL 编码后的内容——先签名后编码，顺序反了必然校验失败；
2. **md5 后取的是 hex 字符串**再整体 base64，不是对摘要字节直接 base64。

另一个值得写进 code review 检查单的细节：业务参数 JSON 是用 `fmt.Sprintf("{'OrderCode': '', 'shipperCode': '%s', ...}")` 拼出来的，单引号也不是严格 JSON。对接这种老接口时能跑通，但运单号一旦含特殊字符就会拼出非法报文。**Recommended Design**：用结构体 + `json.Marshal` 组装，再用序列化后的字符串签名，杜绝字符串拼接注入。

### 手机号后四位校验

隐私保护物流查询（运单号 + 收件人手机号后四位）已经是主流要求。golershop 的处理：

```go
phoneNumber := ""
if len(result.DaMobile) >= 11 {
    phoneNumber = result.DaMobile[7:11]   // 取手机号后 4 位
} else {
    return nil, gerror.New("收货信息中手机号填写错误")
}
```

手机号不足 11 位直接报错而不是降级查询——因为轨迹平台会校验后四位，传错等于查询必失败，提前失败并把错误指向"收货信息"比让用户看到"没有轨迹"更可诊断。

## Data Model / Flow

### 物流记录与查询的数据模型

`order_logistics`（发货记录）与轨迹查询相关的字段：

```go
type OrderLogistics struct {
    OrderLogisticsId    uint64 `json:"order_logistics_id"    ` // 订单物流编号
    OrderId             string `json:"order_id"              ` // 订单编号
    StockBillId         string `json:"stock_bill_id"         ` // 出入库单据id
    OrderTrackingNumber string `json:"order_tracking_number" ` // 物流单号 AIRWAY BILL number
    LogisticsTime       uint64 `json:"logistics_time"        ` // 发货时间
    LogisticsId         uint   `json:"logistics_id"          ` // 对应快递公司
    ExpressName         string `json:"express_name"          ` // 快递名称
    ExpressId           int    `json:"express_id"            ` // 快递编号
    // ... 收发联系方式字段略
    LogisticsEnable     bool   `json:"logistics_enable"      ` // 是否有效
}
```

注意它是**一个订单可以有多条物流记录**的结构（拆单发货、分包裹），订单维度的"是否全部发货"由上游判断——`Add`/`Edit` 落库后都会触发 `service.Order().CheckShippingComplete(ctx, orderId)` 复核发货完成状态：

```go
func (s *sOrderLogistics) Add(ctx context.Context, in *do.OrderLogistics) (lastInsertId int64, err error) {
    lastInsertId, err = dao.OrderLogistics.Add(ctx, in)
    if err != nil {
        return 0, err
    }
    service.Order().CheckShippingComplete(ctx, in.OrderId.(string))
    return lastInsertId, err
}
```

这个写法能工作，但把"订单状态推进"埋进了物流数据层，物流层的每一次写都隐式携带订单状态副作用。**Recommended Design**：状态收敛放在用例层（发货用例里"写物流单 → 复核发货完成"两步显式编排），数据层只做数据。

### 查询流程

```
买家请求物流页 (orderId)
    │
    ├─ 读 order_logistics：运单号 + 快递公司
    │
    ├─ express_base 按 ExpressName 反查 → ExpressPinyin (shipperCode)
    │        └─ 查不到 → 明确报错"未配置该物流信息"
    │
    ├─ 收货地址表取手机号 → 校验 ≥11 位 → 取后 4 位
    │
    ├─ 组装 RequestData(JSON) → DataSign = base64(md5hex(RequestData+AppKey))
    │        → RequestData/DataSign 均 URL 编码
    │
    ├─ POST 轨迹平台 → 响应 JSON
    │        ├─ State == 0 → 平台级失败，透出 Reason（配置错误/单号无效）
    │        └─ State ≥ 1 → StateEx → stateMap 映射为系统状态文案
    │
    └─ 返回 { shipperCode, logisticCode, state, stateEx, express_state, traces }
```

### 状态收敛：StateEx → 系统状态

**Example（golershop 现状）**，golershop 内置的状态映射表覆盖了大类码与细分扩展码：

```go
stateMap = map[string]string{
    "0":   "没有记录",
    "1":   "已揽收",
    "2":   "运输途中",
    "201": "到达目的城市",
    "202": "派件中",
    "211": "已投放快递柜或驿站",
    "3":   "已签收",
    "301": "正常签收",
    "302": "派件异常后最终签收",
    "304": "代收签收",
    "311": "快递柜或驿站签收",
    "4":   "问题件",
    "401": "发货无信息",
    "402": "超时未签收",
    "403": "超时未更新",
    "404": "拒收(退件)",
    "405": "派件异常",
    "406": "退货签收",
    "407": "退货未签收",
    "412": "快递柜或驿站超时未取",
}
```

映射时用的是 `StateEx`（细分码），查不到细分码则报"物流状态异常"而不是降级到大类：

```go
StateEx := logisticsInfo.Get("StateEx").String()
if stateMap[StateEx] == "" {
    return nil, gerror.New("物流状态异常")
}
```

这里有一个值得注意的取舍：**细分码带来的表达力与映射表完备性互为代价**。平台新增一个扩展码（如新的驿站形态），映射表没有收录，用户看到的就是异常。**Recommended Design**：`StateEx` 未收录时降级映射到大类 `State`（1/2/3/4），把细分文案作为附加信息透出——宁可展示粗一点，不要把"平台新增了一个码"变成用户可见的错误。

## Edge Cases

| 异常 | 触发条件 | golershop 现状处理 | 建议补充 |
| --- | --- | --- | --- |
| 快递公司未配置 | 名称反查 `express_base` 无命中 | 直接报错"系统中未配置该物流信息" | 发货入口约束 + 编码表维护告警 |
| 收货手机号不足 11 位 | 地址库数据质量差 | 报错"收货信息中手机号填写错误" | 发货前校验地址完整性 |
| 平台级失败 `State=0` | 单号无效 / 配置错误 / 计费问题 | 透出平台 `Reason` | 区分"配置错误"与"单号无效"给不同告警对象 |
| 细分码未收录 | 轨迹平台新增 StateEx | 报"物流状态异常" | 降级映射到大类 State |
| 高频查询 | 热门订单反复刷新 | 每次实查，无缓存/限流 | 结果缓存 + 用户级限流（见下） |

## Practical Notes

**成本与缓存。** 同步查询模式下，轨迹查询次数等于物流页访问量。**Recommended Design**：按 `(运单号, 最近轨迹时间)` 缓存查询结果，未签收订单 10–30 分钟刷新一次，已签收（State ≥ 3）订单视为终态直接缓存——签收后的包裹轨迹不会再变，这部分缓存命中率通常超过存量订单的一半。

**配置读取时机。** golershop 在每次查询时才从配置中心读 `kuaidiniao_e_business_id` / `kuaidiniao_app_key`（热更新友好），但注意配置项缺失时读到的是空字符串，签名会退化成"无 key 摘要"，表现为持续的签名校验失败。集成凭证要加启动期校验：缺失即拒绝启动该集成模块，而不是等第一笔查询失败。

**两条编码列的现实意义。** `ExpressPinyin` 与 `ExpressPinyin100` 并存说明"换轨迹服务商"是真实会发生的事。发货单落库时把"当时用的服务商 + 该服务商编码"一起存下来，切换服务商后历史订单仍能按原服务商查询，而不是全量迁移编码。

**售后与轨迹状态的联动边界。** "已签收""拒收(退件)""退货签收"这些状态是退款、售后流程的输入。用同步查询模式支撑售后判断意味着：售后节点每次都要实查第三方。**Recommended Design**：售后流程消费的轨迹状态走订阅推送落库的本地状态表，页面展示才走实时查询——把"钱相关"的判断建立在本地可重放的数据上，而不是每一次外部调用上。

**排查步骤（查不到轨迹时的固定顺序）。**

1. 商家后台确认发货记录：运单号是否抄错、快递公司是否选对；
2. 查 `express_base`：该快递公司是否启用、对应服务商编码列是否有值；
3. 查配置：EBusinessID / AppKey 是否配置、是否欠费；
4. 手动组一次请求（同样的签名算法）看平台原始响应：`State=0` 时读 `Reason`，多数问题在这一步定位；
5. 仍无轨迹时确认发货时间——揽收前的单号在平台侧本来就查不到，属正常状态而非故障。

## Summary

- 物流轨迹集成的核心复杂度不在 HTTP 调用，而在**编码映射、状态收敛、成本控制**三件事；
- 同步查询（on-demand）实现成本低、适合起步；订阅推送（subscription push）把第三方调用量降一个数量级，是订单规模上来后的必选项，迁移前提是发货单落库时保存"服务商 + 编码"快照；
- 快递编码映射表按服务商维度各存一列，发货入口用下拉选择持久化 `express_id`，不要让名称匹配成为查询失败的根因；
- 签名算法牢记"先签名后编码"，业务报文用结构化序列化组装，凭证缺失在启动期暴露；
- 第三方状态码必须收敛为自己的状态集合，细分码查不到时降级到大类，不要让平台新增码变成用户可见错误；
- 展示用的轨迹可以实时查，售后退款等资金判断必须建立在本地落库、可重放的轨迹数据上。

---

本文整理自随商商城项目和企业电商研发实践；文中 golershop 行为描述基于公开仓库源码核对（[shsuishang/golershop](https://github.com/shsuishang/golershop)，LGPL-3.0，仅作技术参考），标注 **Recommended Design** 的内容为设计方案示例。轨迹平台接口细节以其官方文档为准。
