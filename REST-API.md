# Resources

- [Accounts](#accounts)
- [Articles](#articles)
- [Assets](#assets)
- [Projects](#projects)

# Accounts

| HTTP Method | Description                                                    | Resource                               | Success Code | Failure Code |
|-------------|----------------------------------------------------------------|----------------------------------------|--------------|--------------|
| POST        | [Create account](#post---create-account)                       | /\<version\>/accounts/register         | 201          | 400          |
| POST        | [Login](#post---login)                                         | /\<version\>/accounts/login            | 200          | 400, 401     |
| POST        | [Generate new access token](#post---generate-new-access-token) | /\<version\>/accounts/token            | 200          | 400, 401     |
| POST        | [Logout](#post---logout)                                       | /\<version\>/accounts/logout           | 200          | 403, 409     |
| GET         | [Verify account](#get---verify-account)                        | /\<version\>/accounts/verify/\<token\> | 200          | 400          |

## POST - Create account

<br/>

⚠️ Endpoint for creating account can only be successfully queried if email is included in whitelisted emails.

### Request

```shell
curl -X POST \
https://api.talel.io/v1/accounts/register \
-H "Content-Type: application/json" \
-d '{"email": <str>, "password": <str>, "username": <str>}'
```

### Success Response

```shell
201: CREATED

{
  "id": 1,
  "created_at": "1986-06-05 00:00:00.000000",
  "updated_at": null,
  "verified": false,
  "email": "talel@talel.talel",
  "user": {
    "id": 1,
    "account_id": 1,
    "created_at": "1986-06-05 00:00:00.000000",
    "updated_at": null,
    "username" "taleldayekh",
    "location" "",
    "avatar_url": "default.jpg"
  }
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
400: BAD REQUEST

{
  "error": {
    "message": "Email not whitelisted",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
400: BAD REQUEST

{
  "error": {
    "message": "Account with the email '<email>' already exists",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
400: BAD REQUEST

{
  "error": {
    "message": "Account with the username '<username>' already exists",
    "status": 400,
    "type": "Bad Request"
  }
}
```

## POST - Login

### Request

```shell
curl -X POST \
https://api.talel.io/v1/accounts/login \
-H "Content-Type: application/json" \
-d '{"email": <str>, "password": <str>}'
```

### Success Response

```shell
200: OK

{
  "access_token": "eyJ0eX...eyJ1c2...2U4WpJ",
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
401: UNAUTHORIZED

{
  "error": {
    "message": "Invalid username or password",
    "status": 401,
    "type": "Unauthorized"
  }
}
```

## POST - Generate new access token

### Request

```shell
curl -X POST \
https://api.talel.io/v1/accounts/token \
--cookie "refresh_token=<token>"
```

### Success Response

```shell
200: OK

{
  "access_token": "eyJ0eX...eyJ1c2...K4eKBy"
}
```

### Error Response

```shell
400: BAD REQUEST

{
  "error": {
    "message": "<pyjwt error>",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
401: UNAUTHORIZED

{
  "error": {
    "message": "No stored refresh token for user",
    "status": 401,
    "type": "Unauthorized"
  }
}
```

```shell
401: UNAUTHORIZED

{
  "error": {
    "message": "Provided refresh token not matching stored refresh token",
    "status": 401,
    "type": "Unauthorized"
  }
}
```

## POST - Logout

### Request

```shell
curl -X POST \
https://api.talel.io/v1/accounts/logout \
-H "Authorization: Bearer <access_token>"
```

### Success Response

```shell
200: OK

{
  "message": "Successfully logged out"
}
```

### Error Response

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

```shell
409: CONFLICT

{
  "error": {
    "message": "No token to delete",
    "status": 409,
    "type": "Conflict"
  }
}
```

## GET - Verify account

### Request

```shell
curl -X GET \
https://api.talel.io/v1/accounts/verify/<token>
```

### Success Response

```shell
200: OK

{
  "id": 1,
  "created_at": "1986-06-05 00:00:00.000000",
  "updated_at": "1986-06-05 00:00:00.000000",
  "verified": true,
  "email": "talel@talel.talel",
  "user": {
    "id": 1,
    "account_id": 1,
    "created_at": "1986-06-05 00:00:00.000000",
    "updated_at": null,
    "username": "taleldayekh",
    "location": "",
    "avatar_url": "default.jpg"
  }
}
```

### Error Response

```shell
400: BAD REQUEST

{
  "error": {
    "message": "No registered account with the email '<email>'",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
400: BAD REQUEST

{
  "error": {
    "message": "Account already verified",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
400: BAD REQUEST

{
  "error": {
    "message": "Invalid verification token",
    "status": 400,
    "type": "Bad Request"
  }
}
```

# Articles

| HTTP Method | Description                                                 | Resource                                         | Success Code | Failure Code |
|-------------|-------------------------------------------------------------|--------------------------------------------------|--------------|--------------|
| POST        | [Create an article](#post---create-an-article)              | /\<version\>/articles                            | 201          | 400, 403     |
| GET         | [List articles for a user](#get---list-articles-for-a-user) | /\<version\>/users/\<username\>/articles         | 200          | 400          |
| GET         | [Article for a user](#get---article-for-a-user)             | /\<version\>/users/\<username\>/articles/<slug\> | 200          |              |

## POST - Create an article

### Request

```shell
curl -X POST \
https://api.talel.io/v1/articles \
-H "Authorization: Bearer <access_token>" \
-H "Content-Type: application/json" \
-d '{"title": <str>, "body": <str>}'
```

### Success Response

```shell
201: CREATED

{
  "id": 1,
  "user_id": 1,
  "created_at": "1986-06-05 00:00:00.000000",
  "updated_at": null,
  "title": "Article Title",
  "slug": "article-title",
  "body": "# Hello World",
  "html": "<h1>Hello World</h1>"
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

## GET - List articles for a user

### Request

```shell
curl -X GET \
https://api.talel.io/v1/users/<username>/articles
```

### Success Response

```shell
200: OK
[
  {
    "id": 1,
    "user_id": 1,
    "created_at": "1986-06-05 00:00:00.000000",
    "updated_at" null,
    "title": "Article Title",
    "slug": "article-title",
    "body": "# Hello World",
    "html": "<h1>Hello World</h1>"
  }
]
```

### Error Response

```shell
400: BAD REQUEST

{
  "error": {
    "message": "User '<username>' does not exist",
    "status": 400,
    "type": "Bad Request"
  }
}
```

## GET - Article for a user

### Request

```shell
curl -X GET \
https://api.talel.io/v1/users/<username>/articles/<slug>
```

### Success Response

```shell
200: OK
{
  "id": 1,
  "user_id": 1,
  "created_at": "1986-06-05 00:00:00.000000",
  "updated_at": null,
  "title": "Article Title",
  "slug": "article-title",
  "body": "# Hello World",
  "html": "<h1>Hello World</h1>"
}
```

# Assets

| HTTP Method | Description                          | Resource                   | Success Code | Failure Code |
|-------------|--------------------------------------|----------------------------|--------------|--------------|
| POST        | [Upload image](#post---upload-image) | /\<version\>/assets/images | 200          | 400, 403     |

## POST - Upload image

### Request

```shell
curl -X POST \
https://api.talel.io/v1/assets/images \
-H "Authorization: Bearer <access_token>" \
-H "Content-Type: multipart/form-data" \
-F "<name>=<content>"
```

### Success Response

```shell
200: OK

{
  "image_objects_urls": ["https://s3<-region>.amazonaws.com/<bucket>/<user id>/images/<image file>"]
}
```

### Error Response

```shell
400: BAD REQUEST

{
  "error": {
    "message": "One or more image files are of invalid type",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
400: BAD REQUEST

{
  "error": {
    "message": "One or more image files are too large",
    "status": 400,
    "type": "Bad Request"
  }
}
```

```shell
400: BAD REQUEST

{
  "error": {
    "message": "<aws error>",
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

# Projects

| HTTP Method | Description                                                 | Resource                                 | Success Code | Failure Code |
|-------------|-------------------------------------------------------------|------------------------------------------|--------------|--------------|
| POST        | [Create a project](#post---create-a-project)                | /\<version\>/projects                    | 201          | 400, 403     |
| GET         | [List projects for a user](#get---list-projects-for-a-user) | /\<version\>/users/\<username\>/projects | 200          | 400          |

## POST - Create a project

### Request

```shell
curl -X POST \
https://api.talel.io/v1/projects \
-H "Authorization: Bearer <access_token>" \
-H "Content-Type: application/json" \
-d '{"title": <str>, "body": <str>}'
```

### Success Response

```shell
201: CREATED

{
  "id": 1,
  "user_id": 1,
  "created_at": "1986-06-05 00:00:00.000000",
  "updated_at": null,
  "title": "Project Name",
  "body": "# Hello World",
  "html": "<h1>Hello World</h1>"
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

## GET - List projects for a user

### Request

```shell
curl -X GET \
https://api.talel.io/v1/users/<username>/projects
```

### Success Response

```shell
200: OK

[
  {
    "id": 1,
    "user_id": 1,
    "created_at": "1986-06-05 00:00:00.000000",
    "updated_at": null,
    "title": "Project Name",
    "body": "# Hello World",
    "html": "<h1>Hello World</h1>
  }
]
```

### Error Response

```shell
400: BAD REQUEST

{
  "error": {
    "message": "User '<username>' does not exist",
    "status": 400,
    "type": "Bad Request"
  }
}
```
