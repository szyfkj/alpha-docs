---
id: waybills
title: 2. 运单 CRUD
sidebar_position: 3
---

# 2. 运单 CRUD

运单（waybill）是系统里的核心单据，代表**一票货**。一张运单下挂若干包裹（parcel/package）。

| 操作 | 接口 |
|---|---|
| 建单 | `POST /api/waybills` |
| 列表 | `GET /api/waybills` |
| 详情 | `GET /api/waybills/{waybillNo}` |
| 改单 | `PATCH /api/waybills/{waybillNo}` |
| 取消 | `DELETE /api/waybills/{waybillNo}` |
| 查轨迹 | `GET /api/waybills/{waybillNo}/events` |
| 预分配单号 | `POST /api/waybills/allocate-number` |
| 面单 PDF | `GET /api/waybills/{waybillNo}/label` |

以上均需 `waybills` 套餐功能。

## 建单

```http
POST /api/waybills
```

:::caution 字段命名
建单接口使用 **camelCase** 字段名（`outTradeNo`、`parcelList`、`receiverName`……），这是为兼容早期集成保留的格式。不要用 `recipient` / `packages` 这类命名，会直接返回 `422`。
:::

### 必填字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `outTradeNo` | string | **你自己系统的单号**，作为幂等键。重复推送同一个值的行为由 `overwrite` 参数决定 |
| `parcelList` | array | 包裹列表，至少 1 个 |

### 寄件人 / 收件人

不传 `route_id` 时，以下字段必填：

| 字段 | 类型 | 说明 |
|---|---|---|
| `senderPhone` | string | 寄件人电话。系统据此匹配你已登记的发货地址 |
| `receiverName` | string | 收件人姓名 |
| `receiverPhone` | string | 收件人电话 |
| `receiverProvinceName` | string | 省 |
| `receiverCityName` | string | 市 |
| `receiverPostCode` | string | 邮编 |
| `receiverAddress` | string | 详细地址 |

`receiverDistrictName`（区/县）可选但强烈建议传。其余可选：`senderName`、`senderAddress`、`senderCityName`、`senderDistrictName`、`senderPostCode`、`receiverPhone2`。

`receiverPostCode` 最多 20 个字符。超过 20 个字符时返回 `422` 参数校验失败（错误码 `1000`），`error` 为 `Validation failed: receiverPostCode: receiverPostCode must be at most 20 characters`，运单不会创建。

传了 `route_id` 时，收发双方从线路的首尾节点推导，上述字段全部变为可选。

:::tip
收件地址建议先用[地址解析](./address.md)接口规范化，拿到标准的省/市/区/邮编再填进来，能显著降低分拣异常率。
:::

### `parcelList` 每一项

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `outParcelNo` | string | 是 | 你自己的包裹号 |
| `itemDesc` | string | 是 | 品名描述 |
| `itemValue` | number | 是 | 货值，不能为负 |
| `weight` | number | 否 | 重量（kg） |
| `length` / `width` / `height` | number | 否 | 尺寸（cm） |
| `piece_count` | number | 否 | 件数（正整数） |
| `productList` | array | 否 | 商品明细 |
| `photos` | array | 否 | 图片 URL |

`productList` 每项：`sku`、`name` 必填，`quantity`、`weight`、`length`、`width`、`height` 可选。

`productList` 每项还可以带一个可选的 `metadata` 对象，存放这件产品的自定义信息，比如报关用的生产资料：

```json
{
  "sku": "SKU-001",
  "name": "Wireless Mouse",
  "quantity": 2,
  "metadata": { "hsCode": "8471.60", "origin": "CN", "manufacturer": "Example Electronics Ltd" }
}
```

- 任意 JSON 对象，按 UTF-8 编码的 JSON 计不超过 8 KB。超过 8 KB 或不是对象（比如字符串），返回 `422` 参数校验失败。
- [详情](#详情)接口在 `packages[].products[].metadata` 里原样返回；没传的产品返回 `null`。
- 用 `overwrite=overwrite` 重新推送同一张单时，同一包裹里 `sku` 相同的产品如果**没传** `metadata`，保留原来的值；传 `null` 则清空。
- 新增包裹接口（`POST /api/waybills/{waybillNo}/packages`）的 `parcel.productList` 同样接受 `metadata`。
- TMS 后台的运单详情页会把它按“名称 / 值”逐行显示出来，只读，不能在页面上改。

### 常用可选字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `service_id` | uuid | 指定服务 |
| `route_id` | uuid | 指定线路，收发双方从线路推导 |
| `sender_account` | object | `{ code?, id? }`，关联到某个客户账号 |
| `additional_service_ids` | uuid[] | 增值服务 |
| `insurance` | object | `{ declaredValue }`，保价金额（组织结算币种） |
| `autoSplit` | boolean | 默认 `true`，每件商品拆成独立包裹；批量同款货请传 `false` 并用 `piece_count` |
| `estimatedWeight` / `estimatedVolume` / `volumetricWeight` | number | 整票计费总量 |
| `reference_no` | string | 内部参考号 |
| `remark` | string | 备注 |

`route_id` 必须是你自己组织的线路。传了别的组织的线路或不存在的线路，返回 `400`（错误码 `1000`，"Route not found"），运单不会创建。查询运单时返回的线路，也是你自己组织在这票运单上的线路：别的组织分配给你的运单，返回你的线路，没有就为空。

不传 `route_id` 时，如果 Alpha Cargo 平台为你的组织配置了线路规则，系统按规则从你的线路里选一条记到运单上，路段也一并生成，查询运单时返回这条线路。规则可以看寄件人账户（`sender_account`）的类型、重量等条件。没有规则匹配时，运单没有线路。这时上面列出的必填字段仍然必填。传了 `route_id` 时，以你传的为准。

运单还是 `draft`、`created` 或 `accepted` 状态时，通过包裹接口新增、更新或拆分包裹（比如入库时回传尺寸和重量），系统会按同样的线路规则重新选线路：规则选的线路不变就保留；改完后规则选中另一条，运单换到那条线路。只有没有规则匹配时，才按收件地址选线路。

### 增值服务和保价

用 API key 建单时，`additional_service_ids` 和 `insurance` 会和运单一起保存，在同一个事务里：任何一项保存不了，整票运单都不会创建。

- `additional_service_ids` 只能传你自己组织的仓库阶段增值服务（比如打木架）。传了不存在的服务、别的组织的服务，或者运输阶段（整车）的增值服务，返回 `400`（错误码 `1000`），运单不会创建。
- `insurance` 在运单的服务提供保价时，作为这个服务的一项增值服务记到运单上；服务不提供保价时，运单照常创建，只是不保价。`declaredValue` 超过服务的最高保价金额时，返回 `400`（错误码 `1000`），运单不会创建。
- 查询运单详情（`GET /api/waybills/{waybillNo}`）时，`additional_services` 返回运单上的增值服务。
- 只有新建运单时才保存这两项。用同一个 `outTradeNo` 重新推送已有运单（`overwrite=overwrite`，也就是默认行为）时，`additional_service_ids` 和 `insurance` 不会生效：接口照常返回成功，运单上的增值服务不变。要给已有运单加增值服务，请用下面的添加增值服务接口。

之前用 API key 建单时，增值服务和保价都没有保存，接口仍然返回 `201`；超过最高保价金额时返回 `500`，运单却已经建好。以前建单时传过增值服务的，请核对一下运单上有没有；缺了的，用 `POST /api/waybills/{waybillNo}/additional-services` 补上，不要重新推送整张单。

建好的运单也可以单独查询和添加增值服务：

```http
GET /api/waybills/{waybillNo}/additional-services
POST /api/waybills/{waybillNo}/additional-services
```

添加的规则和建单时一样：只能加你自己组织的仓库阶段增值服务，否则返回 `400`。

### 重复推送的处理

用 query 参数 `overwrite` 控制同一个 `outTradeNo` 再次推送时的行为：

| 值 | 行为 |
|---|---|
| `overwrite` | **默认**，覆盖原运单（原地更新，运单 ID 不变） |
| `reject` | 返回 `409` 重复运单 |
| `return_existing` | 原样返回已有运单，不做修改 |
| `return_if_accepted` | 已接单则原样返回，否则返回 `422`（未分配承运商） |

:::caution
不传 `overwrite` 时，重复推送会**直接覆盖**已有运单。如果你需要防止重复建单，请显式传 `overwrite=reject`。
:::

**和上次生效的推送完全相同的重复推送不会改动运单。** 按默认的 `overwrite` 再次推送时，如果运单内容和上一次实际覆盖了运单的推送完全一样，接口直接返回已有运单，格式和覆盖时相同，但运单不做任何修改，也不会重新触发分配、自动化规则和计费。比较时不看鉴权字段 `api_key`、`nonceStr` 和 `sign`。`nonceStr` 和 `sign` 每次推送都不一样（见[组织鉴权](./authentication.md)），所以隔几个小时再推一次同样的运单，也算相同的推送。运单内容里任何一个字段有变化（比如 `remark`），就照常覆盖。建单之后的第一次重复推送总会照常覆盖。不允许覆盖的运单（比如状态已经不能覆盖），相同的推送也照样返回原来的错误。

**跳过相同的推送是尽力而为，不保证每次都跳过。** 下面几种情况，即使推送和上一次生效的推送完全相同，也可能照常覆盖运单，并且和普通覆盖一样重新触发分配、自动化规则和计费：

- 上次推送之后，运单在 TMS 里被改动过（比如在 TMS 里编辑了运单）。这时一次相同的推送可能会把 TMS 里的修改改回推送的内容。
- TMS 刚发布过更新：更新之后每票运单的第一次重复推送会照常覆盖。
- 两次推送由 TMS 的不同服务器处理。

覆盖本来就是默认行为，所以这些情况下的结果和每次都覆盖时一样。如果你不希望重复推送改动已有运单（包括在 TMS 里修改过的运单），请显式传 `overwrite=return_existing`。

同一个 `outTradeNo` **同时**推送两次（比如并发重试）时，先到的请求建单，后到的请求无论 `overwrite` 取什么值，都可能返回 `409`（错误码 `1003`，"Waybill already exists"）。稍后重试一次即可：重试时会找到已建的运单，按 `overwrite` 的规则处理。

`outTradeNo` 只需要在你的组织内唯一，"同一个 `outTradeNo`"指的是你组织自己建的运单：

- 别的组织用了同一个 `outTradeNo`，不影响你建单，也不会读到或覆盖它的运单。
- 别的组织分配给你的运单带着同一个单号时，你推送这个 `outTradeNo` 会建一票你自己的运单，不会覆盖分配来的那票。

```http
POST /api/waybills?overwrite=return_existing
```

### 请求示例

```json
{
  "api_key": "ak_example000000",
  "nonceStr": "1771545600000",
  "sign": "（按鉴权章节算出的 64 位大写十六进制）",
  "outTradeNo": "ORDER-2026-001",
  "senderPhone": "0212345678",
  "senderName": "Acme 仓库",
  "senderAddress": "123 Sukhumvit Road",
  "senderCityName": "Bangkok",
  "senderPostCode": "10110",
  "receiverName": "张三",
  "receiverPhone": "0812345678",
  "receiverProvinceName": "Bangkok",
  "receiverCityName": "Bangkok",
  "receiverDistrictName": "Chatuchak",
  "receiverPostCode": "10900",
  "receiverAddress": "456 Phaholyothin Road",
  "parcelList": [
    {
      "outParcelNo": "PKG-001",
      "itemDesc": "电子产品",
      "itemValue": 1200,
      "weight": 1.5,
      "length": 30,
      "width": 20,
      "height": 15
    }
  ],
  "remark": "易碎，轻拿轻放"
}
```

成功返回 `201` 和运单详情，其中包含系统生成的 `waybill_no`。

### 建单错误

| HTTP | 错误码 | 含义 |
|---|---|---|
| `422` | `1000` | 参数校验失败，`error` 里会指出具体字段 |
| `409` | `1003` | 运单已存在（`overwrite=reject` 时） |
| `400` | `1000` | 寄件人地址匹配不到，或缺少寄件人电话 |

同一个 `outTradeNo` 同时推送两次时，后到的请求也可能返回 `409`、错误码 `1003`，见[重复推送的处理](#重复推送的处理)。

<Staging source="tms#341">

`outTradeNo` 已被别的组织使用时，不再返回 `403`，改为返回 `409`、错误码 `1003`（运单已存在），与 `overwrite` 的取值无关。

</Staging>

`route_id` 不是你自己组织的线路时，也返回 `400`、错误码 `1000`，见[常用可选字段](#常用可选字段)。

增值服务不能加到运单上（不存在、别的组织的，或运输阶段的），或者保价金额超过服务的最高保价金额时，也返回 `400`、错误码 `1000`，运单不会创建，见[增值服务和保价](#增值服务和保价)。

## 查询运单

### 列表

```http
GET /api/waybills?page=1&pageSize=20
```

返回 `{ data, total, page, pageSize, totalPages }`。

:::caution
这是 `GET` 请求，签名字段要放在 query string 里，并且**所有参数值签名前都要转成字符串**。详见[鉴权章节](./authentication.md#签名算法)。
:::

### 详情

```http
GET /api/waybills/{waybillNo}
```

`{waybillNo}` 既可以传系统运单号，也可以传你自己的 `outTradeNo`，系统会自动识别。

传外部单号时，先找你组织自己的运单；没有的话，再找别的组织分配给你的运单。分配给你的运单里有多票用同一个单号时，无法确定是哪一票，返回 `404`（运单不存在），这时请改传系统运单号。

### 合并关系和包裹的快递公司

运单被合并进一票合并主运单后，可以从两边查到彼此，并按合并状态筛选列表。

运单详情（`GET /api/waybills/{waybillNo}`）新增两个字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `consolidated_into` | object \| null | 这票运单所在的合并主运单：`{ waybill_no, status, package_count }`。`package_count` 是主运单的包裹（箱子）数，不含已取消的；为 `0` 表示仓库还没打包，也就是客户已申请打包、尚未打包。不在任何合并主运单里时为 `null`。已取消的主运单不算，也只返回你的组织参与的主运单。同时在多票主运单里时，优先返回已有包裹的那票，其次是最新的一票。 |
| `consolidated_waybills` | array | 合并主运单才有：合并进来的、你的组织参与的原运单，按创建时间从早到晚，每项 `{ waybill_no, external_waybill_no, status, weight, product_category }`。其他组织的原运单不返回。其他运单为空数组。哪一箱装了哪票原运单不记录。 |

列表（`GET /api/waybills`）的每一项也带 `consolidated_into`（和详情相同），并新增查询参数 `consolidation_states`，多个值用英文逗号分隔：

| 值 | 含义 |
|---|---|
| `none` | 不在任何合并主运单里 |
| `requested` | 在一票仓库还没打包的合并主运单里（已申请打包） |
| `packed` | 在一票已有包裹的合并主运单里（已打包） |

例如 `consolidation_states=none,requested` 列出还在仓库里、尚未打进箱子的原运单。只计你的组织参与的、未取消的合并主运单。先筛选再分页，`total` 是筛选后的数量。传未知的值返回 `400`。

包裹的 `supplements[]` 里，`sub_package_no` 是快递公司的单号，新增的 `provider` 是出这个单号的快递公司，例如 `jnt_express_vn`、`flash_express`。不知道时为 `null`：这个字段上线以前记录的单号，以及不是由快递公司出的单号，都是这样。

Node SDK 2.38.0：`WaybillDetails.consolidated_into`、`WaybillDetails.consolidated_waybills`、`WaybillSummary.consolidated_into`、`WaybillListParams.consolidation_states`（可以传数组或逗号分隔的字符串）、`WaybillPackageSupplement.provider`。

## 修改运单

```http
PATCH /api/waybills/{waybillNo}
```

只接受以下 12 个字段，传其他字段会被忽略：

`reference_no`、`notes`、`tags`、`priority`、`requires_signature`、`sender_account_id`、`product_category_id`、`route_id`、`recipient_id`、`weight`、`volume`、`volumetric_weight`

传空对象会返回 `400 "No valid fields to update"`。

`recipient_id`（uuid 或 `null`）：把运单的收件地址换成该运单寄件客户已保存的某个收件人。可以单独传，也可以和其他字段一起传。同一个请求里也传了 `sender_account_id` 时，按新的寄件客户校验收件人，所以换寄件客户和选收件人可以一次完成。传 `null` 会清除已选的收件人。

| 情况 | 返回 |
|---|---|
| 运单没有寄件客户，或该收件人不属于这个寄件客户（同时传了 `sender_account_id` 时，按新的寄件客户判断） | `400` |
| 这张运单已经下单配送 | `409` |

需要改成一个没有保存过的地址，或者改包裹？用 `overwrite=overwrite` 重新推送整张单。

三个测量字段都是数字，必须大于 0：

| 字段 | 含义 |
|---|---|
| `weight` | 实际重量，kg |
| `volume` | 体积，m³（按体积计价的价格表用这个值） |
| `volumetric_weight` | 体积重，kg |

只改重量或体积时，用 `PATCH` 传这些字段即可，不必重新推送整张单。改了任意一个测量字段，系统会重新选择服务，并重新计算这张运单尚未开票的待结费用。

改 `sender_account_id`（寄件客户）也会重新选择服务并重新计费：新客户按选出的服务计一笔费用，原客户尚未开票的待结费用被取消；传 `null` 时只取消原客户的这笔费用。已开票的费用、按报价计价的费用都不会变。

`route_id`（uuid）：你自己组织的一条线路，用于建单时没有线路的运单，或者把运单换到另一条线路。`route_id` 不能清空。

改了 `route_id` 或 `product_category_id`，系统和改重量时一样，重新选择服务，并重新计算这张运单尚未开票的待结费用。价格表可以按线路区分，所以即使换线路后服务没变，费用也会按新线路重新计算。

:::caution
改 `route_id` 时，不要在同一个请求里带上数值没有变化的 `weight`、`volume` 或 `volumetric_weight`。带了的话，如果换线路后服务没变，费用可能仍是原线路的价格。只传真正要改的字段。
:::

以下情况拒绝修改线路，返回 `{ "error": "…", "code": "…" }`，这次请求里的其他字段也都不会修改：

| 情况 | 返回 | `code` |
|---|---|---|
| 线路不是你自己组织的，或者不存在 | `400` | `route_not_found` |
| 运单已经有路段（按线路生成的分段子运单，或者已经下单配送） | `409` | `waybill_has_legs` |
| 这张运单本身是别的运单的一个路段 | `409` | `waybill_is_leg` |
| 线路有多个路段（分段线路） | `409` | `route_has_legs` |

分段线路只能在建单时通过 `route_id` 指定。只有一个路段或没有路段的线路可以用 `PATCH` 指定。

Node SDK 2.43.0：`UpdateWaybillRequest.route_id`、`UpdateWaybillRequest.product_category_id`。

重新计费在后台进行，响应返回后很快完成。

只改某个包裹的实测重量、尺寸、描述、图片或装载属性，用下面的[更新包裹](#更新包裹)接口，不用重推整张单。

## 更新包裹

```http
PATCH /api/waybills/{waybillNo}/packages/{packageNo}
```

建单后更新单个包裹，典型场景是仓库入库时回传实测的重量和尺寸。**任何运单状态都可以调用**，只改你传的字段。

- `{waybillNo}`：系统运单号或你的 `outTradeNo`。
- `{packageNo}`：系统包裹号或你的 `outParcelNo`，只在这张运单的包裹里查找。

请求体至少带一个字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `weight` | number | 重量（kg），大于 0。`piece_count` 大于 1 时是**单件**重量 |
| `length` / `width` / `height` | number | 尺寸（cm），大于 0 |
| `itemDesc` | string | 品名描述 |
| `photos` | string[] | 图片 URL，**追加**到包裹已有的图片后面，已有的 URL 会跳过，所以重试不会产生重复；传 `[]` 不做任何修改 |
| `load_properties` | object | 装载属性（如 `fragile` 易碎），**整体替换**包裹原有的设置，没传的属性沿用货物分类的设置 |

```json
{
  "weight": 3.2,
  "length": 30,
  "width": 25,
  "height": 12,
  "photos": ["https://example.com/inbound/PKG-001-1.jpg"]
}
```

改了重量或尺寸后，系统会按所有包裹重新计算运单的总重量和体积，运费随之重新计价，服务也可能按新重量重新选择。已经开票的费用会作废原发票，按新重量重新生成费用。只改描述、图片或装载属性不影响总量和费用。

`outParcelNo`、`productList` 和 `piece_count` 不能通过这个接口修改。

这个接口**强制**使用[兼容信封](#兼容信封)，永远返回 HTTP 200。参数错误、运单或包裹不存在、包裹已取消都返回 `code` `1000`，系统错误返回 `-1`。成功时 `data` 返回包裹更新后的字段，`photos` 是全部图片：

```json
{
  "code": 0,
  "success": true,
  "message": "Package updated successfully",
  "extra": null,
  "data": {
    "waybillNo": "TH24020001",
    "packageNo": "TH24020001A1",
    "outParcelNo": "PKG-001",
    "weight": 3.2,
    "length": 30,
    "width": 25,
    "height": 12,
    "itemDesc": "Clothes",
    "photos": ["https://example.com/inbound/PKG-001-1.jpg"],
    "load_properties": {}
  }
}
```

Node SDK：`client.waybills.updatePackage(waybillNo, packageNo, { weight, length, width, height, itemDesc, photos, load_properties })`。

## 取消运单

```http
DELETE /api/waybills/{waybillNo}
```

只有处于可取消状态的运单才能取消，否则返回 `400`。运单不存在返回 `404`。

:::note
`DELETE` 的签名字段放在 **JSON body** 里，和 `POST` 一样。
:::

可取消的状态是 `draft`、`created` 和 `accepted`。

**合并主运单**只能在仓库打包之前取消：

- 主运单已经有包裹（仓库已经把打好的箱子加成它的包裹）时，返回 `409`。
- 刚创建、正在通知仓库合并时（`request_wms_consolidation: true`，创建后几秒内），返回 `409`，稍后重试即可。
- 如果已经通知了 Alpha WMS 合并，会先取消 WMS 里的合并任务：WMS 已经完成这个任务时返回 `409`；WMS 连不上或拒绝时返回 `502`，主运单保持不变，可以稍后重试。
- 取消成功后，原来的运单可以重新合并。

### 客户的打包申请

客户在你的应用里申请打包（把几票货合并寄出、称重后再付款）时，创建一票合并主运单，传 `request_wms_consolidation: true` 让仓库马上开始合并，并用 `packing_mode` 告诉仓库怎么打包：

```http
POST /api/waybills/consolidated-waybills
{
  "waybill_ids": ["<原运单 ID>", "<原运单 ID>"],
  "request_wms_consolidation": true,
  "packing_mode": "repack"
}
```

`waybill_ids` 必填，是要合并的原运单的 ID（UUID）。其余字段可以不传：不传收件人时用路线终点的地址，不传服务时用原运单共同的服务（原运单没有服务或服务不同时返回 `400`），不传路线时由系统选，见[主运单的路线](#主运单的路线)。

| `packing_mode` | 说明 |
|---|---|
| `as_is` | 原包出库：每个包裹按原样发出 |
| `repack` | 拆包合并：仓库可以拆开包裹，把里面的货物重新分装到箱子里 |

不传时由 WMS 按默认方式处理。`packing_mode` 保存在主运单上，运单详情（`GET /api/waybills/{waybillNo}`）会返回它。重新合并一票草稿主运单时要重新传：不传会清空原来的值。

主运单在仓库打包前是 `draft`，没有包裹；仓库每打好一箱，就加成它的一个包裹（运单详情的 `packages[]`，有重量、尺寸和图片）。仓库打包之前，客户可以用上面的取消接口撤回申请。

**原运单已经合并过**：原来的合并主运单已经不是草稿（已取消的不算），或者已有付清的账单时，不能重新合并，返回 `400`，`error` 说明是哪一票主运单和原因。重试不会成功，请不要自动重试。

**收到款项或水单后，草稿主运单会锁定**：用同一批原运单再次调用这个接口，会更新它们的草稿主运单。主运单或它任何一段分段子运单的发票收到款项或水单后，就不能再这样更新，返回 `400`，`error` 说明原因：

| 主运单或分段子运单的发票 | 重新合并 |
|---|---|
| 只打开了付款（二维码、银行卡付款页，或还没上传水单的银行转账） | 可以 |
| 已上传水单，等待核验 | 返回 `400`，直到水单被退回或付款被取消 |
| 已收到部分或全部款项 | 返回 `400`，直到退款 |

[自动合并](/guide/tms/settings/automation#按规则自动合并运单)（`POST /api/waybills/auto-consolidate`）不会再往锁定的主运单里加运单，而是新建一票。锁定不影响仓库：打好的箱子照常加进主运单。

重新合并不会取消已经打开的付款，客户仍然可以付之前的二维码。

**主运单的体积重按箱子尺寸自动计算**：新增箱子（`POST /api/waybills/{waybillNo}/packages`）、拆分箱子或[更新包裹](#更新包裹)的尺寸时，主运单的 `volumetric_weight` 会更新为所有箱子的长 × 宽 × 高（cm）÷ 6000 之和，不用另外传。没有尺寸的箱子不计入。

按公斤计费的价格表因此按实际重量与体积重中较大者计费，和运费试算（`POST /api/shipping-fee`）一致。例如一个 60 × 50 × 40 cm、2.3 kg 的箱子按 20 kg 计费。价格表设置了 `actual_weight_only: true` 时，仍只按实际重量计费。

已有的主运单不会自动重算，箱子有变化时才更新。普通运单不受影响，仍用你传的体积重。

Node SDK 2.37.0：`ConsolidateWaybillsRequest.packing_mode`、`WaybillDetails.packing_mode`。

查看打包申请的进度：原运单的 `consolidated_into` 指向它所在的主运单（`package_count` 为 `0` 表示还没打包），主运单的 `consolidated_waybills` 列出它的原运单，列表传 `consolidation_states=none,requested` 可以排除已经打包的原运单，见[合并关系和包裹的快递公司](#合并关系和包裹的快递公司)。打好的箱子订了快递后，`supplements[].provider` 是快递公司。

### 主运单的路线

创建合并主运单时，按下面的顺序确定路线，用最先得到的那一条：

1. 你传的 `route_id`。它必须是你自己组织的线路，否则返回 `400`。传了就用这一条，不再看下面几步。
2. 从原运单当前所在站点出发的派送路线：优先选终点服务区域包含收件邮编的那条，没有时用这个站点的默认派送路线。
3. 所有原运单共同的路线。
4. 按 Alpha Cargo 平台为你的组织配置的线路规则选出的路线，和[创建运单](#常用可选字段)时一样。

都没有时，主运单没有路线。

- **多个路段的路线**：不管是哪一步选出的，都会为每个路段生成一张分段子运单（响应里的 `subWaybills`），运费记在分段子运单上，不记在主运单上。
- **线路规则选出的路线**不会用来补收件人，也不参与 `target_service_id` 的校验。前三步都得不到路线时，请求里必须传收件人。
- **重新合并**到已有的草稿主运单时，不会再按线路规则选路线。

### 客户选的服务

客户在你的应用里选了运输方式（例如“泰国陆运”），就把[列出客户可选的运输服务](./delivery.md#列出客户可选的运输服务)返回的那一项的 `id`（或它 `service_ids` 里的任意一个）作为 `target_service_id` 传给创建合并主运单的接口：

```http
POST /api/waybills/consolidated-waybills
{
  "waybill_ids": ["<原运单 ID>", "<原运单 ID>"],
  "target_service_id": "<客户选的那一项的 id>",
  "request_wms_consolidation": true
}
```

主运单用的就是客户选的服务，不会被组织的服务选择条件换成别的服务（选了陆运就是陆运，不会变成海运）：

- **会校验**：`target_service_id` 必须是“列出客户可选的运输服务”对这次合并会列出的选项，按主运单的客户类型和 `tags`，在这次合并可能走的路线上：主运单的路线（传的 `route_id` 或自动选的派送路线）、原运单共同的路线，或者按收件邮编确定的派送路线。不是的话返回 `400`，不会创建主运单。已停用的服务和增值服务都不能选。
- **按重量存成合适的一档**：选的是分档服务时，不管传的是哪一档，主运单都存成适合原运单总重量和体积的那一档，和运费试算的计价一致。
- **称重后只在同一服务的档位里调整**：仓库把打好的箱子加成主运单的包裹、或者重量尺寸有变化后，主运单换到同一服务里适合新重量的那一档，不会换成别的服务。不分档的服务保持不变。
- **重新合并**同一批原运单到它们的草稿主运单时，要重新传 `target_service_id`。

旧字段名 `service_id` 保持原来的行为：不校验，组织的服务选择条件仍可能把它换掉。只传 `target_service_id` 时才按上面的规则处理；两个都传时以 `target_service_id` 为准。Node SDK 不需要升级，请求和返回的类型没有变化。

## 申请退回寄件人

客户退货时，可以要求把还没发出的包裹退回寄件人，而不是继续集运、出库。只有运单的拥有方可以申请。

```http
POST /api/waybills/{waybillNo}/return
{ "note": "客户退货，订单 #91002" }
```

`note` 选填，最多 500 个字符，写原因或退回地址。请求体可以只有签名字段。成功返回：

```json
{
  "waybill_no": "TH26110001",
  "return_requested_at": "2026-11-22T08:00:00.000Z",
  "return_note": "客户退货，订单 #91002"
}
```

- **什么时候可以申请：** 包裹还在送往仓库的路上、已经入库、或已经装进还没出库的集运单，都可以。一旦包含它的集运单（任意一层）已经离开仓库或已经申请出库，返回 `409`。
- **已取消或已退回**的运单返回 `400`；运单不存在或不是你的，返回 `404`。
- **重复申请**不会改变什么，返回第一次申请的时间和备注。
- 申请之后，这票货不会再被集运，包含它的集运单也不能申请出库，直到撤回申请。
- 申请只是一条指示：不会取消运单或它的账单，不会改变运单状态，也不会写入轨迹事件。

申请之后，[运单详情](#详情)多出两个字段：`return_requested_at`（申请时间，未申请时为 `null`）和 `return_note`。

撤回申请，包裹照常继续流转：

```http
DELETE /api/waybills/{waybillNo}/return
```

返回 `{ "waybill_no": "TH26110001", "return_requested_at": null }`。运单没有申请时调用也返回成功。签名字段和取消运单一样放在 JSON body 里。

## 面单 PDF

```http
GET /api/waybills/{waybillNo}/label
```

直接返回 `application/pdf` 二进制流，不是 JSON。可选 query 参数 `packageId` 用于只打某一个包裹的面单。

- `packageId` 可以填包裹 ID、包裹号或你传的 `outParcelNo`，三者任选其一。包裹不在这张运单上返回 `404`。
- 不传 `packageId` 时，所有包裹的面单合并成一个 PDF 返回。
- 运单（或它的某个路段）交给了自带面单的承运商（如 J&T）时，返回的是承运商的面单，草稿运单也一样。否则按适用的面单模板生成，草稿运单也能打：草稿以后还可能加包裹，所以草稿的模板面单上包裹数印成 `1 / N`。
- 交给自带面单的承运商、但承运商还没存好这个包裹的面单时返回 `409`（`{"error":"Label not ready: …"}`，兼容信封下 `code` 为 `1009`），几秒后重试即可。典型场景：草稿合并主运单的最后一个路段已交给承运商，之后通过新增包裹接口（`POST /api/waybills/{waybillNo}/packages`）补上打好的包裹。新增包裹会让承运商重新下单，下单完成后就能取到这个包裹的面单。如果这次下单或面单上传失败，会一直返回 `409`（不会改用模板面单），直到有人处理好这次下单。
- 每个包裹单独下单的承运商（如 J&T）给新包裹下单；整票只下一单的承运商不会下第二单，已下的单里不包含新包裹。
- Node SDK 的 `getLabel` 遇到这种情况抛出 `TMSApiError`，`statusCode` 为 `409`。

**PNG 面单**：只能打印图片的打印机（比如热敏卷纸打印机）可以加 `format=png`，返回一张 `image/png` 图片，不是 PDF。

| 参数 | 说明 |
|---|---|
| `format` | `pdf`（默认）或 `png` |
| `width` | 只在 `format=png` 时有效：图片宽度，像素，200–1600 的整数，默认 `384`（58 mm 打印机，8 点/mm）。面单按原比例缩放 |

不传 `packageId` 时，所有包裹的面单从上到下拼成一张 PNG。`format` 或 `width` 不合法时返回 `400`。Node SDK：`client.waybills.getLabel(waybillNo, { format: 'png', width: 384 })`。

批量打印：

```http
POST /api/waybills/batch-label
{ "waybill_nos": ["WB001", "WB002"] }
```

单次最多 100 张，返回合并后的 PDF。

单张面单接口（`GET /api/waybills/{waybillNo}/label`）会在响应头 `X-Sub-Package-No` 里带上面单上的承运商单号，不用再调一次接口去查：

- 传了 `packageId`：只有这个包裹的承运商单号。
- 没传 `packageId`：所有包裹的承运商单号，按包裹顺序用英文逗号分隔，例如 `JT0001234567,JT0001234568`。
- 承运商还没给单号的包裹不列出。没有任何包裹有承运商单号时（例如没有交给承运商、由 TMS 按模板生成的面单），不返回这个响应头。
- 批量打印接口不返回这个响应头。

Node SDK 的 `waybills.getLabelWithInfo(waybillNo, params)` 返回 `{ file, subPackageNos }`，`subPackageNos` 是承运商单号数组，没有时为空数组；`getLabel` 只返回面单文件。

## 预分配单号

需要先拿到单号再建单（比如要先印面单）时：

```http
POST /api/waybills/allocate-number
```

请求体除签名字段外可以为空，返回 `{ "number": "ABC1A748213905" }`。该功能需要组织启用自定义单号。

## 响应格式

系统有两种响应信封，**同一个接口返回哪种取决于请求方**，不影响请求体格式。

### 默认格式

成功直接返回数据本身，失败返回 `{"error":"..."}`，并且 **HTTP 状态码是真实的**：

```json
{ "error": "运单不存在" }
```

### 兼容信封

带上 `X-Legacy-Response: true` 时，或你的组织被配置为兼容模式时，返回统一信封，且 **HTTP 状态码永远是 200**，靠 `code` 判断成败：

```json
{
  "code": 1006,
  "success": false,
  "message": "运单不存在",
  "data": null,
  "extra": null
}
```

:::caution
包裹相关接口（新增包裹、拆分包裹、[更新包裹](#更新包裹)）**强制**使用兼容信封，永远返回 HTTP 200。接入这三个接口时务必检查 `code` 而不是 HTTP 状态码。
:::

新增包裹接口（`POST /api/waybills/{waybillNo}/packages`）成功时，`data` 除了原有字段，还会返回 `package_no`、`external_package_no` 和 `waybill_id`。`package_no` 与 `trackingNo` 是同一个系统包裹号，`external_package_no` 与 `outParcelNo` 是同一个外部包裹号。Node SDK 的 `addPackage` 返回的就是这个 `data`。

```json
{
  "code": 0,
  "success": true,
  "message": "success",
  "extra": null,
  "data": {
    "waybillNo": "TH24020001",
    "trackingNo": "TH24020001-002",
    "outParcelNo": "PKG-002",
    "displayParcelNo": "TH24020001-002",
    "package_no": "TH24020001-002",
    "external_package_no": "PKG-002",
    "waybill_id": "00000000-0000-0000-0000-000000000000"
  }
}
```

如果这张运单上已经有相同 `outParcelNo` 的包裹，返回 `code` `1008`（包裹重复），`extra` 里带上已有包裹的 `package_no`、`external_package_no` 和 `waybill_id`，所以重试同一个包裹时也能拿到系统包裹号（SDK 里在 `TMSApiError.details`）。只有草稿状态的运单能新增包裹。

### 错误码

| `code` | 含义 |
|---|---|
| `0` | 成功 |
| `-1` | 系统错误 |
| `1000` | 参数校验失败 |
| `1001` | 组织不存在 |
| `1002` | 签名验证失败 |
| `1003` | 运单重复 |
| `1004` | 发货地址未匹配到 |
| `1005` | 收货地址未匹配到 |
| `1006` | 运单不存在 |
| `1007` | 未分配承运方 |
| `1008` | 包裹重复 |
| `1009` | 面单未就绪：自带面单的承运商还没存好这个包裹的面单，稍后重试（见[面单 PDF](#面单-pdf)） |

## 运单状态

运单状态与轨迹事件类型是同一套枚举：

`draft`、`created`、`picked_up`、`accepted`、`delivering`、`delivered`、`failed`、`exception`、`canceled`、`rescheduled`、`returning`、`returned`、`in_transit_sorted`、`in_transit_hub_inbound`、`in_transit_hub_outbound`

其中 `in_transit_sorted`、`in_transit_hub_inbound`、`in_transit_hub_outbound` 是**可重复发生**的（货物会多次经过中转场）。

查询轨迹见[配送规划与跟踪](./delivery.md#查询运单轨迹)。
