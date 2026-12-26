---
id: delivery
title: 4. 配送规划与跟踪
sidebar_position: 5
---

# 4. 配送规划与跟踪

## 先理清两个概念

- **运单（waybill）= 一票货**。是谁的货、从哪到哪、多重多大。
- **配送（delivery）= 一趟车**。哪台车、走什么路线、装了哪些运单。

一趟车可以装多张运单，这就是整车（FTL）业务的核心。把运单分配到车上的过程叫**装载规划**。

根据你的业务模式，有两条路径：

- **[4A 自营装载规划](#4a-自营装载规划)** —— 货已经是你的，你自己排车
- **[4B 报价 → 支付 → 下单 → 跟踪](#4b-报价--支付--下单--跟踪)** —— 给客户报价收款，系统自动排车

---

## 4A 自营装载规划

需要 `delivery.planning` 套餐功能。

### 前置准备

调用规划接口需要四个 UUID：

| 参数 | 含义 | 怎么获取 |
|---|---|---|
| `origin_unit_id` | 发车网点 | `GET /api/organization-units`（只列出已填写地址的网点） |
| `service_id` | 本次跑车用的整车服务 | **后台复制** |
| `service_area_id` | 服务区域 | **后台复制** |
| `vehicle_type_id` | 车型 | **后台复制** |

:::caution 已知限制
目前只有 `origin_unit_id` 有开放的查询接口，另外三个需要从后台管理页面复制。这些值对你的组织来说是**固定配置**，取一次存在你自己的配置里即可，不需要每次调用都查。
:::

### 第 1 步：试算能不能装下（可选）

```http
POST /api/load-planning/fit-check
```

```json
{
  "waybill_ids": ["uuid-1", "uuid-2"],
  "vehicle_type_id": "uuid-vehicle"
}
```

`vehicle_type_id` 和 `delivery_id` 至少给一个。这一步**不创建任何数据**，纯试算，用来回答"这批货一辆这种车装不装得下"。

传 `delivery_id` 时，会把这趟配送已有的货一起算进去，车型默认用该配送的车型。`waybill_ids` 最多 500 个 UUID，不存在或不属于你组织的 ID 会被忽略。

返回的主要字段：

| 字段 | 说明 |
|---|---|
| `status` | `fits`（全部装下）、`partial`（只装下一部分）、`none`（一件都装不下）、`unusable`（装箱引擎无法评估这批货）、`no_cargo`（没有任何带尺寸的包裹可算） |
| `metrics` | 装载指标：`total_units` / `loaded_units` / `unplaced_units`（件数）、`volume_util` / `weight_util`（0–1 的容积 / 载重利用率）等。`no_cargo` 时为 `null` |
| `cargo` | 参与试算的货物总量：`units`、`weight_kg`、`volume_m3` |
| `problems` | 没法参与计算的包裹，每项带 `waybill_no`、`package_no` 和 `reason`（`missing_dimensions` 缺尺寸、`missing_weight` 缺重量、`suspect_units` 尺寸疑似按米填写） |

### 第 2 步：让系统给出分车方案

```http
POST /api/load-planning/split
```

```json
{
  "action": "propose",
  "waybill_ids": ["uuid-1", "uuid-2", "uuid-3"],
  "vehicle_type_ids": ["uuid-small-truck", "uuid-big-truck"],
  "objective": "fewest_vehicles",
  "keep_recipient_together": true
}
```

| 字段 | 说明 |
|---|---|
| `waybill_ids` | 要排的运单 UUID，最多 500 个。不存在或不属于你组织的 ID 会被忽略 |
| `vehicle_type_ids` | 可用车型，最多 10 种 |
| `objective` | `fewest_vehicles`（默认，车次最少）或 `smallest_vehicles`（车型最小） |
| `max_vehicles` | 最多用几台车，不超过 20 |
| `keep_recipient_together` | 同一收件人的货尽量装同一台车 |

返回按车型分好的组。**这一步仍然什么都不创建**，你可以拿着方案给调度员确认，或者改一改再提交。

### 第 3 步：确认方案，生成配送

```http
POST /api/load-planning/split
```

```json
{
  "action": "accept",
  "origin_unit_id": "uuid-origin",
  "service_area_id": "uuid-area",
  "service_id": "uuid-ftl-service",
  "groups": [
    { "vehicle_type_id": "uuid-big-truck", "waybill_ids": ["uuid-1", "uuid-2"] },
    { "vehicle_type_id": "uuid-small-truck", "waybill_ids": ["uuid-3"] }
  ]
}
```

**每个 group 创建一趟配送**（最多 20 个 group），并自动计算装载方案。返回：

```json
{
  "deliveries": [
    { "id": "uuid", "deliveryNo": "D-000123", "vehicleTypeId": "uuid", "waybillCount": 2, "planned": true }
  ]
}
```

`planned: false` 表示配送已创建但装载方案没算出来，可以稍后重新计算，不影响发车。

:::note 服务端会重新校验
`accept` 不会盲信你提交的分组，会重新检查：同一张运单不能出现在两个组里、运单不能已经被其他配送占用、车型必须仍然存在。中途失败时已创建的配送会被自动回滚，不会留下半截数据。
:::

常见错误（装载规划几个接口通用）：

| `error` | HTTP | 含义 |
|---|---|---|
| `invalid_json` | 400 | 请求体不是合法 JSON |
| `validation_failed` | 400 | 参数校验失败（如 ID 不是 UUID、超出数量上限），`details` 里有具体字段 |
| `invalid_groups` | 422 | 分组为空，或同一运单出现在多个组 |
| `waybills_assigned` | 409 | 有运单已经被其他配送占用了，刷新后重新排 |
| `no_vehicle_type` | 422 | 车型不存在 |
| `no_cargo` | 422 | 这些运单里没有任何带尺寸的包裹可以排，`problems` 列出缺数据的包裹（试算接口不报错，而是返回 `status: "no_cargo"`） |
| `load_planning_unavailable` | 503 | 装箱引擎暂时不可用，按 `Retry-After` 响应头指示的秒数重试 |
| `create_failed` | 500 | 创建失败，已回滚 |

### 第 4 步：查看装载方案

```http
GET /api/load-planning/deliveries/{id}/plan
```

`{id}` 是上一步返回的配送 `id`。

| 字段 | 说明 |
|---|---|
| `plan` | 当前的装载方案，从没算过时为 `null` |
| `freshness` | `fresh`（方案与配送当前的货和车型一致）、`stale`（之后货或车型变过，方案已过期）、`missing`（还没有方案） |
| `staleReason` | `stale` 时的原因，如 `inputs_changed`、`no_vehicle_type`；否则为 `null` |
| `problems` | 没法参与计算的包裹，格式同试算接口 |

### 派车

:::caution 已知限制
指派司机和指派分包商目前**没有开放接口**，需要在后台操作。
:::

### 配送状态

`pending`、`ready_for_pickup`、`assigned`、`in_transit`、`delivered`、`failed`、`cancelled`

注意这里是英式拼写 `cancelled`（双 l）。

---

## 4B 报价 → 支付 → 下单 → 跟踪

面向"给终端客户报价卖运力"的场景。整条链路 7 个接口，**都不受套餐限制**。

除第 1 步外，所有接口都需要 `X-Sender-Account-Id` 这个 header，见[鉴权章节](./authentication.md#x-sender-account-id模式-b-必读)。

```mermaid
flowchart LR
    r["地址解析<br/>取得经纬度"] --> q["报价"] --> m["查支付方式"] --> p["支付"] --> o["自动生成<br/>运单与配送"] --> t["跟踪"]
```

### 第 1 步：报价

```http
POST /api/quotes
```

`X-Sender-Account-Id` 在这一步**可以不带** —— 用于"先报价、后确认客户是谁"的场景。不带时报出来的是无主报价。

```json
{
  "api_key": "ak_example000000",
  "nonceStr": "1771545600000",
  "sign": "...",
  "request_id": "cart-8821",
  "pickup":   { "address": "123 Sukhumvit Rd, Bangkok", "lat": 13.7398, "lng": 100.5601 },
  "delivery": { "address": "456 Nimman Rd, Chiang Mai", "lat": 18.7953, "lng": 98.9670 },
  "items": [
    { "qty": 2, "length_cm": 100, "width_cm": 80, "height_cm": 60, "weight_kg": 25 }
  ],
  "service_type": "ftl_transport",
  "addons": []
}
```

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `pickup` / `delivery` | object | 是 | 起止地址，见下 |
| `items` | array | 是 | 货物明细，至少 1 项 |
| `request_id` | string | 否 | **你自己的关联 ID**，原样回传。不传会自动生成 |
| `service_type` | string | 否 | `ftl_transport`（默认）或 `ltl_transport` |
| `cargo_notes` | string | 否 | 货物备注 |
| `addons` | array | 否 | 增值服务，每项 `{ "key": "..." }` |

可选字段 `service_ids`（uuid 数组，至少 1 项）：只按你自己的这几个服务（以及绑定到它们的承运方）报价。不传时按 `service_type` 的所有服务报价。

可选字段 `include_cost`（boolean）：设为 `true` 时，响应多一个 `cost` 字段，即你的组织要付给中标服务所属卖家的成本价。请求带了 `X-Sender-Account-Id` 时这个字段会被忽略。报价结果要给客户看时**不要设置它**。

**地址对象**：

| 字段 | 类型 | 必填 |
|---|---|---|
| `address` | string | 是 |
| `lat` / `lng` | number | **是** |
| `country` / `province` / `district` / `postal_code` / `phone` | string | 否 |

:::danger 坐标必填，报价永远不会替你做地理编码
这是刻意设计的。地址解析器总会返回点什么 —— 兜底会给你一个**省中心点**。如果报价接口在后台偷偷地理编码，一个模糊地址就会被静默地按错误的行程定价，而你完全不知道。

所以请先调[地址解析](./address.md)，拿到 `confidence` 和 `source`，**由你决定**这个匹配够不够好再来报价。
:::

**`items` 每一项**：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `qty` | number | 是 | 件数，正整数 |
| `length_cm` / `width_cm` / `height_cm` | number | 是 | 尺寸（cm），必须 > 0 |
| `weight_kg` | number | 是 | 单件重量（kg），必须 > 0 |
| `volume_m3` | number | 否 | 体积 |
| `stackable` | boolean | 否 | 能否堆叠 |
| `fragile` | boolean | 否 | 是否易碎 |
| `flipable` | boolean | 否 | 装车时能否翻面 |
| `name` / `notes` | string | 否 | 名称 / 备注 |
| `image_urls` | array | 否 | 图片 |

:::note 不要自己传总重量、总体积
总量由服务端从 `items` 推导。装载率也不是请求参数 —— 能不能装下是由 3D 装箱算法实际排一遍决定的，比按百分比预留余量更接近真实装车情况。
:::

**响应**：

```json
{
  "quotation_id": "uuid",
  "request_id": "cart-8821",
  "vehicle": { "type": "4_wheel_truck", "max_payload_kg": 1000 },
  "vehicles": null,
  "estimated_total": 4500.00,
  "currency": "THB",
  "expires_at": "2026-09-23T10:30:00Z",
  "breakdown": [
    { "kind": "base", "amount": 4200.00 },
    { "kind": "addon", "key": "tail_lift", "amount": 300.00 }
  ]
}
```

报价**默认有效期 30 分钟**（`expires_at`）。

`cost`：`{ "amount": 3800.00, "currency": "THB" }`（`currency` 为 ISO 4217 代码），即你的组织要付给中标服务所属卖家的金额；没有卖家中标时为 `null`。只有用你组织自己的 key 且设置了 `include_cost` 时才返回，带 `X-Sender-Account-Id` 的调用永远不会返回。

当货物装不进任何单台车时，会返回**多车组合**报价：`vehicle` 为 `null`，`vehicles` 列出每台车及其价格和分配到的货，`estimated_total` 是各车价格之和：

```json
{
  "vehicle": null,
  "vehicles": [
    { "vehicle_type": "Trailer", "price": 8000.00, "items": [{ "name": "旋转门", "qty": 8 }] },
    { "vehicle_type": "6_wheel_truck", "price": 5000.00, "items": [{ "name": "旋转门", "qty": 4 }] }
  ],
  "estimated_total": 13000.00
}
```

所以**客户端必须同时处理 `vehicle` 和 `vehicles` 两种情况**。

**报价错误**：

| `error` | HTTP | 含义 |
|---|---|---|
| `missing_required_field` | 400 | 参数校验失败，`detail` 里有具体字段 |
| `forbidden` | 403 | 带了 `X-Sender-Account-Id`，但这个客户账号不属于你的组织 |
| `unsupported_route` | 422 | 这条线路没有配置可用服务 |
| `no_vehicle_fits` | 422 | 没有车（也没有多车组合）装得下，`detail` 说明原因 |
| `unsupported_addon` | 422 | 请求了不支持的增值服务 |
| `load_planning_unavailable` | 503 | 装箱引擎暂时不可用，按 `Retry-After` 响应头指示的秒数重试 |
| — | 500 | 服务端内部错误，可稍后重试 |

错误响应形如：

```json
{ "error": "no_vehicle_fits", "detail": "no_vehicle_fits: weight_over, volume_over", "request_id": "cart-8821" }
```

### 第 2 步：查询报价

列出某个客户的全部报价（倒序）：

```http
GET /api/quotes
```

**没有任何查询参数** —— 客户由 `X-Sender-Account-Id` 决定。每条记录带 `delivery` 字段，未支付时为 `null`。

查单条：

```http
GET /api/quotes/{id}
```

```json
{
  "id": "uuid",
  "status": "active",
  "expires_at": "2026-09-23T10:30:00Z",
  "estimated_total": 4500.00,
  "currency": "THB",
  "breakdown": [
    { "kind": "base", "amount": 4200.00 },
    { "kind": "addon", "key": "tail_lift", "amount": 300.00 }
  ],
  "snapshot": {},
  "delivery": null,
  "created_at": "2026-09-23T10:00:00Z"
}
```

:::caution 读取无主报价会"认领"它
第 1 步不带 `X-Sender-Account-Id` 报出来的价是无主的。**谁第一个读它，它就归谁**（前提是仍然 `active` 且未过期）。`GET /api/quotes/{id}` 和 `GET /api/quotes/{id}/payment-methods` 都算"读"。之后只有这个客户账号能查看、支付、取消它。

支付和取消**不会**认领 —— 对还没被认领的报价直接支付或取消会返回 `403 {"error":"forbidden"}`，必须先读一次。

不属于你的报价一律返回 `404 {"error":"not_found_or_forbidden"}`。
:::

`breakdown` 与报价响应里的格式相同：每项 `{ kind, key?, amount }`，`kind` 为 `base`（运费，多车组合时每台车一条）或 `addon`（增值服务，带 `key`）。

`GET /api/quotes/{id}` 的响应**不包含 `provider`**，与创建报价（`POST /api/quotes`）的响应一致：由谁承运不对客户公开。

`snapshot` 是报价时的请求和价格，只包含下面这些字段（报价里没有的字段不会出现）：

| 字段 | 含义 |
|---|---|
| `request_id` | 报价时传入的 `request_id` |
| `pickup`、`delivery` | 报价时的取货地址和送货地址（注意：这里的 `delivery` 是地址，不是顶层表示运单的 `delivery` 字段） |
| `items` | 报价时的货物 |
| `addon_keys` | 请求的增值服务 |
| `addons` | 每项增值服务的价格，`{ key, amount }` |
| `base_amount` | 运费 |
| `is_composition` | 是否为多车组合 |
| `composition` | 多车组合时每台车一条：`{ vehicleType, cost, items }`，`cost` 是这台车的运费 |

不要依赖这张表之外的字段。

### 第 3 步：查可用支付方式

渲染收银台之前调它，不要硬编码支付方式列表：

```http
GET /api/quotes/{id}/payment-methods
```

```json
{
  "methods": [
    { "name": "flashpay", "modes": ["qr", "deeplink", "wechat_applet"], "available": true },
    { "name": "bank_transfer", "modes": ["manual_transfer"], "available": false,
      "unavailable_reason": "no_bank_account_available" }
  ],
  "default": "flashpay"
}
```

`name` 是 `flashpay`、`bank_transfer` 或 `wallet`。金额取自报价本身，不从 query 传。

不可用的方式会**带原因返回而不是被隐藏**，建议置灰并显示原因。`unavailable_reason` 取值：`not_configured`、`no_bank_account_available`、`insufficient_balance`、`currency_unsupported`、`no_sender_account`、`unavailable`。

可用性只是参考值，最终以支付时的结果为准。

### 第 4 步：支付（这一步才真正下单）

```http
POST /api/quotes/{id}/pay
```

```json
{ "type": "qr" }
```

| 字段 | 说明 |
|---|---|
| `type` | `qr`（默认）、`app`、`bank_transfer` 或 `wallet` |
| `bank_code` | `type` 为 `app` 时指定银行 |

:::tip 这一步会创建订单
调用它会**自动创建运单和配送**，然后才发起收款。这个操作是**幂等**的 —— 重复调用不会重复下单。

这就是 B 模式和 A 模式汇合的地方：从这里开始，货在系统里的形态和你自己建单推进来的完全一样。
:::

**响应字段是 camelCase**，按支付方式不同：

```json
// type: "qr"
{ "type": "qr", "paymentId": "uuid", "tradeNo": "FP123456",
  "qrImage": "data:image/png;base64,...", "qrRawData": "00020101...",
  "qrExpireTime": "...", "deliveryId": "uuid" }

// type: "app"
{ "type": "app", "paymentId": "uuid", "tradeNo": "FP123456",
  "appUrl": "https://...", "deliveryId": "uuid" }

// type: "bank_transfer"
{ "type": "bank_transfer", "paymentId": "uuid", "referenceCode": "REF123",
  "account": { "bank_name": "...", "account_number": "...", "account_name": "..." },
  "amount": 4500, "currency": "THB", "expiresAt": "...", "deliveryId": "uuid" }

// type: "wallet"
{ "type": "wallet", "paymentId": "uuid", "balance": 12000, "deliveryId": "uuid" }
```

**`deliveryId` 就是后面跟踪要用的订单号，请存下来。**

钱包支付是同步扣款并立即派单，其他方式需要等收款回调确认。

**支付错误**：

| `error` | HTTP | 含义 |
|---|---|---|
| （说明文字） | 400 | `type` 不是 `qr`、`app`、`bank_transfer`、`wallet` 之一 |
| `forbidden` | 403 | 这个报价不属于该客户，或还没被认领 |
| `not_found` | 404 | 报价或订单不存在 |
| `payment_method_not_allowed` | 409 | 该支付方式不被允许，`allowed` 字段列出可用的 |
| `no_bank_account_available` | 409 | 银行转账：当前没有能收这笔款的收款账户，请换一种支付方式 |
| `not_payable` | 409 | 报价/订单当前状态不可支付（已过期、已支付等） |
| `insufficient_balance` | 409 | 钱包余额不足 |
| `flashpay_not_configured` | 503 | 组织未配置支付网关 |
| `exchange_rate_not_configured` | 503 | 报价币种无法换汇 |
| `pay_failed` | 500 | 发起支付失败 |

### 第 5 步：取消

```http
POST /api/quotes/{id}/cancel
```

无请求体（除签名字段）。返回：

- `{"status":"quote_canceled"}` —— 取消的是尚未支付的报价
- `{"status":"order_canceled"}` —— 已生成待付款订单，取消的是订单

已是终态时返回 `409 {"error":"already_terminal","status":"..."}`。`status` 是当前状态：取消报价时是报价状态（如 `canceled`、`expired`），取消订单时是订单的付款状态（如 `paid`、`canceled`）。

### 第 6 步：跟踪订单

```http
GET /api/orders/{id}/tracking
```

:::caution
`{id}` 是**配送 ID**（支付响应里的 `deliveryId`，或报价详情里的 `delivery.id`），**不是报价 ID**。
:::

订单还没进入可跟踪状态时，返回 **HTTP 200** 加一个简单对象：

```json
{ "state": "awaiting_payment" }
```

可能是 `awaiting_payment`（还没付款）或 `awaiting_3pl`（已付款，正在向承运方下单）。

:::tip
客户端要**先判断有没有 `state` 字段**，有就说明还不能跟踪，不要直接当成完整的跟踪对象解析。
:::

可跟踪时返回：

```json
{
  "provider": "lalamove",
  "external_order_id": "LLM-123",
  "status": "in_transit",
  "driver": { "name": "Somchai", "phone": "0812345678", "photo_url": "https://..." },
  "vehicle": { "plate": "1กข1234", "model": "Toyota", "photo_url": null },
  "current_location": { "lat": 13.7563, "lng": 100.5018 },
  "stops": [
    { "address": "...", "lat": 13.75, "lng": 100.5, "status": "completed", "completed_at": "2026-09-23T09:00:00Z" }
  ],
  "eta_pickup_at": "2026-09-23T08:30:00Z",
  "eta_delivery_at": "2026-09-23T11:00:00Z",
  "pod": { "photo_urls": [], "signature_url": null, "delivered_at": null },
  "fetched_at": "2026-09-23T09:05:00Z"
}
```

- `provider` 是 `lalamove`、`deliveree` 或 `internal`。自有车队时 `external_order_id` 是空字符串，`stops` 是空数组 `[]`，`vehicle`、`current_location`、两个 ETA 和 `pod` 都是 `null`，只有 `status` 和 `driver`（还没派司机时为 `null`）有内容。
- `stops[].status`：`pending`、`arrived`、`completed`、`failed`。
- **跟踪状态** `status`：`pending`、`assigning_driver`、`driver_assigned`、`picked_up`、`in_transit`、`delivered`、`canceled`、`failed`。注意这里是美式拼写 `canceled`（单 l）。

其他返回：`403 {"error":"forbidden"}`（订单不属于该客户，或不是通过报价下的单 —— 只有报价生成的订单能用这个接口跟踪）、`404 {"error":"not_found"}`。

:::note 轮询建议
服务端对结果有 5 秒缓存，所以比 5 秒更密的轮询没有意义。建议**每 10 秒轮询一次**，直到状态变成 `delivered`、`canceled` 或 `failed`。
:::

### ID 格式不对、服务端出错时

报价和订单接口路径里的 `{id}` 是 UUID。传入格式不对的 `{id}`（如 `/api/quotes/abc`）时，当作不存在处理，返回该接口原有的 404：

| 接口 | 返回 |
|---|---|
| `GET /api/quotes/{id}`、`GET /api/quotes/{id}/payment-methods` | `404 {"error":"not_found_or_forbidden"}` |
| `POST /api/quotes/{id}/pay`、`POST /api/quotes/{id}/cancel`、`GET /api/orders/{id}/tracking` | `404 {"error":"not_found"}` |

身份校验仍然在前：签名不对、或 `X-Sender-Account-Id` 不属于你的组织时，先返回 401 / 403。

下面三个接口出现服务端内部错误时，返回带错误码的 JSON，可稍后重试：

| 接口 | 返回 |
|---|---|
| `GET /api/quotes/{id}` | `500 {"error":"get_failed"}` |
| `POST /api/quotes/{id}/cancel` | `500 {"error":"cancel_failed"}` |
| `GET /api/orders/{id}/tracking` | `500 {"error":"tracking_failed"}`（包括承运方接口出错） |

### 报价状态

`active`、`accepted`（已支付下单）、`canceled`、`expired`

## 读取价格表（只读）

想在自己的系统里展示或核对报价依据，可以读取组织的价格表：**服务**加上它们的**价格表**（`GET /api/rate-cards`）。服务在 TMS 的 **设置 → 服务** 里配置，接口只读。

```http
GET /api/services
GET /api/services/{id}
```

列表按名称排序，唯一的筛选参数是 `type`（如 `ltl_transport`、`ftl_transport`）。每个服务带一个 `selector`：系统按它的 `conditions` 决定一张运单用不用这个服务，所有条件都满足才算选中。

```json
[
  {
    "id": "uuid",
    "name": "泰国陆运 ≤30kg",
    "type": "ltl_transport",
    "pricing_method": "rate_card",
    "minimum_spend": 0,
    "selector": {
      "id": "uuid",
      "name": "泰国陆运 ≤30kg",
      "priority": 0,
      "conditions": [
        { "field": "route_id", "operator": "equals", "value": "route-uuid" },
        { "field": "chargeable_weight", "operator": "less_than_or_equal", "value": 30 }
      ]
    }
  }
]
```

例如按重量分档的线路：每一档是一个服务，条件是线路（`route_id`，即 `GET /api/waybill-routes` 列出的运单路线）加一个计费重量区间，各档的价格在对应的价格表里。

| 情况 | 返回 |
|---|---|
| 服务没有选择条件（可以指定使用；没有任何选择条件命中的运单也会用它，排在默认服务之前） | `selector` 为 `null` |
| `{id}` 不是你组织的服务（包括其他组织的服务、格式不对的 id） | `404 {"error":"Service not found"}` |

用 Node SDK 的话，2.15.0 起可以调 `client.services.list()` 和 `client.services.get(id)`。

每个服务还带 `is_active`：`true` 是正常使用的服务，`false` 是已停用的服务（见下面的[改、删、停用服务](#改删停用服务)）。

### 按客户类型读价格、试算

按客户类型定价时（价格表指定了客户类型 `sender_account_type`，即寄件人账户类型的 key，如 `wholesale`），可以只看某一类客户的价格表，也可以在还没有这个客户时试算这一类客户的运费。

`GET /api/rate-cards` 加 `sender_account_type` 参数，只返回这个客户类型自己的价格表：

```http
GET /api/rate-cards?sender_account_type=wholesale
```

`POST /api/shipping-fee`（运费试算，只读，不会生成任何费用）请求体里传 `sender_account_type`，按这一类客户选服务和价格表，结果和这个类型的客户下单时一样：

```json
{ "weight_kg": 42, "sender_account_type": "wholesale" }
```

| 情况 | 结果 |
|---|---|
| 同时传了 `sender_account_id` 和 `sender_account_type` | 以 `sender_account_id`（具体客户）的类型为准 |
| 这个客户类型没有自己的价格表 | 按通用价格计算，和这个类型的客户一样 |
| key 写错、不对应任何客户类型 | 不报错，按通用价格计算。请先核对 key |

用 Node SDK 的话，2.31.0 起 `client.rateCards.list(...)` 和 `client.shippingFee.calculate(...)` 都可以带 `sender_account_type`。

### 列出客户可选的运输服务

集运申请、运费计算器这类页面要让客户选“运输方式”。货物还没称重时，可以问 TMS 去某个目的地有哪些服务可选：

```http
POST /api/services/selectable
```

和运费试算一样，这是只读接口，用 POST 传查询条件。所有字段都是选填：

| 字段 | 说明 |
|---|---|
| `destination_postal_code` | 收件邮编，按它确定派送路线，和 `POST /api/shipping-fee` 一样 |
| `country` | 目的地国家（ISO 国家码），默认 `TH` |
| `before_consolidation_route_id` | 集运前的路线，有的话就传 |
| `sender_account_id` | 客户（寄件人账户），按它的客户类型匹配选择条件 |
| `sender_account_type` | 还没有具体客户时，传客户类型的 key |
| `tags` | 运单标签，用于测试标签的选择条件 |
| `product_category_id` | 货物类别，用于选择条件和货物类别的服务限制 |

```json
{ "destination_postal_code": "10110", "country": "TH", "sender_account_id": "uuid" }
```

返回：

```json
{
  "services": [
    { "id": "uuid-a", "name": "泰国陆运", "description": null, "type": "ltl_transport", "service_ids": ["uuid-a", "uuid-b", "uuid-c"] },
    { "id": "uuid-d", "name": "泰国海运", "description": null, "type": "ltl_transport", "service_ids": ["uuid-d"] }
  ],
  "route_ids": ["uuid"]
}
```

- 列出的是正在使用（未停用）、不是增值服务、这个货物类别允许用的服务，并且它的选择条件按称重前已知的信息仍可能选中这批货：路线、客户类型、客户（把货委托给你的上家组织）、货物类别和标签。路线条件只要对集运前路线或派送路线之一成立就算满足。
- 这个接口把货物当作你组织自己的货，没有上家委托，`sender_account_id` 也不会设定上家。所以“客户 等于 / 属于”某个上家的条件不会成立，“客户 不属于”的条件会成立。
- 重量、体积、件数、尺寸、服务区域和当前服务这些条件当作还没确定，不会把服务排除。
- **按重量分档的服务算一个选项**：几个服务的选择条件只在重量、体积、件数或尺寸上不同，就是同一个服务的不同档位，只返回一项。`id` 是第一档，`service_ids` 列出所有档位，`name` 取各档名称的共同部分（`泰国陆运 ≤30kg`、`泰国陆运 >30kg` → `泰国陆运`；没有共同部分时用第一档的名称）。
- 同一条路线上有两组分档服务（例如陆运、海运各分几档）时，要用一个能区分它们的条件（例如标签），否则会被当成一个选项。
- 没有任何选择条件能选中这批货时，列出组织的兜底服务（没有选择条件的服务）。
- `services` 按选择条件的优先级从高到低排列。`route_ids` 是按请求确定的路线，一条都没确定时为空数组。

客户的打包申请（合并主运单）要用 `target_service_id` 传客户选的这一项，主运单会一直用这个服务，不会被换成别的服务，见[客户选的服务](./waybills.md#客户选的服务)。

客户选好后，把这一项的 `id` 作为 `service_id` 传给运费试算（`POST /api/shipping-fee`）或建运单，系统会按称重后的货物用合适的那一档。

**运费试算指定某一档时**：`POST /api/shipping-fee` 的 `service_id` 是分档服务中的一档时，按货物实际适合的那一档计价（只在这组档位里找），返回的 `service_id` 是实际计价的那一档。以前指定一档、而重量不在这一档范围内时，会按指定那一档的价格表计价；现在和建运单时实际计费的一致。不分档的服务还是按指定的服务计价。

<Staging source="tms#457">

**只在派送路线上提供的服务**：有些服务的选择条件只包含派送路线，不包含集运前路线。请求里的信息不够确定派送路线时，`POST /api/services/selectable` 和 `POST /api/shipping-fee` 现在会从集运仓出发补上一条，不再漏掉这些服务。集运仓是集运前路线的终点；没传 `before_consolidation_route_id` 时，是你的一条路线结束、另一条路线开始的地点。默认派送路线是从集运仓出发、终点没有设服务区域的路线。

| 请求里传了 | 补上的派送路线 | 什么时候用 |
|---|---|---|
| 只有 `before_consolidation_route_id` | 从这条路线的终点出发的默认派送路线 | 集运前路线上没有可选的服务 |
| 两个都没传 | 从集运仓出发的默认派送路线 | 不看路线时没有可选的服务，并且只有一条这样的默认派送路线有可选的服务 |
| 只有 `destination_postal_code` | 从集运仓到这个邮编的派送路线，代替原来按邮编找到的路线 | 原来找到的路线上没有可选的服务，并且你只有一个集运仓 |

- 两个都传了时不会补路线：派送路线按邮编从集运前路线的终点找，没有路线覆盖这个邮编时用那里的默认派送路线。
- 这里的“可选的服务”指有选择条件并且条件能选中这批货的服务，不包括兜底服务。补上的路线自己也要有可选的服务才会用。
- `POST /api/services/selectable` 用了补上的路线时，`route_ids` 里会有它。
- `POST /api/shipping-fee` 只有在原来的结果没有任何运费时才按补上的路线计价，已经能算出运费的请求不受影响。指定了 `service_id` 时，看的是这个服务在路线上是否可选。
- `POST /api/shipping-fee` 没传 `service_id` 时，先按集运前路线选服务，选不到再按派送路线选，最后才用兜底服务。
- 没传邮编时，按地区区分的价格（例如曼谷单独定价）算不出来，得到的是默认派送路线或通用的价格。要准确的价格，请传 `destination_postal_code`。

</Staging>

<Staging source="tms#461">

**多路段路线的运费试算**：路线有两个或更多路段、价格表按路段分别设置时，`POST /api/shipping-fee` 返回各路段运费的合计，和之后按分段子运单计费的方式一致。以前只找整条路线的价格，这种情况会返回 `cost: 0`。`breakdown` 里每个有运费的路段占一行：

```json
{
  "cost": 825,
  "currency": "THB",
  "breakdown": [
    { "label": "广州仓 → 曼谷仓", "amount": 550 },
    { "label": "曼谷仓 → 客户", "amount": 275 }
  ]
}
```

（示例只列出部分字段。`label` 是路段的名称，路段没有名称时是价格表的名称。）

- 整条路线已经能算出运费时，仍按原来的价格计算，不按路段相加。整条路线的价格可以来自指定了这条路线的价格表，也可以来自没有指定路线和路段的价格表。
- **按整条路线试算时，结果可能和实际计费不同**：运单按路段拆成分段子运单后，运费按每个路段分别计费，先用这个路段的价格表，没有时用没有指定路线和路段的价格表。要让试算和计费一致，请只按路段设置这个服务的价格，不要同时设置整条路线的价格或没有指定路线和路段的价格。
- 没有匹配价格表的路段按 0 计算，不会报错，也不出现在 `breakdown` 里。请确认每个收费的路段都有价格表，否则试算结果会偏低。
- 各路段的价格币种不同，或者集运前路线和派送路线的币种不同时，无法合计成一个金额，返回 `422`，`error` 为 `no_rate_card`。
- 只有一个路段的路线，计价方式不变。

</Staging>

| 情况 | 返回 |
|---|---|
| 请求体格式不对 | `400` |
| `sender_account_id` 不是你组织的客户 | `422`，`error` 为 `no_service` |

用 Node SDK 的话，2.36.0 起可以调 `client.services.selectable({ ... })`。

## 用接口建价格表

价格表也可以完全用接口建：先建一条**路线**，再按档位各建一个**服务**（带选择条件），最后给每个服务建一张**价格表**。路线的分段（线路段）仍然只能在 TMS 的路线设置里加。

**第 1 步：建路线**

```http
POST /api/waybill-routes
```

| 字段 | 说明 |
|---|---|
| `code` | 必填，最多 50 个字符。在你的组织内唯一，其他组织用同一个代码不受影响 |
| `name` | 必填，最多 100 个字符 |
| `description` | 选填，最多 500 个字符 |

```json
{ "code": "TH-LAND", "name": "泰国陆运", "description": "7–10 天" }
```

成功返回 `201` 和新建的路线，它的 `id` 就是服务条件里的 `route_id`。

**第 2 步：每个档位建一个服务**

```http
POST /api/services
```

| 字段 | 说明 |
|---|---|
| `name` | 必填，最多 200 个字符，在你的组织内唯一 |
| `type` | 必填，`ltl_transport` 或 `ftl_transport` |
| `description` | 选填，最多 500 个字符 |
| `round_up` | 选填，`true` 表示按整公斤向上取整计费，默认 `false` |
| `selector.conditions` | 选择条件，1 到 20 条，全部满足才选中这个服务，格式和上面读到的 `selector` 一样 |
| `selector.priority` | 选填，整数，默认 `0` |

```json
{
  "name": "泰国陆运 ≤30kg",
  "type": "ltl_transport",
  "selector": {
    "conditions": [
      { "field": "route_id", "operator": "equals", "value": "route-uuid" },
      { "field": "chargeable_weight", "operator": "less_than_or_equal", "value": 30 }
    ]
  }
}
```

成功返回 `201` 和新建的服务，格式和 `GET /api/services` 的一项相同。用接口建的服务都按价格表计价；自定义计价、承运商加价和附加服务仍在 TMS 的 **设置 → 服务** 里配置。

不带 `selector` 的服务是组织的兜底服务：没有任何选择条件命中的运单会用它（排在默认服务之前）。所以价格表的每个档位都要带选择条件。

**第 3 步：给每个服务建价格表**

```http
POST /api/rate-cards
```

`service_id` 填第 2 步返回的服务 `id`。价格表可以既不指定承运商（`contractor_id`）也不指定客户类型（`sender_account_type`）：这样的价格表是这个服务在整个组织的通用价格，没有更具体的承运商或客户类型价格表匹配时就用它。在 TMS 界面里建价格表时仍要选其中一项。

<Staging source="tms#463">

**只按实际重量计费**：按公斤计费（`billing_unit` 为 `kg`）的价格表，默认按实际重量与体积重量中较大者计费。建价格表（`POST /api/rate-cards`）或改价格表（`PATCH /api/rate-cards/{id}`）时传 `actual_weight_only: true`，就只按实际重量计费：

```json
{
  "name": "泰国陆运 ≤30kg",
  "service_id": "service-uuid",
  "billing_unit": "kg",
  "unit_price": 55,
  "actual_weight_only": true
}
```

- 选填，默认 `false`，已有价格表的价格不变。其他计费单位会忽略它。
- 运费试算（`POST /api/shipping-fee`）和账单都按它计费，试算返回的 `chargeable_weight` 这时就是实际重量。
- 读价格表（`GET /api/rate-cards`）时也会返回这个字段。
- **它不影响选择条件**：条件里的 `chargeable_weight` 仍是实际重量与体积重量中较大者。这类价格表按重量分档时，条件请改用 `weight`（实际重量），否则体积大的货物可能被选到更高的一档。

用 Node SDK 的话，2.45.0 起 `client.rateCards` 的建、改、读都支持 `actual_weight_only`。

</Staging>

<Staging source="tms#457">

**一条路线对所有客户的统一价格**：价格表指定了 `route_id`、没有指定承运商和客户类型时，就是这个服务在这条路线上对所有客户的价格。例如曼谷和其他地区各走一条派送路线，就可以给每条路线建一张价格表，分别定价。以前这样的价格表不会生效，运费按没有指定路线的价格表计算。

一个服务有多张价格表时，按下面的顺序找，找到就用，不再往下看：

1. 指定了路段，并且指定了承运商或客户类型；
2. 只指定了路段；
3. 指定了路线，并且指定了承运商或客户类型；
4. 只指定了路线；
5. 只指定了承运商或客户类型；
6. 都没有指定（整个组织的通用价格）。

:::warning[检查已有的价格表]
- 如果你以前建过只指定路线的价格表，它现在会在这条路线上生效。请确认价格是对的，不需要的就删掉。
- 只指定路线的价格表排在只指定客户类型（或承运商）的价格表之前。某类客户在这条路线上要保留自己的价格时，给这类客户另建一张同时指定路线和客户类型的价格表。
:::

</Staging>

**出错时**

| 情况 | 返回 |
|---|---|
| 请求体缺字段或格式不对 | `400`，`error` 说明原因 |
| 你的组织已有这个路线代码 | `409`，`code` 为 `route_code_exists` |
| 你的组织已有同名服务 | `409`，`code` 为 `service_name_exists`，不会留下建了一半的服务或选择条件 |
| 用 TMS 登录会话调用，账号没有 `System Settings` 权限（权限页面只显示英文） | `403` |

用 Node SDK 的话，2.29.0 起可以调 `client.waybillRoutes.create(...)` 和 `client.services.create(...)`。

### 改、删、停用服务

建好的价格表也可以用接口调整：把一个重量档从 30kg 挪到 50kg、把一档拆成两档、或把两档合并成一档。

```http
PATCH  /api/services/{id}
DELETE /api/services/{id}
```

**改服务**（`PATCH`）：只传要改的字段，至少一个。

| 字段 | 说明 |
|---|---|
| `name` | 最多 200 个字符，在你的组织内唯一 |
| `description` | 最多 500 个字符，传 `null` 清空 |
| `round_up` | `true` 表示按整公斤向上取整计费 |
| `is_active` | `false` 停用服务，`true` 重新启用 |
| `selector.conditions` | 新的选择条件，1 到 20 条，整组替换原来的条件，格式和建服务时一样 |
| `selector.priority` | 选填，整数 |

例如把“≤30kg”这一档改成“≤50kg”（另一档的条件也要相应改成“>50kg”）：

```json
{
  "name": "泰国陆运 ≤50kg",
  "selector": {
    "conditions": [
      { "field": "route_id", "operator": "equals", "value": "route-uuid" },
      { "field": "chargeable_weight", "operator": "less_than_or_equal", "value": 50 }
    ]
  }
}
```

成功返回改好的服务，格式和 `GET /api/services` 的一项相同。选择条件不能用这个接口去掉：没有选择条件的服务会变成组织的兜底服务。如果这个服务的选择条件和其他服务共用，改动只作用于这个服务，它会得到一个自己的选择条件（返回里 `selector.id` 会变），其他服务不受影响。

**停用服务**：传 `{ "is_active": false }`。停用的服务：

- 不会再被选中，无论是按选择条件、作为兜底服务还是作为默认服务；运费试算（`POST /api/shipping-fee`）也一样；
- 不能再手动指定给运单；
- 已经用了它的运单和费用保持不变。

- 也不会再被报价（`POST /api/quotes`）：报价结果里没有停用的服务，在 `service_ids` 里指定它时它也会被略过，只对其余的服务报价。

传 `{ "is_active": true }` 就重新启用。合并两档后，多出来的那个服务如果已经有运单用过，删不掉，就停用它。

**删服务**（`DELETE`）：只能删没有任何运单或配送用过的服务，它的价格表和它自己的选择条件一起删除。成功返回 `{"success": true}`。

**出错时**

| 情况 | 返回 |
|---|---|
| 请求体格式不对，或一个字段都没传 | `400`，`error` 说明原因 |
| `{id}` 不是你组织的服务 | `404 {"error":"Service not found"}` |
| 改名时你的组织已有同名服务 | `409`，`code` 为 `service_name_exists` |
| 删的服务已经有运单或配送用过 | `409`，`code` 为 `service_in_use`。请改为停用 |
| 用 TMS 登录会话调用，账号没有 `System Settings` 权限（权限页面只显示英文） | `403` |

用 Node SDK 的话，2.33.0 起可以调 `client.services.update(id, ...)` 和 `client.services.delete(id)`，`Service` 类型带 `is_active`。

TMS 的 **设置 → 服务** 页面暂时还不显示服务是否已停用，也不能在那里停用或重新启用；目前只能用接口停用。

### 按货物类别定价：用接口管理货物类别

不同货物价格不同时，每种价格是一个服务，它的选择条件测试运单的**货物类别**。货物类别除了在 TMS 的设置页面里录入，也可以用签名调用来建、改、删。

```http
POST   /api/product-categories
PATCH  /api/product-categories/{id}
DELETE /api/product-categories/{id}
```

**建货物类别**（`POST`）

| 字段 | 说明 |
|---|---|
| `name` | 必填，最多 100 个字符。同一层级（同一个上级类别下，或都是顶级类别）不能重名 |
| `parent_id` | 选填，上级类别的 `id`；不填就是顶级类别 |
| `description` | 选填，最多 500 个字符 |
| `is_active` | 选填，默认 `true` |
| `sort_order` | 选填，同级之间的排序 |
| `allowed_service_ids` | 选填，这类货物可以走的服务 `id` 列表；不填表示所有服务都可以。子类别没有自己的列表时，沿用最近一级上级类别的 |

```json
{ "name": "带电产品", "allowed_service_ids": ["service-uuid"] }
```

成功返回 `201` 和新建的类别，它的 `id` 用在服务的选择条件里：

```json
{ "field": "product_category", "operator": "equals", "value": "category-uuid" }
```

条件测试的类别也覆盖它下面所有的子类别。建运单或调 `POST /api/shipping-fee` 时传 `product_category_id`，选择条件就能按它选中服务。

**改货物类别**（`PATCH`）：请求体可以只带要改的字段，字段和建类别时一样。改 `parent_id` 会把类别移到新的上级下面，不能移到它自己或它的子类别下面。`allowed_service_ids` 传 `[]` 会清空这个类别自己的列表，之后沿用上级类别的（上级也没有就是所有服务都可以），而不是“哪个服务都不能走”。

**删货物类别**（`DELETE`）：连同它下面的所有子类别一起删除。已经用了这个类别的运单不再关联它。

**出错时**

| 情况 | 返回 |
|---|---|
| 建类别时同一层级已有同名类别 | `409`，`code` 为 `category_name_exists` |
| 改类别时新名字或新上级下已有同名类别 | `409`，`code` 为 `category_name_exists`，类别不受影响 |
| 请求体缺字段或格式不对 | `400`，`error` 说明原因 |
| `parent_id` 不是你组织的类别 | `400`，不会建出类别 |
| `allowed_service_ids` 里有不是你组织的服务 | `400`，`error` 列出这些服务 `id`；建类别时不会建出类别，改类别时什么都不改，改正后重发即可 |
| 改或删时 `{id}` 不是你组织的类别 | `404`，那个类别不受影响 |

用 Node SDK 的话，可以调 `client.productCategories.create(...)`、`client.productCategories.update(id, ...)` 和 `client.productCategories.delete(id)`。

### 用接口管理客户类型

客户类型就是寄件人账户类型。它的 `key` 是寄件人账户的类型、账单配置和价格表的 `sender_account_type` 里填的值。每个组织都自带 `retail`、`wholesale`、`vip`、`e-commerce` 四个类型，新注册的组织也一样；你可以再加自己的类型。

```http
GET    /api/sender-account-types
POST   /api/sender-account-types
PATCH  /api/sender-account-types/{id}
DELETE /api/sender-account-types/{id}
```

**列出类型**（`GET`）：返回 `{ "data": [...] }`，按 `sort_order` 排序。加 `is_active=true`（或 `false`）只看启用（或停用）的类型。

```json
{ "data": [{ "id": "type-uuid", "key": "wholesale", "label": "Wholesale", "is_active": true, "sort_order": 2 }] }
```

**加类型**（`POST`）

| 字段 | 说明 |
|---|---|
| `label` | 必填，显示的名称，最多 60 个字符 |
| `key` | 选填，小写字母、数字和连字符。不填就自动生成（`t-` 加 8 位十六进制字符，如 `t-3f9a1c0e`），适合中文或泰文名称 |
| `sort_order` | 选填，默认 `0` |
| `is_active` | 选填，默认 `true` |

```json
{ "label": "老客户" }
```

成功返回 `201` 和新建的类型，记下返回的 `key`，建价格表、账单配置和寄件人账户时用它。

**改类型**（`PATCH`）：可以改 `label`、`sort_order`、`is_active`。`key` 建好后不能改。

**删类型**（`DELETE`）：成功返回 `{ "success": true }`。

寄件人账户、账单配置或价格表还在用的类型不能删除，也不能停用。先把它们改到别的类型。

**出错时**

| 情况 | 返回 |
|---|---|
| 请求体缺字段或格式不对 | `400`，`error` 为 `Validation failed` |
| 你的组织已有这个 `key` | `409`，`code` 为 `type_key_exists` |
| 删除或停用的类型还有寄件人账户、账单配置或价格表在用 | `409`，`code` 为 `type_in_use`，类型不受影响 |
| 改或删时 `{id}` 不是你组织的类型 | `404` |
| 用 TMS 登录会话加、改、删，账号没有 `System Settings` 权限（权限页面只显示英文） | `403`；读取不需要这个权限 |

不同组织的类型互不可见，可以用相同的 `key`。

用 Node SDK 的话，2.32.0 起可以调 `client.senderAccountTypes.list(...)`、`client.senderAccountTypes.create(...)`、`client.senderAccountTypes.update(id, ...)` 和 `client.senderAccountTypes.delete(id)`。

---

## 查询运单轨迹

两条路径都可以用运单号查轨迹（A 模式的主要跟踪方式）：

```http
GET /api/waybills/{waybillNo}/events
```

```json
{
  "trackingNo": "TH24020001",
  "state": "delivered",
  "stateText": "已签收",
  "licensePlate": "1กข 1234",
  "courierPhone": "0898765432",
  "podImages": ["https://..."],
  "returnedItems": [],
  "routes": [
    { "state": "created", "stateText": "已建单", "message": "运单已创建", "createdAt": 1706900000 },
    { "state": "delivered", "stateText": "已签收", "message": "已送达收件人", "createdAt": 1707000000 }
  ]
}
```

:::caution
`routes[].createdAt` 是 **Unix 秒**（不是毫秒，也不是 ISO 字符串）。
:::

带[跨境里程碑](#跨境里程碑)的事件，在 `routes` 里报告的是里程碑本身：`state` 是它的 `secondary_event_type`，`stateText` 是里程碑的英文名称。这样共用同一个 `event_type` 的里程碑也能区分开，比如出口清关完成和已离港都是 `in_transit_hub_outbound`。普通事件的 `state` 是事件类型。

| `routes[].state` | `routes[].stateText` |
|---|---|
| `transport_collecting` | `Picked Up` |
| `transport_originalport` | `Container Loaded` |
| `customs_finished` | `Export Customs Cleared` |
| `transport_departed` | `Departed` |
| `transport_arrived` | `Arrived` |
| `transport_finished` | `Import Customs Cleared` |
| `transport_handover` | `Delivered` |

```json
"routes": [
  { "state": "transport_collecting", "stateText": "Picked Up", "message": "", "createdAt": 1760500000 },
  { "state": "customs_finished", "stateText": "Export Customs Cleared", "message": "", "createdAt": 1760515200 }
]
```

顶层的 `state` / `stateText`（最新状态）是运单状态（如 `in_transit_hub_outbound`），判断签收用 `state == "delivered"`。

<Staging source="tms#269">

运单被合并进主运单后，`routes` 里也包含主运单（以及主运单再被合并进的外层运单）的事件，和运单自己的事件合在一起；运单在合并前没有任何事件时也一样。

</Staging>

## 回传轨迹事件

如果履约环节在你那边，可以把轨迹回传给 TMS：

```http
POST /api/delivery-events
```

需要 `delivery.tracking` 或 `agent_workbench` 套餐功能，开通任一即可。两者都没有时返回 `403`，错误里写的是 `delivery.tracking`。

```json
{
  "waybill_id": "uuid",
  "event_type": "picked_up",
  "event_time": "2026-09-23T08:00:00Z",
  "coordinates": "13.7563,100.5018",
  "notes": "已从仓库取件"
}
```

| 字段 | 说明 |
|---|---|
| `waybill_id` / `package_id` | 二选一，`package_id` 优先 |
| `event_type` | 见[运单状态枚举](./waybills.md#运单状态)；传了 `secondary_event_type` 时可不传 |
| `event_time` | 可选，默认当前时间 |
| `coordinates` | 可选，`"纬度,经度"` |
| `notes` | 可选，事件描述 |
| `photos` | 可选，`data:image/...;base64,` 格式的图片数组 |
| `secondary_event_type` | 可选，跨境里程碑，见[跨境里程碑](#跨境里程碑) |

事件冲突（比如已签收又回传取件）返回 `409 {"error":"...","conflict":true,"messages":[...]}`。

请求会先整体校验，客户端的错误返回 4xx：

| 状态码 | 什么时候 |
|---|---|
| `201` | 已记录，响应体是创建的事件 |
| `400` | 请求体不是合法 JSON；`waybill_id`、`package_id` 都没传，或不是 UUID；`event_type` 缺失或不在允许的取值里（**`draft` 不能作为事件回传**）；`event_time` 无法解析；`photos` 不是数组，或其中有不是 `data:image/...;base64,` 格式的元素；`ignore_conflicts` 不是布尔值（字符串 `"true"` 也不行） |
| `404` | 运单或包裹不存在，或不属于你的组织 |
| `409` | 事件冲突，响应体同上 |
| `422` | 运单存在，但下面没有包裹，没有可以记录事件的对象 |
| `500` | 服务端意外错误 |

除 `409` 外，错误响应都是 `{"error":"..."}`。

- 传 `package_id` 时，事件只记录在这个包裹上（同时传了 `waybill_id` 也以 `package_id` 为准）。
- 传 `waybill_id` 时，事件记录在运单的每个包裹上。系统先检查所有包裹：任何一个包裹冲突就返回 `409`，**一个事件也不记录**；传 `"ignore_conflicts": true` 则不做冲突检查，照常记录。`201` 的响应体是第一个包裹（按创建先后）的事件。

### 回传事件发生的网点

请求里可以加 `organization_unit_id`：事件发生的网点（站点或仓库），取值见 `GET /api/organization-units`。它必须是你自己组织的网点，否则返回 `400`，什么都不记录。

```json
{
  "waybill_id": "uuid",
  "event_type": "in_transit_hub_inbound",
  "organization_unit_id": "uuid"
}
```

传了这个字段时：

- 事件的地点是这个网点，运单和包裹的当前站点也更新为这个网点（查询运单列表时的 `latest_station_name`）。
- `in_transit_hub_inbound`（没传 `secondary_event_type`）发生在运单线路**最后一段的终点网点**时，记录为 `delivered`，运单完成。返回事件的 `metadata.station_event` 保留原始回传：`{"original_type": "in_transit_hub_inbound", "organization_unit_id": "…"}`。
- 发生在线路中途的网点、不在线路上的网点，或运单没有线路时，仍记录为 `in_transit_hub_inbound`。
- 冲突检查按回传的 `in_transit_hub_inbound` 进行。

| 线路 | 入站网点 | 记录为 |
|---|---|---|
| A→B | B | `delivered` |
| A→B→C | B | `in_transit_hub_inbound` |
| A→B→C | C | `delivered` |
| 没有线路 | 任意 | `in_transit_hub_inbound` |

是否算终点按回传时的线路判断，之后改线路不会改写已记录的事件。不传 `organization_unit_id` 时，事件按你传的 `event_type` 原样记录，不做这个判断。仓库系统不知道运单线路时，可以把每次入库都回传为 `in_transit_hub_inbound` 并带上网点，由 TMS 判断是否已送达。

### 跨境里程碑

走跨境路段的运单可以回传跨境里程碑：请求里加 `secondary_event_type`。每个里程碑对应一个普通的 `event_type`，运单和包裹状态按这个 `event_type` 变化；`event_type` 可以不传，由系统补上，传了就必须是对应的那个，否则返回 `400`。

| `secondary_event_type` | 里程碑 | 对应的 `event_type` |
|---|---|---|
| `transport_collecting` | 已接 | `picked_up` |
| `customs_finished` | 出口清关完成 | `in_transit_hub_outbound` |
| `transport_originalport` | 完成吊柜 | `in_transit_sorted` |
| `transport_departed` | 已离港 | `in_transit_hub_outbound` |
| `transport_arrived` | 已到港 | `in_transit_hub_inbound` |
| `transport_finished` | 进口清关完成 | `in_transit_sorted` |
| `transport_handover` | 已送达 | `delivered` |

```json
{
  "waybill_id": "uuid",
  "secondary_event_type": "customs_finished",
  "event_time": "2026-10-15T08:00:00Z"
}
```

返回的事件里带 `secondary_event_type`，普通事件为 `null`。

查询轨迹时，这些事件在 `routes[].state` 里显示为里程碑，见[查询运单轨迹](#查询运单轨迹)。

## 三套状态枚举别混用

系统里有三套不同的状态，含义和取值都不一样：

| 枚举 | 用在哪 | 取值 |
|---|---|---|
| 运单 / 轨迹事件 | `GET /api/waybills/{no}/events`、`POST /api/delivery-events` | `created`、`picked_up`、`delivering`、`delivered`… |
| 配送状态 | 4A 的配送记录 | `pending`、`ready_for_pickup`、`assigned`、`in_transit`、`delivered`、`failed`、`cancelled` |
| 订单跟踪状态 | `GET /api/orders/{id}/tracking` | `pending`、`assigning_driver`、`driver_assigned`、`picked_up`、`in_transit`、`delivered`、`canceled`、`failed` |

特别注意配送状态用英式 `cancelled`，订单跟踪状态用美式 `canceled`。
