# 목차
-------
- [컨설팅 데이터 등록 API `createConsultant`](#컨설팅-데이터-등록-api)
- [컨설팅 데이터 목록 API `listConsultants`](#컨설팅-데이터-목록-api)
- [컨설팅 데이터 정보 API `getConsultant`](#컨설팅-데이터-정보-api)
- [컨설팅 데이터 삭제 API `deleteConsultant`](#컨설팅-데이터-삭제-api)
# 컨설팅 데이터 등록 API
---
## Description
----
회원가입한 유저가 컨설턴트에게 컨설팅 요청을 등록한다.
응답으로는 유저가 컨설턴트에게 보낸 컨설팅 데이터, 보낸 유저, 받은 컨설턴트의 id를 응답받습니다.
## Request
---
### EndPoint
`POST` `/consultingData/v0`
### Header
### 권한
`user` : 유저만이 가능합니다.
/* 자신에게는 컨설팅 데이터 신청 불가하도록 개발 추가 예정 */
### Body Parameter
|Parameter|Type|Description|
|---|----|---|
|`consultantId`|number|컨설팅 데이터를 받을 컨설턴트의 id 입니다.응답받을시 `receiver`로 응답받습니다.|
|`preference`|string|취향 키워드|
|`startDate`|string(Date)|여행 시작 날짜|
|`endDate`|string(Date)|여행 끝 날짜|
|`price`|string|평균 비용|
|`purpose`|text|여행 목적|
|`want`|text|원하는 여행|
## Response
---
```json
{
  "id": {integer},
  "receiver": {integer},
  "preference": {string},
  "startDate": {string},
  "endDate": {string},
  "price": {string},
  "purpose": {text},
  "want": {text},
  "sender": {integer},
  "updatedAt": {string},
  "createdAt": {string}
}
```
# 컨설팅 데이터 정보 API
---
## Description
----
유저이자 컨설턴트인 사용자는 사용자 본인이 요청한 컨설팅 데이터 정보, 요청받은 컨설팅 정보를 확인 할 수 있습니다.
유저이자 컨설턴트가 아닌 사용자는 본인이 요청한 데이터 정보만을 확인할 수 있습니다. 그 외는 모두 권한 403 에러가 발생합니다.
## Request
---
### EndPoint
`GET` `/consultingData/v0/:consultingDataId`
### Header
### 권한
`user` : 유저만이 가능합니다.
/* 자신에게는 컨설팅 데이터 신청 불가하도록 개발 추가 예정 */
## Response
---
```json
{
  "id": {integer},
  "receiver": {integer},
  "preference": {string},
  "startDate": {string},
  "endDate": {string},
  "price": {string},
  "purpose": {text},
  "want": {text},
  "sender": {integer},
  "updatedAt": {string},
  "createdAt": {string}
}
```



