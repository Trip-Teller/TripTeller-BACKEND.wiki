# 목차
---
- [회원가입 API `createUser`](#-----api--createuser-)
  * [Decription](#decription)
  * [Request](#request)
    + [EndPoint](#endpoint)
    + [Header](#header)
    + [Body Parameter](#body-parameter)
  * [Response](#response)
- [로그인 API `emailLogin`](#----api--emaillogin-)
  * [Decription](#decription-1)
  * [Request](#request-1)
    + [EndPoint](#endpoint-1)
    + [Header](#header-1)
    + [Body Parameter](#body-parameter-1)
  * [Response](#response-1)
- [로그아웃 API `logout`](#-----api--logout-)
  * [Decription](#decription-2)
  * [Request](#request-2)
    + [EndPoint](#endpoint-2)
    + [Header](#header-2)
    + [Body Parameter](#body-parameter-2)
  * [Response](#response-2)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# 회원가입 API `createUser`
------
## Decription
---
유저의 회원가입 API 입니다. `gender`의 경우 `enum`값으로 `m`, `f`, `o` 의 값을 갖을 수 있습니다. 해당 형식이 아닐 경우 에러가 발생합니다. `profileImage`의 경우 필수가 아닌 선택사항 입니다. 
## Request
----
### EndPoint
`POST` `/user/v0`
### Header
`multipart/form-data`
### Body Parameter
|parameter|Type|Description|
|---|---|---|
|`age`|integer|나이|
|`birthDate`|string|생년월일|
|`password`|string|비밀번호|
|`gender`|enum(string)|성별|
|`email`|string|이메일|
|`nickname`|string|닉네임|
|`profileImage`|file(optional)|프로필 이미지|
## Response
----------
```json
{
  "id": {integer},
  "age": {integer},
  "birthDate": {string},
  "password": {string},
  "gender": {string},
  "email": {string},
  "nickname": {string},
  "createdAt": {string},
  "updatedAt": {string},
}
```



# 로그인 API `emailLogin`
-----
## Decription
---
이메일과 비밀번호를 이용해 로그인합니다.
## Request
----
### EndPoint
`POST` `/auth/v0`
### Header

### Body Parameter
|parameter|Type|Description|
|---|---|---|
|`email`|string(email)'|이메일|
|`password`|string|비밀번호|

## Response
----------
```json
{
  "accessToken": {string(jwt)},
  "refreshToken": {string},
}
```


# 로그아웃 API `logout`
-----
## Decription
---
재발급 토큰을 무효화하고 로그아웃합니다. 이미 발급된 엑세스 토큰은 유효기간이 만료되기 전까지 계속 사용할 수 있습니다.
## Request
----
### EndPoint
`DELTE` `/auth/v0`
### Header

### Body Parameter

## Response
