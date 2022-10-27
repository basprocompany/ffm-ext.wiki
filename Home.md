## WMS Open API

- Editing Histories
- Overview
- A. Definition
- B. External API
- 1. Purchase Order API
   - 1.1. Get purchase order API
   - 1.2. Create purchase order API
   - 1.3. Update purchase order API
   - 1.4. Cancel purchase order API
- 2. Sale Order API
   - 2.1. Create sale order API
   - 2.2. Update sale order API
   - 2.3. Cancel sale order API
   - 2.4. Update Sales order’s common info Api
   - 2.5. Add sale order airway bill
   - 2.6. Get detail SaleOrder
   - 2.7. Create multi sale order
   - 2.8. Add sale order packing slip
- 3. Product API
   - 3.1. Create product
   - 3.2. Update product
   - 3.3. Get All product
   - 3.4. Get detail product
- 4. Categories API
   - 4.1. Create category
   - 4.3. Get all categories
   - 4.4. Get category
- 5. Units API
   - 5.1. Create Unit
   - 5.2. Update Unit
   - 5.3. Get all Units


```
5.4. Get Unit ................................................................................................................................ 53
```
6. Tpls API ........................................................................................................................................... 54
    6.1. Get all Tpls ........................................................................................................................... 54
7. Warehouses API .............................................................................................................................. 55
    7.1. Get all Warehouses .............................................................................................................. 55
8. Reports API ..................................................................................................................................... 56
8.1. Get Inventory ........................................................................................................................... 56
9. Lock and Unlock inventory ............................................................................................................. 58
    9.1. Lock inventory ..................................................................................................................... 58
    9.2. Get lock inventory session ................................................................................................... 59
    9.3. Unlock inventory ................................................................................................................. 60
    9.4. Get unlock inventory ............................................................................................................ 61
C. Webhook .................................................................................................................................. 63
Webhook headers: ............................................................................................................................... 63
1.Inventory changes ............................................................................................................................. 65
2. Order status changes ........................................................................................................................ 66
3. Create saleOrders batch: ................................................................................................................. 66

## Editing Histories

```
Version Date Description
```
```
1.0.0.1 03/06/2022 Initial document
```
1.0.0.2 27/07/2022 (^) Updated
2.6 SaleOrder/Get detail SaleOrder
7.1 Report Api / Get Inventory
1.0.0.3 18/08/2022 (^) Updated

8. Lock and unlock inventory

1.0.0.4 19/09/2022 (^) Updated
2.7 Add create sale orders
2.8 Add packing slip url


```
1.0.0.5 24/10/2022 Updated
```
1. Update create SO
- Add attribute salesChannelCode
2. Define webhook
- Cretificate webhook be sent by Baspro

## Overview

```
This document will has main part, the first is External API. See below to get more detail.
```
## A. Definition

```
No. Field Name Desc Options Note
1 AssetTypeCode Loại hàng hóa FCTRY: Hàng nhập.
2 ConditionTypeCode Tình trạng hàng
hóa
DD_100: Hàng lỗi 100%
DD_50: Hàng lỗi 50%
DE: Hàng hết hạn
NEW: Hàng mới
WARRANTY: Hàng bảo hành
DD_10: Hàng lỗi 10%
3 Po.Type Loại phiếu nhập
kho
```
```
STD: Standard
TRSFR: Nhập chuyển kho nội bộ
4 BizType Loại phiếu xuất
kho
```
```
B2C: Business to Consume
B2B: Business to business
5 InventModel Loại hình xuất
của sản phẩm
```
```
FIFO:Vào trước ra trước
LIFO:Vào sau ra trước
N_DFN: Không xác định
FEFO: Sắp hết hạn xuất trước
```

LEFO: Ngày hết hạn cuối xuất
trước
6 OutboundMode Loại xuất TRSFR: Xuất chuyển kho nội
bộ.
BAN: Xuất bán.
EXT_TF: Xuất chuyển kho bên
ngoài.
7 ExtraServices Dịch vụ cộng
thêm

AMD Đồng kiểm theo sản
phẩm
COD Dịch vụ thu hộ
INS INS
MUL Hàng nhiều kiện
OBOX Dịch vụ mở hộp
PKUP Dịch vụ lấy hàng
PPOD Thu hồi chứng từ giấy
SVP Bảo hiểm
8 DiscountType Loại chiết khấu PERCENT: %
VALUE: tiền
9 StorageType Loại lưu trữ N_SRL: non serial
SRL: serial
10 TransactionType Loại giao dịch RECEIVED: nhập kho
SHIPPED: bàn gian vận chuyển
CONDITIONTYPE_CONVERT:
chuyển đổi tình trạng hàng hóa
RETURN: trả hàng
IN_TRANSIT: trung chuyển
LOST_CONFIRMED: xác nhận
hàng mất
ADJUST: điều chỉnh tồn kho
11 ActionType Hành động DECREMENT: giảm tồn
INCREMENT: tang tồn
12 ObjectType Loại đối tượng
tham chiếu

PO: Purchase order
SO: Sales order
13 Sales order status Trạng thái phiếu
xuất kho

```
NEW: Mới
PICKING: Đang lấy hàng
PICKED: Đã lấy hàng
PACKING: Đang đóng gói
PACKED: Đã đóng gói
```

SHIPPED: Đã bàn giao vận
chuyển
DELIVERED: Đã giao
CNCL: Hủy
R_TO_PAWAY: Hủy - Chờ
lưu kho
PT_AWAY_NG: Hủy - Đang
lưu kho
PT_AWAY: Hủy - Đã lưu kho
14 Purchase order status Trạng thái phiếu
nhập kho

NEW: Mới
PROCESSING: Đang xử lý
FINISHED: Đã hoàn tất
15 ShippingServiceCode Dịch vụ vận
chuyển

STD: Tiêu chuẩn
HTOC: Hỏa Tốc
16 MineType .pdf
.jpeg
.jpg
17 Product.Type Loại sản phẩm VIR_BUNDLE: sản phẩm
Combo ảo
SNGL: sản phẩm lẻ
18 SalesChannelCode Kênh bán hàng FB: Facebook
LAZADA: Lazada
SHOPEE: Shopee
TIKI: Tiki
WEB: Web
HARAVAN: Haravan
TIKTOK: TikTok
19 TplCode Danh sách nhà
vận chuyển

```
001 : Lazada Logistic
003 : VNpost
004 : Giao hàng tiết kiệm
006 : LEX Express
008 : Ninjavan
009 : Ahamove
010 : CÔNG TY TNHH MỘT
THÀNH VIÊN CHUYỂN PHÁT
NHANH THUẬN PHONG
011 : Supership
JNT: J&T Express
VTP: Viettel Post
SHOPEE: Shopee Xpress
```

```
BEST: BEST Express
GRAB: GrabExpress
BE: beDelivery
GHN: Giao hàng nhanh
SNP: Snappy
TOP: Topship
SHOPEE_INSTANT: Shopee
Xpress Instant
TIKI: TIKI.VN
LALAMOVE: LalaMove
20 WarehouseCode Mã warehouse ở
Staging
```
```
HCM: Kho Hồ Chí Minh
```
## B. External API

```
API List
```
```
● Purchase Order API
● Sale Order API
● Product API
● Category API
● Unit API
● Tpl API
● Warehouse API
● Inventory Management API
Environments
```
We currently provide two main environments.
Sandbox Environment:
BaseUrl: https://ffm-ext-staging.baspro.vn
Production Environment
BaseUrl: https://ffm-ext.baspro.vn
Getting Started


In order to integrate with the WMS System. The following information will be issued by
Baspro. Those information needs to be kept highly confidential.
[clientCode] and [ClientSecret] will be provided by Baspro for each environment manually when
client requests
Please refer this docs as reference: https://auth0.com/docs/flows/concepts/clientcredentials
Authentication API

Your client app will call this API to get an “AccessToken”

```
Url BaseUrl/api/TokenAuth/ClientCredentialAuthenticate
```
```
Method HTTP GET
```
Header (^)
Input {
"clientCode": “BLH”,
"clientSecret": "<ClientSecret>"
}
Output {
"result": {
"accessToken": "accessToken",
"encryptedAccessToken": "encryptedAccessToken",
"expireInSeconds": 864000,
"userId": 125,
"requireChangePassword": false,
"refreshToken": "refreshToken"
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}


## 1. Purchase Order API

### 1.1. Get purchase order API

```
Url BaseUrl/api/purchase-order/{PoCode}
```
```
Method HTTP GET
```
Header (^) Authorization : “accessToken”
Input (^)
Output {


"result": {^
"warehouseCode": " HCM ",
"warehouseName": "Kho Hồ Chí Minh",
"clientName": "Mango",
"clientCode": "MGO",
"poCode": "POMGO7S9JQSUJ",
"externalCode": "PO000092",
"poDate": "2021- 01 - 06T18:18:20.927+07:00",
"status": "FNSH",
"assetTypeCode": "FCTRY",
"conditionTypeCode": "NEW",
"statusName": "Finished",
"assetTypeName": "New goods",
"conditionTypeName": "New",
"warehouseDisplayName": "HCM-Kho Hồ Chí Minh",
"clientDisplayName": "MGO-Mango",
"exceptionItems": [
{
"sku": "SkuProduct1",
"qty": 10,
"reason": "Lý do ngoại lệ 1 của sản phẩm 1"
},
{
"sku": "SkuProduct1",
"qty": 3,
"reason": "Lý do ngoại lệ 2 của sản phẩm 1"
},
{
"sku": "SkuProduct2",
"qty": 5,
"reason": "Lý do ngoại lệ sản phẩm 2"
}
]
},
"targetUrl": null,
"success": true,


```
"error": null,^
"unAuthorizedRequest": false,
"__abp": true
}
```
### 1.2. Create purchase order API

```
Url BaseUrl/api/purchase-order
```
```
Method HTTP POST
```
Header (^) Authorization : “accessToken”


Input {
"clientCode": “BLH”,
"warehouseCode": "HCM",
"externalCode": "PO0000012",
"type": "STD",
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"contactName": "Baspro_contact",
"contactPhone": "1234567890",
"shippingDate": "2020- 08 - 06T08:24:03.201Z",
"note": "note",
"items": [
{
"sku": "694150157177",
"externalCode": "",
"orderQty": 100
},
{
"sku": "",
"externalCode": "httm1",
"orderQty": 100
},
{

"sku": "",
"externalCode": "httm4",
"orderQty": 100
}
]
}


```
Output {
"result": {
"code": "POTTTVGW4FB6M"
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
Yes clientCode String Client code
Yes warehouseCode String BASPRO warehouse code
Yes purchaseOrderCode String Client purchase order code
Yes type String Type of purchase order. Default is STD.
No supplierCode String Supplier’s code
```
```
Yes contactName String Contact name
Yes contactPhone String Contact phone
No shippingDate DateTime the date that goods will be shipped
```
```
No note String Note for purchase order
Yes assetTypeCode String Type of product. Default is FCTRY.
Yes conditionTypeCode String Type of product’s condition.
sku String Stock keeping unit
Yes orderQty decimal Order quantity
externalCode^ String^ Product code of your system^
```
Note: Sku and ExternalCode, required one of them but not all.


### 1.3. Update purchase order API

```
Url BaseUrl/api/purchase-order
```
```
Method HTTP PUT
```
```
Header Authorization : “accessToken”
```
```
Input {
"clientCode": "BLH",
"warehouseCode": "HCM",
"externalCode": "PO0000012",
"type": "STD",
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"contactName": "Baspro_contact",
"contactPhone": "1234567890",
"shippingDate": "2020- 08 - 06T08:24:03.201Z",
"note": "note",
"items": [
{
"sku": "694150157177",
"orderQty": 100
},
{
"sku": "7819888909409",
"externalCode": "",
"orderQty": 100
},
{
"sku": "",
"externalCode": "httm4",
```

```
"orderQty": 100
}
]
}
```
```
Output {
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
Yes purchaseOrderCode String Client purchase order code
Yes clientCode String Client’s code
Yes warehouseCode String BASPRO warehouse Code
No supplierCode String Supplier’s code
Yes contactName String Contact name
Yes contactPhone String Contact phone
No shippingDate DateTime the date that goods will be shipped
No note String Note for purchase order
Yes assetTypeCode String Type of product. Default is FCTRY.
Yes conditionTypeCode String Type of product’s condition.
sku^ String^ Stock keeping unit^
Yes orderQty decimal Order quantity
externalCode^ String^ Product code of your system^
```
Note: Sku and ExternalCode, required one of them but not all.

### 1.4. Cancel purchase order API


```
Url BaseUrl/api/purchase-order/cancel
```
```
Method HTTP PUT
```
Header (^) Authorization : “accessToken”
Input {
"clientCode": "BLH",
"purchaseOrderCode": "PO000001",
"note": "Input reason"
}
Output {
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
Require Name Data type Description
Yes purchaseOrderCode String Client purchase order code
Yes clientCode String Client code
Yes note String Cancel reason

## 2. Sale Order API

### 2.1. Create sale order API

```
Url BaseUrl/api/sale-order
```

Method HTTP POST

Header Authorization : “accessToken”


Input {
"clientCode": “BLH”,
"warehouseCode": "HCM",
"saleOrderCode": "SO0000011",
"bizType": "B2C",
"shippingServiceCode": "2H",
"outboundMode": "BAN",
"inventModel": "FIFO",
"tplCode": "001",
"customerCode": "KH001",
"customerPhone": "1234567890",
"customerName": "khách 02",
"shippingDistrictCode": "Quận Đống Đa",
"shippingWardCode": "Phường Khâm Thiên",
"shippingAddressNo": "6A Hoàn Kiếm",
"isClientPickup": false,
"isNoPack": false,
"isLabelling": true,
"isShippable": true,
"cod": 1000,
"shippingFee": 100,
"packingNote": "1223",
"shippingNote": "cho xem hàng",
"markPreOrder": true,
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000,
“extraServices”: [‘AMD’,’COD’]
"items": [
{
"sku": "489700743845",
“externalCode”: “”,
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"orderQty": 10,
"price": 0,


```
"vatPercent": 0,^
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000
},
{
"sku": "",
“externalCode”: “123455”,
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"orderQty": 10,
"price": 0,
"vatPercent": 0,
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000
}
]
}
```
```
Output {
"result": {
"code": "SOTTTZQWBPGE9"
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
```
Yes clientCode String Client code

Yes warehouseCode String BASPRO warehouse code


Yes saleOrderCode String Client sale order code

Yes bizType String A form of transaction between businesses.

Yes shippingServiceCode String A service provided by many international
shipping companies

Yes outboundMode String A type of product’s outbound

No inventModel String A rule for allocating products.

No tplCode String third party logistics code

Yes customerCode String Customer code

No customerName String Customer Name

No customerPhone String Customer Phone

Yes shippingDistrictCode String Shipping district name

No shippingWardCode String Shipping ward name

No shippingAddressNo String Address number and street name

No isClientPickup boolean htt true : client pickup by themselves

No isNoPack boolean = true: no need to pack goods before delivery

No isLabelling boolean = true : label goods before delivery

No isShippable boolean = true: This SO can be shipped

No cod Decimal Cash on delivery

No shippingFee Decimal the cost used to ship items to a buyer

No packingNote string Note for pack products

No shippingNote string Note for delivery

No markPreOrder boolean = true : create an order placed for an item that is not
yet released

No discountType string discount type : “VALUE”

No discountVal decimal discount value : 10000 of saleorder

Yes totalAmount decimal total amount of sale order

No extraServices Object List of extra service’s codes, such as COD,
AMD, OBOX, PKUP ...

Yes items Object List product order


```
sku string sku of product
externalCode^ String^ Product code of your system^
Yes assetTypeCode string assetTypeCode
Yes conditionTypeCode string conditionTypeCode
Yes orderQty decimal order Qty product of sale order
Yes price decimal price.
No vatPercent decimal tax value
No discountType string discount type. “VALUE”
No discountVal decimal discount value of product.
Yes totalAmount decimal total amount of product.
```
Note: Sku and ExternalCode, required one of them but not all.

### 2.2. Update sale order API

```
Url BaseUrl/api/sale-order
```
```
Method HTTP PUT
```
Header (^) Authorization : “accessToken”


Input {
"saleOrderCode ": "SO000001",
"clientCode": "ClientCode",
"warehouseCode": "HCM",
"outboundMode": "SELL",
"inventModel": "FIFO",
"tplCode": "KRR",
"customerCode": "KH003",
"customerPhone": "2345678990",
"customerName": "khách 03",
"shippingDistrictCode": "Quận Đống Đa",
"shippingWardCode": "Phường Khâm Thiên",
"shippingAddressNo": "1 Hoàn kiếm",
"isClientPickup": false,
"isNoPack": false,
"isLabelling": true,
"isShippable": true,
"cod": 50,


"shippingFee": 0,^
"packingNote": "note lai",
"shippingNote": "cho xem hàng",
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000,
"items": [
{
"sku": "489700743845",
“externalCode” :””,
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"orderQty": 10,
"price": 0,
"vatPercent": 0,
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000
},
{
"sku": "",
“externalCode” :”123456”,
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"orderQty": 10,
"price": 0,
"vatPercent": 0,
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000
},
]
}


```
Output {
"targetUrl": null,
```
```
"success": true,^
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
```
Yes saleOrderCode String Client sale order code

Yes clientCode String Client code

Yes warehouseCode String BASPRO warehouse code

Yes outboundMode String A type of product’s outbound

No inventModel String A rule for allocating products.

No tplCode String third party logistics code

Yes customerCode String Customer code

No customerName String Customer Name

No customerPhone String Customer Phone

Yes shippingDistrictCode String Shipping district name

No shippingWardCode String Shipping ward name

No shippingAddressNo String Address number and street name

No isClientPickup boolean =true : client pickup by themselves

No isNoPack boolean = true: no need to pack goods before delivery

No isLabelling boolean = true : label goods before delivery

No isShippable boolean = true: this SO can be shipped

No cod Decimal Cash on delivery

No shippingFee Decimal the cost used to ship items to a buyer

No packingNote string Note for pack products

No shippingNote string Note for delivery

No discountType string discount type : “VALUE”


```
No discountVal decimal discount value : 10000 of saleorder
Yes totalAmount decimal total amount of sale order
Yes items Object List product order
sku^ string^ sku of product^
externalCode String Product code of your system
Yes assetTypeCode string assetTypeCode
Yes conditionTypeCode string conditionTypeCode
Yes orderQty decimal order Qty product of sale order
Yes price decimal price.
No vatPercent decimal tax value
No discountType string discount type. “VALUE”
No discountVal decimal discount value of product.
Yes totalAmount decimal total amount of product.
```
Note: Sku and ExternalCode, required one of them but not all.

### 2.3. Cancel sale order API

```
Url BaseUrl/api/sale-order/cancel
```
```
Method HTTP PUT
```
Header (^) Authorization : “accessToken”
Input {
"clientCode": "BLH",
"saleOrderCode": "SO000001",
"note": "khách không lấy"
}


```
Output {
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
Yes saleOrderCode String A salesorder’s code that need to cancel
Yes clientCode String Client’s code
Yes note String Cancel’s reason
```
### 2.4. Update Sales order’s common info Api

```
Url BaseUrl/api/sale-order/update-info
```
```
Method HTTP POST
```
```
Header Authorization : “accessToken”
```
```
Input {
"clientCode": "BLH",
"saleOrderCode": "SO0000011",
"tplCode": "001",
“extraServices”: [‘AMD’,’COD’],
“trackingCode”: “trackingcode”
}
```

```
Output {
"isUpdated": true,
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
Yes clientCode String Client code
Yes saleOrderCode String Client sale order code
Yes tplCode String third party logistics code
No extraServices Object List of extra service’s codes, such as COD,
AMD, OBOX, PKUP ...
```
### 2.5. Add sale order airway bill

```
Url BaseUrl/api/sale-order/add-awb
```
```
Method HTTP PUT
```
Header (^) Authorization : “accessToken”
Input {
"saleOrderCode": "SOBASPRO001",
"mimeType": ".pdf",
"data": "encode file to base 64 string."
"file": "File",
}


```
Output {
"success":”FullPath”,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
Yes saleOrderCode String Sale order code
No mimeType String Mime type (.pdf, .jpeg, .jpg)
No data String Encode file to base64 string.
No file File File object
```
Input data or input file (require)

### 2.6. Get detail SaleOrder

```
Url BaseUrl/api/sale-order/get
```
```
Method HTTP POST
```
Header (^) Authorization : “accessToken”
Input {
"clientCode": "BLH",
"codes": ["<orderCode>"]
}


Output {
"result": [
{
"clientCode": " BLH ",
"warehouseCode": "HCM",
"code": "SOJYHGHXZEKRI",
"externalCode": "UPNPRCYIO1111",
"bizType": "B2C",
"shippingServiceCode": "STD",
"tplCode": null,
"soStatusCode": "NEW",
"inputChannelCode": "API",
"outboundMode": "BAN",
"totalWeight": 0,
"totalVolume": 0,
"isClientPickup": false,
"isNoPack": false,
"isLabelling": false,
"isShippable": false,
"isRequiredAWB": false,
"soDate": "2022- 07 - 20T13:58:58.310909+07:00",
"expectedDeliveryDate": "2022- 07 - 21T13:58:58.338751+07:00",
"actualDeliveryDate": null,
"handOnDate": null,
"returnedDate": null,
"canceledDate": null,
"customerName": "Rosianna Silaban",
"customerPhone": "85217614244",
"shippingFullAddress": "anna vietnam, Phường Phong Phú + Quận 1, Hồ Chí
Minh",
"shippingNote": null,


"problemNote": null,^
"packingNote": null,
"canceledNote": null,
"statusName": "New",
"creatorUserName": null,
"canceledByName": null,
"inputChannelName": "API",
"outboundModeName": "Sale",
"clientName": null,
"warehouseName": null,
"cod": 0,
"shippingFee": 0,
"tplName": null,
"customerCode": "rosiannasilaban",
"shippingServiceName": "Standard",
"confirmPackingNote": null,
"warrantyInfo": null,
"receiverName": "Rosianna Silaban",
"receiverPhone": "852176142441",
"customerFullAddress": null,
"inventModel": null,
"urlAWB": null,
"amount": 149000,
"discountType": "VALUE",
"discountVal": 0,
"totalAmount": 149000,
"taxAmount": 0,
"inventModelName": "",
"salesChannelCode": null,
"salesChannelName": null,
"insuranceFee": 0,
"trackingCode": null,
"requireExpiredDateWhenPacking": false,
"items": [
{
"sku": "LK0000010633",



"productName": "Tập crabit 100 trang",^
"unitName": "Cuốn",
"price": 149000,
"vatPercent": 0,
"orderQty": 1,
"packedQty": 0,
"conditionTypeName": "New",
"assetTypeName": "For sale"
}
],
"id": 2325
},
{
"clientCode": " BLH ",
"warehouseCode": "HCM",
"code": "SOIW2RMBAA1XB",
"externalCode": "UPNPRCYIO1113",
"bizType": "B2C",
"shippingServiceCode": "STD",
"tplCode": null,
"soStatusCode": "NEW",
"inputChannelCode": "API",
"outboundMode": "BAN",
"totalWeight": 0,
"totalVolume": 0,
"isClientPickup": false,
"isNoPack": false,
"isLabelling": false,
"isShippable": false,
"isRequiredAWB": false,
"soDate": "2022- 07 - 20T14:17:01.941085+07:00",
"expectedDeliveryDate": "2022- 07 - 21T14:17:01.958923+07:00",
"actualDeliveryDate": null,
"handOnDate": null,
"returnedDate": null,
"canceledDate": null,



"customerName": "Rosianna Silaban",^
"customerPhone": "852176142442",
"shippingFullAddress": "anna vietnam, Phường Phong Phú, Quận 1, Hồ Chí
Minh",
"shippingNote": null,
"problemNote": null,
"packingNote": null,
"canceledNote": null,
"statusName": "New",
"creatorUserName": null,
"canceledByName": null,
"inputChannelName": "API",
"outboundModeName": "Sale",
"clientName": null,
"warehouseName": null,
"cod": 0,
"shippingFee": 0,
"tplName": null,
"customerCode": "rosiannasilaban2",
"shippingServiceName": "Standard",
"confirmPackingNote": null,
"warrantyInfo": null,
"receiverName": "Rosianna Silaban",
"receiverPhone": "852176142442",
"customerFullAddress": null,
"inventModel": null,
"urlAWB": null,
"amount": 149000,
"discountType": "VALUE",
"discountVal": 0,
"totalAmount": 149000,
"taxAmount": 0,
"inventModelName": "",
"salesChannelCode": null,
"salesChannelName": null,
"insuranceFee": 0,


```
"trackingCode": null,^
"requireExpiredDateWhenPacking": false,
"items": [
{
"sku": "LK0000010633",
"productName": "Tập crabit 100 trang",
"unitName": "Cuốn",
"price": 149000,
"vatPercent": 0,
"orderQty": 1,
"packedQty": 0,
"conditionTypeName": "New",
"assetTypeName": "For sale"
}
],
"id": 2327
}
],
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
### 2.7. Create multi sale order

```
Url BaseUrl/api/sale-orders
```
```
Method HTTP POST
```
Header (^) Authorization : “accessToken”


Input [


{^
"clientCode": "BLH",
"warehouseCode": "HCM",
"saleOrderCode": "SO0000011",
"bizType": "B2C",
"shippingServiceCode": "2H",
"outboundMode": "BAN",
"inventModel": "FIFO",
"tplCode": "001",
"customerCode": "KH001",
"customerPhone": "1234567890",
"customerName": "khách 02",
"shippingDistrictCode": "Quận Đống Đa",
"shippingWardCode": "Phường Khâm Thiên",
"shippingAddressNo": "6A Hoàn Kiếm",
"isClientPickup": false,
"isNoPack": false,
"isLabelling": true,
"isShippable": true,
"cod": 1000,
"shippingFee": 100,
"packingNote": "1223",
"shippingNote": "cho xem hàng",
"markPreOrder": true,
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000,
“extraServices”: [‘AMD’,’COD’]
"items": [
{
"sku": "489700743845",
“externalCode”: “”,
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"orderQty": 10,
"price": 0,


```
"vatPercent": 0,^
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000
},
{
"sku": "",
“externalCode”: “123455”,
"assetTypeCode": "FCTRY",
"conditionTypeCode": "SONG",
"orderQty": 10,
"price": 0,
"vatPercent": 0,
"discountType": "VALUE",
"discountVal": 10000,
"totalAmount": 100000
}
]
}
]
```
```
Output {
Result: boolean (Succes or not)
}
```
### 2.8. Add sale order packing slip

```
Url BaseUrl/api/sale-order/ add-packing-slip
```
```
Method HTTP PUT
```
```
Header Authorization : “accessToken”
```

```
Input {
"saleOrderCode": "SOBASPRO001",
"mimeType": ".pdf",
```
```
"data": "encode file to base 64 string."^
"file": "File",
}
```
```
Output {
"success":”FullPath”,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
Yes saleOrderCode String Sale order code
No mimeType String Mime type (.pdf, .jpeg, .jpg)
No data String Encode file to base64 string.
No file File File object
```
Input data or input file (require)

## 3. Product API

### 3.1. Create product

```
Url BaseUrl/api/products
```
```
Method httpPost
```
```
Header Authorization : “accessToken”
```

Input {
"sku": "httm3",
"name": "hu tieu mì tiềm",
"clientCode": "BLH",
"unitCode": "Hop",
"categoryCode": "mypham",

"storageType": "N_SRL",^
"inventModel": "FIFO",
"type": "SNGL",
"externalCode": "httm3",
"thumbnailUrl": "",
"color": "Yellow",
"branchName": "ABC",
"madeIn": "VN",
"lengthOfSerialNo": 0,
"isWarranty": 0,
"warrantyDuration": 0
}


```
Output {
"result": {
"sku": "httm3",
"name": "hu tieu mì tiềm",
"clientCode": “BLH”,
"unitCode": "Hop",
"categoryCode": "mypham",
"storageType": "N_SRL",
"inventModel": "FIFO",
"type": "SNGL",
"externalCode": "httm3",
"thumbnailUrl": "",
"color": "Yellow",
"branchName": "ABC",
"madeIn": "VN",
"lengthOfSerialNo": 0,
"isWarranty": 0,
"warrantyDuration": 0
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
```
```
"__abp": true
}
```
```
Require Name Data type Description
```
Yes sku String Sku of product

Yes name String Product name

Yes clientCode String Client’s code

Yes unitCode String Unit of product

Yes categoryCode String Category of product

Yes storageType String Storage type of product


```
Yes inventModel String Invent model of product for outbound mode
```
```
Yes type String Type of product
Yes externalCode String Product code of your system
No thumbnailUrl String Url Image
No color String Color
No branchName String Branch name of product
No madeIn String Made In
Yest lengthOfSerialNo String Serial length
No isWarranty String Is product warranty? - true or false
No warrantyDuration String Warranty duration of product.
```
### 3.2. Update product

```
Url BaseUrl/api/products
```
```
Method httpGet
```
Header (^) Authorization : “accessToken”
Input {
"sku": "httm3",
"newSKU": "httm_newSKU",
"name": "hu tieu mì tiềm",


"clientCode": “BLH”,^
"unitCode": "Hop",
"categoryCode": "mypham",
"storageType": "N_SRL",
"inventModel": "FIFO",
"type": "SNGL",
"externalCode": "httm3",
"thumbnailUrl": "",
"color": "Yellow",
"branchName": "ABC",
"madeIn": "VN",
"lengthOfSerialNo": 0,
"isWarranty": 0,
"warrantyDuration": 0
}


```
Output {
"result": {
"sku": "httm3",
"name": "hu tieu mì tiềm",
"clientCode": “BLH”,
"unitCode": "Hop",
"categoryCode": "mypham",
"storageType": "N_SRL",
"inventModel": "FIFO",
"type": "SNGL",
"externalCode": "httm3",
"thumbnailUrl": "",
"color": "Yellow",
"branchName": "ABC",
"madeIn": "VN",
"lengthOfSerialNo": 0,
"isWarranty": 0,
"warrantyDuration": 0
},
"targetUrl": null,
```
```
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
Require Name Data type Description
```
Yes sku String Sku of product

Yes name String Product name

Yes clientCode String Client’s code

Yes unitCode String Unit of product

Yes categoryCode String Category of product

Yes storageType String Storage type of product


```
Yes inventModel String Invent model of product for outbound mode
```
```
Yes type String Type of product
Yes externalCode String Product code of your system
No thumbnailUrl String Url Image
No color String Color
No branchName String Branch name of product
No madeIn String Made In
Yest lengthOfSerialNo String Serial length
No isWarranty String Is product warranty? - true or false
No warrantyDuration String Warranty duration of product.
No newSKU String new SKU need to update
```
### 3.3. Get All product

```
Url BaseUrl/api/products?ClientCode={clientCode}&NumberOfProduct={numberOrProduc t}
```
```
Method httpGet
```
Header (^) Authorization : “accessToken”
Input


```
Output {
"result": {[
"sku": "httm3",
"name": "hu tieu mì tiềm",
"clientCode": “BLH”,
"unitCode": "Hop",
"categoryCode": "mypham",
"storageType": "N_SRL",
"inventModel": "FIFO",
"type": "SNGL",
"externalCode": "httm3",
"thumbnailUrl": "",
“length”: 10,
“width”: 10,
“height”: 10,
“weight”: 10,
"color": "Yellow",
"branchName": "ABC",
"madeIn": "VN",
"lengthOfSerialNo": 0,
"isWarranty": 0,
"warrantyDuration": 0
]},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
### 3.4. Get detail product

```
Url BaseUrl/api/products/bysku?ClientCode={clientCode}&sku={sku}
```

Method httpGet

Header Authorization : “accessToken”

Input (^)
Output {
"result": {
"sku": "httm3",
"name": "hu tieu mì tiềm",
"clientCode": “BLH”,
"unitCode": "Hop",
"categoryCode": "mypham",
"storageType": "N_SRL",
"inventModel": "FIFO",
"type": "SNGL",
"externalCode": "httm3",
"thumbnailUrl": "",
“length”: 10,
“width”: 10,
“height”: 10,
“weight”: 10,
"color": "Yellow",
"branchName": "ABC",
"madeIn": "VN",
"lengthOfSerialNo": 0,
"isWarranty": 0,
"warrantyDuration": 0
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,


```
"__abp": true^
}
```
## 4. Categories API

### 4.1. Create category

```
Url BaseUrl/api/categories
```
```
Method httpPost
```
Header (^) Authorization : “accessToken”
Input {
"code": {categoryCode},
"name": {categoryName},
"clientCode": {clientCode}
}
Output {
"result": {
"code": {categoryCode},
"name": {categoryName},
"clientCode": {clientCode}
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
Require Name Data type Description


```
Yes code String category code
```
Yes name String category name (^)
Yes clientCode String Client’s code
4 .2. Update category
Url BaseUrl/api/categories
Method httpPut
Header Authorization : “accessToken”
Input {
"code": {categoryCode},
"name": {categoryName},
"clientCode": {clientCode}
}
Output {
"result": {
"code": {categoryCode},
"name": {categoryName},
"clientCode": {clientCode}
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
Require Name Data type Description
Yes code String category code (^)


```
Yes name String category name
```
Yes clientCode String Client’s code (^)

### 4.3. Get all categories

```
Url BaseUrl/api/categories/client/{clientCode}
```
```
Method httpGet
```
Header (^) Authorization : “accessToken”
Input
Output {
"result": {[
{
"code": {categoryCode},
"name": {categoryName},
"clientCode": {clientCode}
}
] },
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}

### 4.4. Get category

```
Url BaseUrl/api/categories/client/{clientCode}/{code}
```
```
Method httpGet
```

Header (^) Authorization : “accessToken”
Input (^)
Output {
"result": {
"code": {categoryCode},
"name": {categoryName},^
"clientCode": {clientCode}
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}

## 5. Units API

### 5.1. Create Unit

```
Url BaseUrl/api/units
```
```
Method httpPost
```
Header (^) Authorization : “accessToken”
Input {
"code": {unitCode},
"name": {unitName},
"clientCode": {clientCode}
}


```
Output {
"result": {
"code": {unitCode},
"name": {unitName},
"clientCode": {clientCode}
},
"targetUrl": null,
"success": true,
"error": null,
```
```
"unAuthorizedRequest": false,^
"__abp": true
}
```
```
Require Name Data type Description
```
Yes code String unit code (^)
Yes name String unit name (^)
Yes clientCode String Client’s code

### 5.2. Update Unit

```
Url BaseUrl/api/units
```
```
Method httpPut
```
Header (^) Authorization : “accessToken”
Input {
"code": {unitCode},
"name": {unitName},
"clientCode": {clientCode}
}


```
Output {
"result": {
"code": {unitCode},
"name": {unitName},
"clientCode": {clientCode}
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
```
```
}
```
```
Require Name Data type Description
```
Yes code String unit code (^)
Yes name String unit name (^)
Yes clientCode String Client’s code (^)

### 5.3. Get all Units

```
Url BaseUrl/api/units/client/{clientCode}
```
```
Method httpGet
```
Header (^) Authorization : “accessToken”
Input (^)


```
Output {
"result": {[
{
"code": {unitCode},
"name": {unitName},
"clientCode": {clientCode}
}
] },
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
5 .4. Get Unit

```
Url BaseUrl/api/units/client/{clientCode}/{code}
```
```
Method httpGet
```
Header (^) Authorization : “accessToken”
Input


```
Output {
"result": {
"code": {unitCode},
"name": {unitName},
"clientCode": {clientCode}
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
6. Tpls API
```
6 .1. Get all Tpls

```
Url BaseUrl/api/tpls/client/{clientCode}
```
```
Method httpGet
```
Header (^) Authorization : “accessToken”
Input (^)
Output {
"result": {[
{
"code": {tplCode},
"name": {tplName}
}


```
} },
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
```
```
7. Warehouses API
```
7 .1. Get all Warehouses

```
Url BaseUrl/api/warehouses/client/{clientCode}
```
```
Method httpGet
```
Header (^) Authorization : “accessToken”
Input (^)
Output {
"result": {[
{
"code": {warehouseCode},
"name": {warehouseName}
}
} },
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}


8. Reports API

```
8 .1. Get Inventory
```
Url (^) BaseUrl/api/reports/inventory?WarehouseCode=&ClientCode=&Sku=&PageSiz
e=10&PageNumber=0
Method httpGet
Header Authorization : “accessToken”
Input (^) WarehouseCode = “HCM”
ClientCode = “BLH”
SKU = “SKU”
PageSize = 10
PageNumber=0


Output {
"result": {
"totalRows": 0,
"items": [{
"warehouseCode": "string",
"clientCode": "string",
"assetTypeCode": "string",
"conditionTypeCode": "string",
"warehouseName": "string",
"clientName": "string",
"sku": "string",
"externalCode": "string",
"productName": "string",
"unitName": "string",
"assetTypeName": "string",
"conditionTypeName": "string",
"onHand": 0,
"available": 0,
"waitingIn_Po": 0,
"waitingIn_To": 0,
"waitingOut_So": 0,
"waitingOut_To": 0,

"lostQty": 0^
}]
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}


9. Lock and Unlock inventory

```
9 .1. Lock inventory
```
Url (^) BaseUrl/api/lock-inventory
Method httpPut
Header (^) Authorization : “accessToken”
Input {
"lockExternalCode": " lockExternalCode ",
"warehouseCode": "HCM",
"assetTypeCode": "FCTRY",
"conditionTypeCode": "NEW",
"items": [
{
"sku": "SKU0001",
"externalCode": "EXC0001",
"qty": 1000,
"batchNumber": ""
}
]
}
Output {
"result": {
{


```
"code": "string",^
"success": true,
"errorMessage": "string"
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
}
```
9 .2. Get lock inventory session
Url
BaseUrl/api/lock-inventory
Method httpGet

Header (^) Authorization : “accessToken”
Input (^) ProductCode = “ProductCode”
AssetTypeCode = “FCTRY”
ConditionTypeCode = “NEW”
WarehouseCode = “HCM”
DateFrom = “<date from>”
ToFrom = “<to from>”
Keyword = “key word” PageSize
= 10
PageNumber = 1 //Value 0, 1, 2, 3 ....


```
Output {
"result": {
{
"totalCount": 0,
"items": [{
"code": "string",
"externalCode": "string",
"assetTypeCode": "string",
"conditionTypeCode": "string",
"warehouseCode": "string",
```
```
"sku": "string",
"productExternalCode": "string",
"lockQty": 0,
"unLockQty": 0,
"creationTime": "2022- 08 - 18T02:44:15.536Z"
}]
}
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
}
```
9 .3. Unlock inventory

```
Url BaseUrl/api/unlock-inventory
```
```
Method httpPut
```
```
Header Authorization : “accessToken”
```

```
Input {
"unlockExternalCode": "unlockExternalCode ",
"lockedExternalCode": "lockedExternalCode ",
"items": [{
"sku": "SKU0001",
"externalCode": "EXT0001",
"qty": 1000,
"batchNumber": ""
}]
}
```
```
Output {
"result": {
{
```
```
"code": "string",^
"success": true,
"errorMessage": "string"
},
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
}
```
9 .4. Get unlock inventory
Url
BaseUrl/api/unlock-inventory
Method httpGet

Header (^) Authorization : “accessToken”


Input (^) ProductCode = “ProductCode”
AssetTypeCode = “FCTRY”
ConditionTypeCode = “NEW”
WarehouseCode = “HCM”
DateFrom = “<date from>”
ToFrom = “<to from>”
Keyword = “key word” PageSize
= 10
PageNumber = 1 //Value 0, 1, 2, 3 ....
Output {
"result": {
{
"totalCount": 0,
"items": [{
"code": "string",
"externalCode": "string",
"assetTypeCode": "string",
"conditionTypeCode": "string",
"warehouseCode": "string",
"sku": "string",
"productExternalCode": "string",
"lockQty": 0,
"unLockQty": 0,
"creationTime": "2022- 08 - 18T02:44:15.536Z"
}]
}
"targetUrl": null,
"success": true,
"error": null,
"unAuthorizedRequest": false,
"__abp": true
}
}


```
C. Webhook
```
```
Webhooks will be sent for the following events
```
- Inventory changes
- Sale order status update
- Create sale order batch

Webhook headers:

```
All webhook request populated by Baspro includes headers key as below
Key Name Datatype Description
```
```
x-baspro-webhook-signature
string Request signature, used to check
the valid request, comes from
Baspro with a secret key.
```
```
EventName string Current webhook event name
```
```
Timestamp string Request timestamp
```
```
X-Request-Id string Request GUID
```
```
Sample HTTP Header:
Header Value
```
```
x-baspro-webhook-signature
sha256=5F- 72 - D3-F6-3E-FE-D7-5A- 90 - 90 - 12 - EB- 33 - EB-C0-D2-
3D-9E-BC-F6-D1- 39 - 4E-E7-F9-B4-7C-A3-A6- 33 - 2F- 08
```
```
EventName SO_STATUS_CHANGED
```
```
Timestamp 1604676089
```
```
X-Request-Id c98d53bf-f8d9-41b1-977d-a3f4e1936cd8
```
```
Verify a webhook create through the API
Webhooks create through the API by can be verified by calculating a digital signature. Each Webhook
request includes a “x-baspro-webhook-signature” header which is generated using the client secret, along
with the data sent in the request
To verify that the HTTP request came from BASPRO, compute the HMAC digest according to the
following algorithm and compare it to the value in the “x-baspro-webhook-signature” header. If they match,
you can be sure that the Webhook was sent from Baspro and the data has not been compromised
```

A simple webhook verification example in C# is shown below
private bool IsSignatureCompatible(string secret, string body)

{

if (!HttpContext.Request.Headers.ContainsKey("x-baspro-webhook-signature"))

{

return false;

}

var receivedSignature = HttpContext.Request.Headers["x-baspro-webhook-
signature"].ToString().Split("=");

string computedSignature;

switch (receivedSignature[0])

{

case "sha256":

var secretBytes = Encoding.UTF8.GetBytes(secret);

using (var hasher = new HMACSHA256(secretBytes))

{

var data = Encoding.UTF8.GetBytes(body);

computedSignature = BitConverter.ToString(hasher.ComputeHash(data));

}

break;

default:

throw new NotImplementedException();

}

return computedSignature == receivedSignature[1];

}

Configuration Data:
Once you register a webhook URL with Baspro, we will issue a HTTP POST request to the URL specified
every time an event occurs
The request “POST” parameters will contain JSON data relevant to the event that triggered the request.


1.Inventory changes

```
Body input
{
"ObjectType": "PO000001",
"ObjectCode": "EXT0001",
"TransactionType": "RECEIVED",
"WarehouseCode": "HCM",
"ActionTypeCode": "Increment",
"TimeChange": "2022- 10 - 21T10:20:52.801Z"
"Products": [
{
"Sku": "CA002",
"Qty": "2",
“AssetTypeCode": "FCTRY",
"ConditionTypeCode": "NEW",
"BatchNo": "BatchNo0001"
}
]
}
Field Data Type Description
ObjectType String Sale order: SO
Purchase order: PO
Transfer order: TO
ObjectCode String This code will be generated by WMS. Depending on the
actionTypeCode, the value could be Purchase order or Sale
order code
TransactionType String An action that makes inventory changes
WarehouseCode String The code of warehouse that is processing order
ActionTypeCode Decrement inventory
Increment inventory
TimeChange Time of transaction change
Products Array An array of items that are affected.
Sku String Unique identifier code of a product.
Qty String Quantity was changed inventory
```

```
AssetTypeCode String Type of assessment.
ConditionTypeCode String The condition of the product.
BatchNo String Batch number of product
```
2. Order status changes

```
Body input
{
"ObjectType": "PO", // [PO, SO, TO]
"ObjectCode": "EXT0001",
"StatusCode": "NEW",
"TimeChange": "2022- 10 - 21T10:20:52.801Z"
}
Field Data Type Description
ObjectType String Sale order: SO
Purchase order: PO
Transfer order: TO
ObjectCode String This code will be generated by WMS. Depending on the
actionTypeCode the value could be Purchase order or Sale
order code
StatusCode String Status of order changes
TimeChange Datetime Time of transaction change
```
3. Create saleOrders batch:

```
Body input
{
"SuccessOrders": [{
"SaleOrderCode": "ClientCode", //Code of client system
"FfmOrderCode": "FFMOrderCode", //Code of ffm system
}],
"FailOrders": [{
"SaleOrderCode": "ClientCode", //Code of client system
"ErrorMessage": "Error message"
}]
}
```
```
Field DataType Description
```

SuccessOrders Array List sale order create success

SaleOrderCode String This code of your system

FfmOrderCode String This code will be generated by FFM. Depending on the
actionTypeCode the value could be Purchase order or Sale
order code

FailOrders FailOrders List sale order create fail

SaleOrderCode This code of your system

ErrorMessage Error messages are validated


