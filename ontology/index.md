# 支付云核心本体

支付云的本体按三个中心组织。每份本体写成元云（qtcloud-meta）的本体子集，可直接载入元云作事实准入的尺子。

## 商品中心

卖什么、多少钱。

| 本体 | 实体 | 锚点前缀 | 识别字段 | 文件 |
|------|------|---------|---------|------|
| 商品 | 商品 | `MDM-PG-` | `product_id` | [product.yaml](product.yaml) |

## 价格规则

钱怎么算：抵扣顺序、券的力度与适用范围。

| 本体 | 实体 | 锚点前缀 | 识别字段 | 文件 |
|------|------|---------|---------|------|
| 价格规则 | 价格规则 | `MDM-PR-` | `name` | [pricing-rule.yaml](pricing-rule.yaml) |
| 优惠券 | 优惠券 | `MDM-PC-` | `coupon_id` | [coupon.yaml](coupon.yaml) |

## 交易中心

钱怎么动：账户、订单、代金券、流水、渠道。

| 本体 | 实体 | 锚点前缀 | 识别字段 | 文件 |
|------|------|---------|---------|------|
| 账户 | 账户 | `MDM-PA-` | `customer_id` | [account.yaml](account.yaml) |
| 订单 | 订单 | `MDM-PO-` | `order_id` | [order.yaml](order.yaml) |
| 代金券 | 代金券 | `MDM-PV-` | `voucher_id` | [voucher.yaml](voucher.yaml) |
| 交易 | 交易 | `MDM-PT-` | `transaction_id` | [transaction.yaml](transaction.yaml) |
| 渠道 | 渠道 | `MDM-PX-` | `name` | [channel.yaml](channel.yaml) |

## 横向：术语

三个中心共用的标准枚举与系统级规则，单独一份本体承载。

| 本体 | 实体 | 锚点前缀 | 识别字段 | 文件 |
|------|------|---------|---------|------|
| 术语 | 术语 | `MDM-PD-` | `name` | [term.yaml](term.yaml) |

## 从哪来

- **契约是权威**：`packages/quanttide-pay-toolkit/tests/fixtures/`（`order.json`、`status.json`、`ledger.json`、`money.json`）——订单的支付面字段、状态枚举、渠道状态映射都以它为准。
- 接口面：app `qtcloud-pay` 的 `docs/api-reference/`（accounts、coupons、vouchers、orders、reconciliation、index）。
- 业务面：`docs/user-guide/billing.md`（计费规则）；商品与价格另见 lite 的 `src/data/catalog.ts`（与契约同源）。
- 代金券的状态与生命周期见 [voucher/index.md](../voucher/index.md)。

## 怎么用

这九份本体的 `domain` 都是 `pay`（元云自己的三份是 `meta`）。本体按域+实体两级存放：`pay/ontology/{slug}.yaml`；该实体的事实住在 `pay/golden/{slug}/{mdm_id}.json`，倒排索引 `pay/golden/{slug}/index.json`，外部符号对齐在 `pay/mapping/{source_sys}/{source_id}.json`。

写入用 `qtcloud-meta ontology update <本体.yaml>`（要身份云令牌，目标由文件内的 `domain` 与 `slug` 决定），提交事实用 `qtcloud-meta golden create <记录.json…> --entity <slug> --domain pay`。读面公开、写面要令牌：`GET /domains/pay/ontology/{slug}`、`GET /domains/pay/golden/{slug}`。

## 三条口径（已定）

- **金额一律整数分**：事实层字段名带 `_cents`、值为整数分（`amount_cents`、`balance_cents`、`threshold_cents`、`balance_after_cents`）。元只出现在 API 边界与对账导出，不写进黄金记录。
- **券状态词尚未收敛**：接口参考写 `used`（已使用），代金券规范写 `redeemed`（已核销），二词同义；接口当前值 `used` 已随 0.1.0 冻结，事实层沿用它，收敛放到接口下一版。
- **订单字段以契约为准**：契约里订单没有 `scope`（那是接口的参数），归属范围落在商品的 `scope` 上；订单带支付面 `payment_status`、`channel`、`channel_txn_id`。

这三条在元云的「术语」黄金记录里各有一条。

## 已有的事实

- **商品**：上架三件（`course-ai-programming` 9900 分、`bundle-ai-programming-vip` 99900 分、`service-vip-upgrade` 90000 分），来自契约与 lite catalog。
- **术语**：38 条——券类型、券状态、交易类型、适用范围、订单业务范围、结算方式、订单状态、支付状态、渠道，四条系统级计费规则（抵扣顺序、同类型多券取力度最大、代金券先于余额、代金券不找零），以及金额单位、券状态同义、订单字段口径三条。
- **尚未有记录**：账户、优惠券、代金券、订单、交易、价格规则、渠道七个实体——它们等支付云的实际账本与规则数据进来。

## 边界

- 代金券与优惠券不是一回事：优惠券是抵扣规则（按比例或门槛算），代金券是固定面值的钱；余额是账户的资金投影。三者在结算里的先后由价格规则给，不由券自身决定。
- 契约里的金额校验（小数即拒、整数分）属接口层，本体只管字段存在、类型、枚举与必填。
