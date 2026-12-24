# 支付云核心本体

这六份是支付云（qtcloud-pay）的**核心本体**：一个实体一份，写成元云（qtcloud-meta）的本体子集，可直接载入元云作事实准入的尺子。

| 本体 | 实体 | 锚点前缀 | 识别字段 | 文件 |
|------|------|---------|---------|------|
| 账户 | 账户 | `MDM-PA-` | `customer_id` | [account.yaml](account.yaml) |
| 优惠券 | 优惠券 | `MDM-PC-` | `coupon_id` | [coupon.yaml](coupon.yaml) |
| 代金券 | 代金券 | `MDM-PV-` | `voucher_id` | [voucher.yaml](voucher.yaml) |
| 订单 | 订单 | `MDM-PO-` | `order_id` | [order.yaml](order.yaml) |
| 交易 | 交易 | `MDM-PT-` | `transaction_id` | [transaction.yaml](transaction.yaml) |
| 术语 | 术语 | `MDM-PD-` | `name` | [term.yaml](term.yaml) |

## 从哪来

字段取自 app `qtcloud-pay` 的接口参考（`docs/api-reference/`：accounts、coupons、vouchers、orders、reconciliation、index）与计费规则（`docs/user-guide/billing.md`）；代金券的状态与生命周期另参 [voucher/index.md](../voucher/index.md)。

## 怎么用

本体写进元云后住在桶里：`ontology/{slug}.yaml`；该实体的事实住在 `golden/{slug}/{mdm_id}.json`，倒排索引 `golden/{slug}/index.json`，外部符号对齐在 `mapping/{source_sys}/{source_id}.json`。

写入用 `qtcloud-meta ontology update <本体.yaml>`（要身份云令牌），提交事实用 `qtcloud-meta golden create <记录.json…> --entity <slug>`。接口只读公开、写要令牌，路径按实体分片。

## 两条口径（已定）

- **金额一律整数分**：事实层字段名带 `_cents`、值为整数分（`balance_cents`、`amount_cents`、`threshold_cents`、`balance_after_cents`）。元只出现在 API 边界与对账导出，不写进黄金记录。
- **券状态词二选一尚未收敛**：接口参考写 `used`（已使用），代金券规范写 `redeemed`（已核销），二词同义。接口当前值 `used` 已随 0.1.0 冻结，事实层沿用它，收敛成一个词放到接口下一版。本条与上面金额口径都在元云的「术语」黄金记录里各有一条。

## 已有的事实

「术语」这一实体已录入 27 条黄金记录：券类型、券状态、交易类型、适用范围、订单业务范围、结算方式、四条系统级计费规则（抵扣顺序、同类型多券取力度最大、代金券先于余额、代金券不找零），以及金额单位与状态词同义两条口径。账户、优惠券、代金券、订单、交易这五个实体本身尚无记录——它们等支付云的实际账本数据进来。

## 边界

- 代金券与优惠券不是一回事：优惠券是抵扣规则（按比例或门槛算），代金券是固定面值的钱；余额是账户的资金投影。三者在结算里的先后由计费规则给，不由券自身决定。
- 契约里的金额校验（最多两位小数、正数）属接口层，不在本体里写；本体只管字段存在、类型、枚举与必填。
