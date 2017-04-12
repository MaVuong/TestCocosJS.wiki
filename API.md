
# Vkids



**Table of contents**

1. [Receipt](#receipt)

	1.1. [api/receipt/verify-POST](#apireceiptverify-post)

	1.1. [api/receipt/android-POST](#apireceiptandroid-post)

2. [Utils](#utils)

	2.1. [api/index/rate-GET](#apiindexrate-get)

3. [Download](#download)

	3.1. [api/download-POST](#apidownload-post)



## Receipt
check thông tin mua bán google và apple
### api/receipt/verify [POST]
*kiểm tra thông tin mua bán của apple*

Request method: **POST**

**Argument**

|Name|Type|Header|Require|Descriptions|
|:---|:---|:---:|:---:|:---|
|receipt-data|string||||

**Return value**

|Name|Type|Descriptions|
|:---|:---|:---|
|status|int|
|message|string|

**Sample data**
```javascript
{"status": 1, "message": "verify receipt success."}
```
--

### api/receipt/android [POST]
*kiểm tra thông tin mua bán của google*

Request method: **POST**

**Argument**

|Name|Type|Header|Require|Descriptions|
|:---|:---|:---:|:---:|:---|
|signed_data|string||||
|signature|string||||

**Return value**

|Name|Type|Descriptions|
|:---|:---|:---|
|status|int|
|message|string|

**Sample data**
```javascript
//dữ liệu gửi lên có thể tham khảo ở đây
https://github.com/MaVuong/TestCocosJS/issues/44

//Response data
{"status": 1, "message": "verify receipt success."}
```
--

## Utils
các hàm khác
### api/index/rate [GET]
*kiểm tra có show rate app hay không*

Request method: **GET**

**Argument**

|Name|Type|Header|Require|Descriptions|
|:---|:---|:---:|:---:|:---|

**Return value**

|Name|Type|Descriptions|
|:---|:---|:---|
|status|int|
|rate|int|

**Sample data**
```javascript
{"status": 1, "rate": 1}
```
--

## Download
download API
### api/download [POST]
*download card data*

Request method: **POST**

**Argument**

|Name|Type|Header|Require|Descriptions|
|:---|:---|:---:|:---:|:---|
|filename|string|||e7ba5ff83a85e414ece584b0cce3319fd05708d9c9f6612abeb229a37603c02e|
|sv|int|||1: DROPBOX; 2: GITHUB, 3: FIREBASE|

**Return value**

|Name|Type|Descriptions|
|:---|:---|:---|
|status|int|
|url|string|url download

**Sample data**
```javascript
{
  "status": 1,
  "url": "https://www.dropbox.com/s/8evd7wkrvl260a7/e7ba5ff83a85e414ece584b0cce3319fd05708d9c9f6612abeb229a37603c02e.zip?dl=1"
}
```
--

