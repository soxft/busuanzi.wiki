> Debug online through [apifox](https://busuanzi.apifox.cn)

Base URLs:

* <a href="https://busuanzi.9420.ltd">https://busuanzi.9420.ltd</a>

## Increment and Retrieve Data

POST /api

### Request Parameters

| Name                  | Location | Type   | Required | Description           |
|-----------------------|----------|--------|----------|-----------------------|
| x-bsz-referer         | header   | string | No       | Referrer URL          |
| Authorization         | header   | string | No       | Identifies user       |

> Example Response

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

> 200 Response

| Name                  | Location | Type   | Required | Description           |
|-----------------------|----------|--------|----------|-----------------------|
| Set-bsz-identity      | header   | string | No       | Sets user identity     |

### Response Results

| Status Code | Meaning        | Description | Data Model |
|-------------|----------------|-------------|------------|
| 200         | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Success     | Inline     |

## GET Retrieve Data Only

GET /api

### Request Parameters

| Name                  | Location | Type   | Required | Description           |
|-----------------------|----------|--------|----------|-----------------------|
| x-bsz-referer         | header   | string | No       | none                  |
| Authorization         | header   | string | No       | Identifies user       |

> Example Response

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

> 200 Response

### Response Results

| Status Code | Meaning        | Description | Data Model |
|-------------|----------------|-------------|------------|
| 200         | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | Success     | Inline     |

## Submit Data Only

PUT /api

### Request Parameters

| Name                  | Location | Type   | Required | Description           |
|-----------------------|----------|--------|----------|-----------------------|
| x-bsz-referer         | header   | string | No       | none                  |
| Authorization         | header   | string | No       | Identifies user       |

> Example Response

> 204 Response

### Response Results

| Status Code | Meaning        | Description | Data Model |
|-------------|----------------|-------------|------------|
| 204         | [No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5) | Success     | Inline     |
