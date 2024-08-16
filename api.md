# API 文档

> [apifox 在线调试](https://apifox.com/apidoc/shared-3915ad4e-4383-4e95-988a-fdad828dc194)

Base URLs:

* <a href="https://busuanzi.9420.ltd">https://busuanzi.9420.ltd</a>

## POST 递增并获取数据

POST /api

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|x-bsz-referer|header|string| 否 |标识网址|
|Authorization|header|string| 否 |标识用户身份|

> 返回示例

> 200 Response

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Set-bsz-identity|header|string| 否 |设置用户标识|

```json
{
    "data": {
        "page_pv": 1,
        "page_uv": 1,
        "site_pv": 1,
        "site_uv": 1
    },
    "message": "ok",
    "success": true
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

## GET 仅获取数据

GET /api

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|x-bsz-referer|header|string| 否 |none|
|Authorization|header|string| 否 |标识用户身份|

> 返回示例

> 200 Response

```json
{
    "data": {
        "page_pv": 1,
        "page_uv": 1,
        "site_pv": 1,
        "site_uv": 1
    },
    "message": "ok",
    "success": true
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

## PUT 仅提交数据

PUT /api

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|x-bsz-referer|header|string| 否 |none|
|Authorization|header|string| 否 |标识用户身份|

> 返回示例

> 204 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|成功|Inline|