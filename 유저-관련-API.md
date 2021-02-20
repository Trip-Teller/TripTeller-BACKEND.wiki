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



# 로그인 API `userLogin`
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