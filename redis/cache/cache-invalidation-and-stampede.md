# Redis Cache Invalidation and Stampede Protection

商城里最容易被缓存坑到的，不是"要不要加缓存"，而是"写了之后怎么办"和"过期那一瞬间怎么办"。前者决定用户能不能看到刚改的数据，后者决定数据库会不会在热点 key 过期的瞬间被打穿。

本文用两类读多写少的数据——系统配置和后台菜单——把这两个问题拆开。文中的"公开仓库现状"指 golershop（LGPL-3.0）这份公开代码里可以观察到的写法，用来说明问题类型；它不是推荐值，也不代表某个已上线产品的最佳实践。真正可落地的部分统一标注为 **Recommended Design** 或 **Example**。

## Problem

两类故障在商城上线后反复出现：

1. **改了不生效**：运营在后台关掉一个支付渠道、调整一条菜单，前端过很久还是旧数据。查数据库是对的，查缓存是旧的。
2. **过期即打穿**：一个高频访问的 key 到期，同一瞬间几百个请求全部回源查库，数据库连接数打满，接口耗时从毫秒级跳到秒级。

这两类问题看着不相干，根子都在缓存策略缺失：写路径没有明确的失效动作，读路径没有并发回源的控制。

## Business Scenario

| 数据 | 读特征 | 写特征 | 写错之后的后果 |
| --- | --- | --- | --- |
| 系统配置（支付开关、订单流程、默认图片） | 几乎每个请求都读 | 后台偶尔改 | 全站看到错误开关，可能影响交易 |
| 后台菜单 | 每次渲染后台页面都读 | 权限调整时改 | 用户看到越权或失效菜单项 |
| 验证码 | 登录/下单时读 | 每次生成 | 多实例部署下校验随机失败 |

共同点：读的频率远高于写，但写的正确性是强要求——配置写错一次，影响面覆盖全站。

## Why It Happens

### 现象一：进程内缓存的失效只覆盖了单进程

golershop 的配置服务用了一个进程内的 map 做缓存：

```go
// 公开仓库现状：internal/logic/sys/config/config.go
var Registry map[string]*entity.ConfigBase = make(map[string]*entity.ConfigBase)

func (s *sConfigBase) Get(ctx context.Context, id any) (config *entity.ConfigBase, err error) {
    if value, ok := Registry[id.(string)]; ok {
        config = value
    } else {
        list, err = s.Gets(ctx, id) // 回源查库
        if len(list) > 0 {
            config = list[0]
            Registry[config.ConfigKey] = config // 回填
        }
    }
    return config, err
}

// Edit / Save / Remove 里都有：
delete(Registry, in.ConfigKey.(string)) // 写后失效
```

写后失效的方向是对的，问题在于 **map 是进程内的**。服务以多副本部署时，实例 A 改了配置，只删掉了 A 自己内存里的条目；实例 B、C 的 `Registry` 里还是旧值，而且没有任何机制通知它们。请求被负载均衡随机打到 B，就读到旧配置。这类脏读在单实例测试环境永远复现不出来。

另外 `Get` 里对入参做了 `id.(string)` 类型断言，调用方必须传字符串 key；传整数会直接 panic。这是进程内缓存常见的"约定脆弱"问题——缓存的正确性依赖调用方遵守一个没有编译期约束的约定。

### 现象二：Redis 缓存写了但从不失效，key 还写死了

菜单服务掉了另一条路：用 GoFrame 的 `gcache` 挂 Redis 适配器，并用 `GetOrSetFuncLock` 防击穿。

```go
// 公开仓库现状：internal/logic/admin/menu/menu.go
var (
    cachePreKey   = "menu_base"
    cacheDuration = time.Hour
    redisAdapter  = gcache.NewAdapterRedis(g.Redis())
    cache         = gcache.NewWithAdapter(redisAdapter)
)

func (s *sMenu) GetMenu(ctx context.Context, id uint) (out *entity.MenuBase, err error) {
    var (
        cacheKey  = "menu_base|" + "1001"       // ① key 写死
        cacheFunc = func(ctx context.Context) (interface{}, error) {
            var menu *entity.MenuBase
            err = dao.MenuBase.Ctx(ctx).Where(do.MenuBase{MenuId: id}).Scan(&menu) // ② 按入参查
            return menu, err
        }
    )
    v, err := cache.GetOrSetFuncLock(ctx, cacheKey, cacheFunc, time.Hour) // ③ 单飞回源
    ...
    err = v.Scan(&out)
    return out, nil
}
```

三处独立的问题：

- **① key 写死**：`cacheKey` 是常量 `"menu_base|1001"`，`id` 入参没有进 key。第一次有人查菜单 1001，结果被缓存到这个固定 key；之后再查任意 id，都会命中同一个 key，直接返回 1001 的数据，`cacheFunc` 根本不会执行。缓存 key 没有覆盖全部影响结果的入参，就会串数据——这是比"改了不生效"更严重的错误。
- **写路径不失效**：`Add` / `Edit` / `Remove` 三个方法只调用 DAO 写库，没有任何 `cache.Remove`。菜单改了，缓存里的旧值要等 TTL 到期（1 小时）才消失。
- **声明与实现不一致**：`cachePreKey`、`cacheDuration` 声明了却没用上，TTL 直接写的 `time.Hour`。死变量本身无害，但它暗示这段代码是"写着写着放下的"，写路径被遗漏就不意外了。

`GetOrSetFuncLock` 这一步本身是对的——它用进程内的单飞（singleflight 语义）保证同一个 key 在同一时刻只有一个协程回源，其余请求等待结果。但它挡不住"key 设计错"和"写后不失效"。

### 现象三：声明了 Redis 适配器，实际用的却是内存

验证码服务同样声明了 Redis 适配器：

```go
// 公开仓库现状：internal/logic/shopsuite/captcha/captcha.go
redisAdapter = gcache.NewAdapterRedis(g.Redis())
cache        = gcache.NewWithAdapter(redisAdapter)
```

但真正存取验证码的是 `base64Captcha.DefaultMemStore`——一个进程内内存存储。声明的 `cache` 从头到尾没被用到。单实例下自洽，多实例 + 无会话保持时，A 实例生成的验证码拿到 B 实例校验，必然失败。这类"声明了分布式能力，实际还是进程内"的情况，比完全没做缓存更难排查。

## Design

**Recommended Design**——缓存策略按三条规则设计，优先级从高到低：

1. **key 覆盖全部入参**：任何会影响结果的变量都必须进 key。key 构造集中在一个函数里，不散落在业务代码里手写字符串。
2. **写后失效（cache-aside）**：写路径更新数据库成功后删除对应缓存，不做"更新缓存"。删除比更新更安全——并发写时更新缓存容易把旧值写回去，删除只是让下一次读重新加载。
3. **分层防击穿**：第一层用单飞锁挡住同进程并发回源；第二层用逻辑过期让热点 key 永不过期；第三层用多级缓存（进程内 + Redis）挡住 Redis 抖动。

关于"进程内缓存还是 Redis"的选择：

| 维度 | 进程内 map | Redis |
| --- | --- | --- |
| 多副本一致性 | 天然不一致，需广播失效 | 天然共享 |
| 读延迟 | 极低（无网络） | 有网络往返 |
| 重启丢失 | 是，冷启动全部回源 | 否 |
| 适合的数据 | 极小、变更极少、可容忍短暂不一致 | 绝大多数共享配置与业务数据 |

进程内缓存只适合作为 Redis 之前的"一级缓存"，且必须接受短暂不一致；把它当作唯一缓存承载共享配置，在多副本部署下必然出问题。

## Data Model / Flow

缓存 key 采用统一结构，避免手写拼接：

```
<业务域>:<对象>:<主键>[:<维度>]
```

**Example** 的 key 规范：

| 数据 | key | TTL | 失效触发 |
| --- | --- | --- | --- |
| 系统配置 | `cfg:<config_key>` | 10m + 随机抖动 | 配置 Edit/Save/Remove |
| 菜单 | `menu:base:<menu_id>` | 1h + 随机抖动 | 菜单 Add/Edit/Remove |
| 验证码 | `captcha:<captcha_key>` | 5m | 校验通过后立即删除 |

读流程（cache-aside）：

```
请求 → 构造 key → 读缓存
  ├─ 命中 → 反序列化 → 返回
  └─ 未命中 → 单飞锁内回源查库 → 写缓存（带 TTL）→ 返回
```

写流程：

```
写请求 → 更新数据库（事务提交）
  → 删除缓存 key
  → 返回
```

顺序必须是"先库后缓存"。先删缓存再写库，中间窗口里另一个请求读到的旧值会回填缓存，脏数据重新存活一个 TTL。

## Example

**Example**——把菜单缓存的三处问题一次修掉。key 由入参构造、写路径失效、读路径单飞：

```go
// Example: menu cache with correct key, invalidation and singleflight
package menu

import (
    "context"
    "fmt"
    "math/rand"
    "time"

    "github.com/gogf/gf/v2/frame/g"
    "github.com/gogf/gf/v2/os/gcache"
)

var menuCache = gcache.NewWithAdapter(gcache.NewAdapterRedis(g.Redis()))

// key 集中构造：入参 menuId 必须进 key
func menuKey(menuId uint) string {
    return fmt.Sprintf("menu:base:%d", menuId)
}

// TTL 加随机抖动，避免同批 key 同时过期造成雪崩
func ttlWithJitter(base time.Duration) time.Duration {
    return base + time.Duration(rand.Intn(300))*time.Second
}

func (s *sMenu) GetMenu(ctx context.Context, id uint) (*entity.MenuBase, error) {
    key := menuKey(id)
    v, err := menuCache.GetOrSetFuncLock(ctx, key, func(ctx context.Context) (interface{}, error) {
        var menu *entity.MenuBase
        err := dao.MenuBase.Ctx(ctx).WherePri(id).Scan(&menu)
        return menu, err
    }, ttlWithJitter(time.Hour))
    if err != nil {
        return nil, err
    }
    var out *entity.MenuBase
    if err = v.Scan(&out); err != nil {
        return nil, err
    }
    return out, nil
}

func (s *sMenu) Edit(ctx context.Context, in *do.MenuBase) (int64, error) {
    affected, err := dao.MenuBase.Edit(ctx, in.MenuId, in)
    if err != nil {
        return 0, err
    }
    // 写后失效：库成功后删缓存
    _, err = menuCache.Remove(ctx, menuKey(uint(gconv.Uint(in.MenuId))))
    return affected, err
}
```

防击穿的第二种做法——逻辑过期，让热点 key 物理上永不过期，把"过期"变成一个业务字段：

```go
// Example: logical expiry, hot key never physically expires
type CacheEntry struct {
    ExpireAt int64       `json:"expire_at"` // Unix 秒
    Data     interface{} `json:"data"`
}

func getHotConfig(ctx context.Context, key string) (interface{}, error) {
    v, _ := cfgCache.Get(ctx, key)
    if v.IsEmpty() {
        // 冷启动：单飞回源并写入一个逻辑过期的条目
        return loadAndSet(ctx, key, time.Hour)
    }
    var entry CacheEntry
    if err := v.Scan(&entry); err != nil {
        return nil, err
    }
    if time.Now().Unix() < entry.ExpireAt {
        return entry.Data, nil // 未过期，直接返回旧值
    }
    // 已逻辑过期：抢到锁的协程回源刷新，其余请求继续用旧值
    if acquired := tryRefreshLock(ctx, key); acquired {
        defer releaseRefreshLock(ctx, key)
        go loadAndSet(ctx, key, time.Hour) // 异步刷新，不阻塞当前请求
    }
    return entry.Data, nil
}
```

Redis 连接配置用占位符，仓库里不出现真实地址与凭据：

```yaml
# Example: Redis connection, placeholders only
redis:
  default:
    address: "YOUR_REDIS_HOST:6379"
    db: 0
    pass: "your-password"
    maxActive: 16
    idleTimeout: "30m"
```

## Edge Cases

- **删缓存失败**：数据库已提交、缓存删除失败，会留下脏值直到 TTL。可靠做法是删除失败进重试队列，或给缓存 key 带版本号——写入时递增版本，旧 key 自然读不到。TTL 是最后一道兜底，不能因为没有队列就不设 TTL。
- **穿透（查不存在的数据）**：一个不存在的 id 每次都穿透到库。对这类 key 缓存一个空值（短 TTL，如 60s），或用布隆过滤器在入口挡掉。
- **雪崩**：大量 key 在同一时刻过期。给 TTL 加随机抖动（如基准 1 小时 + 0～300 秒），把过期时间打散。
- **单飞只防单进程**：`GetOrSetFuncLock` 是进程内锁，多副本部署时每个副本仍可能各自回源一次。热点程度高时，配合逻辑过期或分布式锁；能接受"每副本一次回源"的话，进程内单飞已经够用。
- **进程内缓存的失效广播**：如果保留一级进程内缓存，写后需要通知所有副本清理。可用 Redis Pub/Sub 广播失效消息，或给进程内缓存设很短 TTL（秒级）换取最终一致。
- **批量失效**：按前缀删一类 key 时避免 `KEYS`（阻塞主线程），用 `SCAN` 游标分批删除；更优的做法是给 key 带业务版本号，整批切换版本而不是逐条删。

## Practical Notes

- **先写清 key 规范，再写缓存代码**。key 是一次性的决定，写错了后期迁移成本极高。`menu_base|1001` 这种硬编码，本质是跳过了"key 由谁构造"这一步。
- **写路径和读路径要成对审查**。代码评审时看到 `GetOrSetFuncLock`，就去找对应的写方法有没有 `Remove`；只加读缓存不加写失效，是最常见的遗漏。
- **别把声明当实现**。声明了 Redis 适配器却用内存存储，比明确用内存更危险——看声明会以为已经支持多实例。缓存能力要从实际存取路径判断。
- **进程内缓存只做一级**。它的定位是给 Redis 挡流量，不是替代 Redis。多副本部署下把它当唯一缓存，脏读只是时间问题。
- **配置项要有"发布"语义**。支付开关这类影响交易的变更，失效失败应当可见（告警 + 重试），而不是静默等 TTL。
- **TTL 必须有**。即使做了写后失效，也要保留 TTL 作为兜底，防止删除失败导致脏数据永久驻留。

## Summary

1. 缓存 key 必须覆盖全部影响结果的入参，集中构造，禁止手写常量——写死 key 会串数据，比不生效更严重。
2. 写后失效采用 cache-aside：先更新数据库，再删除缓存；删除优于更新，TTL 作为兜底。
3. 击穿防护分三层：进程内单飞挡并发、逻辑过期挡热点、多级缓存挡 Redis 抖动；单飞只防单进程，多副本要心里有数。
4. 进程内缓存只适合做一级缓存，承担共享配置的唯一缓存会在多副本下产生脏读。
5. 声明与实现要一致：写了 Redis 适配器就要真的走 Redis，否则多实例下的失败最难排查。

---

本文整理自随商商城项目和企业电商研发实践。文中涉及的公开代码现象仅用于说明问题类型，事实以对应仓库源码为准。
