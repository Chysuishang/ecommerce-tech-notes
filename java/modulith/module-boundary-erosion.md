# Java Modular Monolith: Where the Domain Boundaries Erode

按业务域分包是模块化单体的第一步，但只有目录结构是远远不够的。这篇文档讨论一个在商城项目里反复出现的问题：包分好了，改一个下单逻辑却仍然要动十几个类，事务越滚越大，最后代码变成"目录是模块化的、运行时是一个大泥球"。

文中对某公开商城项目（`shsuishang/modulithshop`，LGPL-3.0）的代码结构做了只读观察，用来说明现象；这些是**公开仓库当前结构的客观记录，不是随商产品实现，也不是推荐做法**。所有建议方案均标注 **Recommended Design** 或 **Example**。

## Problem

一个 Java 商城服务按业务域拆了包：`trade`（交易）、`pay`（支付）、`pt`（商品）、`account`（账户）、`shop`（店铺）、`invoicing`（开票）、`marketing`（营销）、`sys`（系统）等。目录看着很干净。但打开交易域的核心下单类，会看到另一番景象：

- 单个 `OrderServiceImpl.java` 有 2699 行，直接注入了 35 个以上的 `Repository` / `Service` 字段；
- 它的 `import` 横跨 11 个域：`trade`、`pt`、`common`、`pay`、`invoicing`、`shop`、`account`、`admin`、`sys`、`core`、`marketing`；
- 类里有 15 处 `@Transactional`，覆盖 `add` / `cancel` / `setPaidYes` / `shipping` / `receive` / `replaceAdd` 等几乎全部写操作。

现象是：**边界停在目录层，没有进入代码层和事务层**。上线两年后，任何订单相关的改动都在这一个类里发生，域之间的依赖没有任何机制阻止，模块化的收益被逐步抵消。

这是模块化单体最常见的失败方式——它比"一开始就是单体"更隐蔽，因为目录结构给人一种已经解耦的错觉。

## Business Scenario

商城的"提交订单"从来不是一个域内操作。即使业务上把它归入交易域，一次下单实际会碰到：

| 动作 | 涉及域 | 典型写入 |
| --- | --- | --- |
| 计算购物车、校验商品 | `pt`（商品）、`trade`（购物车） | 读商品/规格、读购物车 |
| 扣减积分 | `account`（账户资源） | 更新用户积分 |
| 生成订单号 | `sys`（系统序列） | 序列递增 |
| 落订单主子表 | `trade` | 订单、订单项、收货地址 |
| 生成库存单据 | `pt` / 库存 | 出库单、出库明细 |
| 使用优惠券 | `marketing` | 券核销 |
| 开票信息 | `invoicing` | 发票记录 |
| 后续支付 | `pay` | 支付单、消费记录 |

一次用例天然跨越 7—8 个域。如果把这些动作全部塞进交易域的一个 `@Transactional` 方法，技术上能跑通，测试环境也不出错，但代价是：所有域的表被同一个事务绑定，任何一个域的实现变化都可能影响下单主链路。

## Why It Happens

### 1. 包结构不是编译期边界

在同一个 Maven 模块里，`import com.xxx.pt.repository.ProductItemRepository` 的成本为零。IDE 可以一键生成依赖，编译器不会报错，Code Review 也很难逐条拦。没有约束时，开发者自然选择"最近的路径"——直接注入对方域的 `Repository`，而不是通过对方的领域服务。

公开仓库的 `OrderServiceImpl` 中就存在这种模式：交易域的下单类直接持有商品、库存、支付、开票、营销等多个域的 `Repository`。这不是某个人写错了，而是缺少结构性约束的必然结果。

### 2. 共享数据库 + 大事务，把耦合固化下来

把跨域写放进一个 `@Transactional(rollbackFor = Exception.class)`，好处是强一致、出错全回滚，实现最省事。缺点是事务边界等于整个用例：

- 事务持有时间长，数据库连接和行锁占用久；
- 任何一个远程/慢操作（如开票、通知）都被拖进事务；
- 域的边界被事务边界"焊死"——想单独复用某个域的逻辑，发现它根本无法脱离这个大事务存在。

### 3. 数据所有权没有归属

当 A 域可以直接 `update` B 域的表，就没人能保证"B 域的表只有 B 域写"。时间一长，同一张表有多个写入方，字段语义逐渐漂移，任何字段变更都要全局搜索才能确认影响范围。

### 4. 领域服务退化成事务脚本

`add()` 方法本身只有几行：调用 `userCartService.checkout(in)` 拿到结果，再交给 `addOrder(out)`。真正的工作全在 `addOrder` 这个大的私有方法里：读积分、按配置校验积分价值、扣积分、生成订单号、写主子表、建库存单据……它是典型的"事务脚本"，而不是拥有明确职责的领域服务。

## Design

下面是一套在**不拆成微服务**的前提下，把模块化单体边界立起来的做法。核心是三道边界：编译期包边界、数据所有权边界、事务边界。

### 边界一：编译期包边界（Recommended Design）

用架构测试把"域之间不能随意 import"变成构建失败，而不是靠人自觉。规则放到单元测试里，每次 `mvn test` 自动执行。

### 边界二：数据所有权边界（Recommended Design）

每张表有且只有一个归属域，只有该域的 `Repository` 可以写。其他域要读，走该域暴露的只读查询出口，返回 DTO 而不是实体；要改，走该域的领域服务方法，而不是直接改表。

### 边界三：事务边界（Recommended Design）

一个事务只包住**一个聚合**的写。跨域一致性不靠一个大事务，而靠领域事件 + 最终一致；对必须同步成功的关键路径，用流程管理器（Saga / Process Manager）显式编排，每一步有独立事务和补偿动作。

### 域所有权规则表（Recommended Design）

| 规则 | 允许 | 禁止 |
| --- | --- | --- |
| 同域内调用 | `Service` → 本域 `Repository` | 跨域直接注入 `Repository` |
| 跨域读 | 对方域门面返回只读 DTO | 直接读对方域的表 / 返回实体 |
| 跨域写 | 调用对方域服务方法 / 发领域事件 | 直接 `update` 对方域的表 |
| 事务范围 | 单聚合写 | 一个事务跨多个域写 |
| 依赖方向 | 上层编排层依赖各域 | 域之间双向依赖 |

## Data Model / Flow

### 域所有权表（Example）

下表是**建议的**所有权划分示例，不是对任何现有产品的描述。前缀和归属可以按项目调整，关键是"一表一主"。

| 表前缀 | 归属域 | 唯一写入方 |
| --- | --- | --- |
| `order_*` | `trade` | `trade` 的订单仓储 |
| `product_*` / `stock_*` | `pt` | 商品/库存仓储 |
| `consume_*` / `pay_*` | `pay` | 支付仓储 |
| `user_resource_*` | `account` | 账户资源服务 |
| `invoice_*` | `invoicing` | 开票服务 |
| `voucher_*` / `activity_*` | `marketing` | 营销服务 |

### 下单流程切分（Recommended Design）

把"大事务"拆成"同步事务 + 领域事件"的关键路径：

```
提交订单
  │
  ├─ [事务 A: trade 聚合]  校验购物车 → 落订单主子表 → 库存预占(同域接口)
  │
  ├─ 发布 OrderCreated 事件
  │     ├─ → account 域：扣积分（独立事务）
  │     ├─ → marketing 域：核销优惠券（独立事务）
  │     ├─ → invoicing 域：生成发票记录（独立事务）
  │     └─ → 通知 / 日志（独立事务）
  │
  └─ 返回下单成功（订单已创建，权益异步收敛）
```

拆分的前提是接受"短暂不一致"：订单已创建但积分还没扣完。对多数商城这是可接受的，需要用状态机（如订单处于 `PROCESSING`）和补偿任务收敛。支付回调这类必须强一致的关键点，仍可用单域内事务保证（见已发布的 `api/payment-callback/`）。

## Example

以下三段代码都是 **Example**，用于说明落地方式，不是从任何现有项目复制。

### 1. 编译期边界测试（ArchUnit）

```java
// Example: src/test/java/.../ArchitectureBoundaryTest.java
@AnalyzeClasses(packages = "com.example.mall", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureBoundaryTest {

    // 规则一：域之间禁止直接依赖对方的 repository 包
    @ArchTest
    static final ArchRule NO_CROSS_DOMAIN_REPOSITORY =
        noClasses()
            .that().resideInAPackage("..trade..")
            .should().dependOnClassesThat()
            .resideInAPackage("..pt.repository..")
            .because("跨域写入必须走对方领域服务，不能直连仓储");

    // 规则二：只有本域可以依赖本域 repository
    @ArchTest
    static final ArchRule REPOSITORY_CONFINED_TO_OWN_DOMAIN =
        classes().that().haveSimpleNameEndingWith("Repository")
            .should().onlyBeAccessed().byClassesThat()
            .resideInAPackage("..trade..")
            .because("一张表只有一个归属域可写");

    // 规则三：领域服务不依赖 Web 层
    @ArchTest
    static final ArchRule NO_SERVICE_TO_CONTROLLER =
        noClasses().that().resideInAPackage("..service..")
            .should().dependOnClassesThat().resideInAPackage("..controller..");
}
```

规则一针对的正是上文观察到的现象：下单类直接注入商品/库存仓储。加上这条测试后，新增的跨域依赖会在 CI 阶段直接失败。

### 2. 跨域门面（只读出口）

```java
// Example: 商品域暴露的只读门面，返回 DTO 而非实体
public interface ProductQueryFacade {
    SkuSnapshotDTO getSkuForOrder(String skuId);
}

@Service
public class ProductQueryFacadeImpl implements ProductQueryFacade {
    private final ProductItemRepository productItemRepository;

    public ProductQueryFacadeImpl(ProductItemRepository repo) {
        this.productItemRepository = repo;
    }

    @Override
    public SkuSnapshotDTO getSkuForOrder(String skuId) {
        ProductItem item = productItemRepository.get(skuId);
        // 只返回下单需要的字段，屏蔽商品域内部实体结构
        return new SkuSnapshotDTO(item.getSkuId(), item.getTitle(), item.getPrice());
    }
}
```

交易域依赖 `ProductQueryFacade` 接口，不依赖 `ProductItemRepository`。商品域内部怎么改表结构，只要 DTO 契约不变，就不影响下单方。

### 3. 事务拆分（伪代码）

```java
// Example: 应用编排层，职责是编排，不是承载领域逻辑
public OrderAddOutput submitOrder(CheckoutInput in) {
    // 事务 A：只写订单聚合
    Order order = orderDomainService.create(in);          // @Transactional 在 domainService 内部

    // 发布领域事件，各域在独立事务中处理自己的写
    eventPublisher.publish(new OrderCreatedEvent(order.getId(), in.getUserId()));

    return OrderAddOutput.from(order);
}

// 每个监听方各自一个事务，互不绑定
@EventListener
public void on(OrderCreatedEvent event) {
    accountService.deductPoints(event.getUserId(), event.getPoints()); // account 域事务
}
```

对比"改之前"：`add()` → `addOrder()` 一个 `@Transactional` 里串起积分、配置、主子表、库存单据。改之后：编排层不持有事务注解，事务下沉到各域服务，跨域通过事件收敛。

## Edge Cases

- **跨域读不能返回实体**：一旦把对方域的实体 return 出来，调用方就会直接访问其字段甚至延迟加载关联，等于把对方域的内部结构暴露出去。一律返回不可变 DTO（`SkuSnapshotDTO` 这类快照对象）。
- **循环依赖**：A 域调 B 域、B 域又调 A 域时，注入式调用会形成环路。用领域事件把其中一条边改成异步，打破环。例如"订单创建 → 扣库存"同步，"库存不足 → 取消订单"用事件补偿。
- **异步收敛失败**：积分扣减失败、优惠券核销失败，需要一个重试 + 补偿机制（本地消息表 / 事务消息），并让订单状态反映"处理中"，不能让用户以为已经完全成功。
- **支付回调乱序**：见 `api/payment-callback/payment-callback-idempotency.md`，幂等边界应画在被支付对象上，而不是回调流水上。这个原则在拆分事务后依然成立。
- **必须强一致的场景**：不是所有跨域写都能异步。资金类操作宁可保留局部大事务或引入 Saga，也不要用"发了事件就当成功"。

## Practical Notes

1. **不要一上来拆微服务**。包边界和事务边界都没立住时拆微服务，只会把一个大泥球变成跨网络的大泥球，还额外背上分布式事务的复杂度。先把模块内聚做好。
2. **渐进式改造**：第一步先加架构测试（如上面的 ArchUnit 规则），卡住"新增"的跨域依赖；第二步逐个抽出跨域门面，把现有直连替换掉；第三步才动事务边界。切勿一次性大重构。
3. **事务拆分按风险排序**：先拆只读操作和通知类（无一致性风险），再拆积分、优惠券这类可补偿的写，最后才考虑库存和支付这种关键路径。
4. **保留一层薄的编排层**：跨域流程需要有人负责串起来。这层应该薄——只做编排与事件发布，不承载业务规则，否则它会变成新的上帝类。
5. **用测试守住边界**：架构测试和普通单元测试一样进 CI，规则变更要 review。边界一旦没有人守，半年内就会退化。

## Summary

- 按业务域分包是必要但不足的一步；目录模块化不等于代码模块化，更不等于事务模块化。
- 观察到的失败模式很具体：一个 2699 行的下单类，注入 35+ 跨域依赖，15 个大事务，把 11 个域的逻辑焊在一个类里。
- 立住三道边界：编译期包边界（ArchUnit）、数据所有权边界（一表一主）、事务边界（单聚合 + 事件收敛）。
- 改造要渐进：先用测试卡住新增依赖，再抽门面，最后拆事务；不要跳过模块内聚直接上微服务。

边界的价值不在"看起来整齐"，而在于让改动的影响范围可预测。这才是模块化单体相对单体的真正收益。

---

本文整理自随商商城项目和企业电商研发实践。文中关于 `shsuishang/modulithshop` 的结构描述来自其公开源码（[仓库地址](https://github.com/shsuishang/modulithshop)，LGPL-3.0），仅作现象引用，未复制其代码，也不代表随商产品实现。
