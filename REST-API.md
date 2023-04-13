# Articles

| HTTP Method | Description                             | Resource              | Success Code | Failure Code |
|-------------|-----------------------------------------|-----------------------|--------------|--------------|
| POST        | [Create an article](#create-an-article) | /\<version\>/articles | 201          | 400, 403     |

## Create an Article

### Request Body Parameters

| Parameter        | Type   | Required |
|------------------|--------|----------|
| title            | string | Yes      |
| body             | string | Yes      |
| meta_description | string | Yes      |
| featured_image   | string | No       |

### Request

```shell
curl -X POST \
https://api.talel.io/v1/articles \
-H "Authorization: Bearer <access_token>" \
-H "Content-Type: application/json" \
-d '{"title": <str>, "body": <str>, "meta_description": <str>, "featured_image": <str>}'
```

### Success Response

```shell
201: CREATED

{
  "id" 1,
}
```

### Error Response

```shell
400: BAD REQUEST

{
  "error": {
    "message": "Missing request body",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
400: BAD REQUEST

{
  "error": {
    "message": "Expected '<key>' key",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
403: FORBIDDEN

{
  "error": {
    "message": "No authorization header provided",
    "status": 403,
    "type": "Forbidden"
  }
}
```

```shell
403: FORBIDDEN

{
  "error": {
    "message": "No authorization token provided",
    "status": 403,
    "type": "Forbidden"
  }
}
```

```shell
403: FORBIDDEN

{
  "error": {
    "message": "<pyjwt error>",
    "status": 403,
    "type": "Forbidden"
  }
}
```
