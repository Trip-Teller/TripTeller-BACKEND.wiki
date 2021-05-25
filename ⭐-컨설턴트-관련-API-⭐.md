# 목차
-------
- [컨설턴트 등록 API `createConsultant`](#컨설턴트-등록-api)
- [컨설턴트 목록 API `listConsultants`](#컨설턴트-목록-api)
- [컨설턴트 정보 API `getConsultant`](#컨설턴트-정보-api)
- [컨설턴트 삭제 API `deleteConsultant`](#컨설턴트-삭제-api)
# 컨설턴트 등록 API
---
## Description
----
회원가입한 유저가 컨설턴트로 등록합니다.
응답으로는 등록한 컨설턴트 정보, 등록한 취향 필터의 리스트, 해당 필터의 개수를 응답받습니다.
## Request
---
### EndPoint
`POST` `/consultant/v0`
### Header
`multipart/form-data`
### Body Parameter
|Parameter|Type|Description|
|---|----|---|
|`region`|string(`enum`)|컨설팅할 지역입니다. `강원도`, `경기도`, `전라도`, `경상도`, `충청도`, `제주도`, `서울`,`부산`|
|`filter`|stringArray(배열)|취향 필터입니다. 리스트로 응답받으며 최소 3개 최대 6개를 갖습니다.|
|`title`|text|컨설턴트 등록 제목|
|`introduce`|text|컨설턴트 소개|
|`cafe`|text|카페 추천|
|`restaurant`|text|맛집 추천|
|`place`|text|명소 추천|
|`backgroudImage`|file|배경 사진|
## Response
---
```json
{
  "constultant": {
    "id": {integer},
    "region": {string},
    "background": {string(uuid)},
    "title": {text},
    "introduce": {text},
    "cafe": {text},
    "restaurant": {text},
    "place": {text},
    "updatedAt": {string},
    "createdAt": {string}
  },
  "filterList": [
    {
      "consultantId": {integer},
      "tag": {string},
    },
   ...
  ],
  filterLength: {integer}
}
```


# 컨설턴트 목록 API
-----
## Description
---
컨설턴트 목록 및 해당 글의 태그와 태그의 개수를 반환합니다. 
- 지역 별로 필터링 할 수 있습니다.(지역별로 검색가능)
## Request
------
### EndPoint
`GET` `/consultant/v0`
### Query Parameter
|Parameter|Require|Description|
|---|---|---|
|`region`|선택사항|지역을 필터링합니다.|
## Response
--------
```json
[
  {
    "id": {integer},
    "backgroundImage": {string},
    "title": {text},
    "region": {string(enum)},
    "introduce": {text},
    "cafe": {text},
    "restaurant": {text},
    "place": {text}',
    "createdAt": {string},
    "updatedAt": {string},
    "filterTags": [ 
     {
       "consultantId": {integer},
       "tag": {string(enum)}
     },
      ...
    ],
    "filterCount": {integer}
  },
  {
    "id": {integer},
    "backgroundImage": {string},
    "title": {text},
    "region": {string(enum)},
    "introduce": {text},
    "cafe": {text},
    "restaurant": {text},
    "place": {text}',
    "createdAt": {string},
    "updatedAt": {string},
    "filterTags": [ 
     {
       "consultantId": {integer},
       "tag": {string(enum)}
     },
      ...
    ],
    "filterCount": {integer}
  },
   ...
]
```


# 컨설턴트 정보 API
---------
## Description
---
컨설턴트 목록 및 해당 글의 태그와 태그의 개수를 반환합니다. 
- 지역 별로 필터링 할 수 있습니다.(지역별로 검색가능)
## Request
------
### EndPoint
`GET` `/consultant/v0/:consultantId`
## Response
--------
```json
  {
    "id": {integer},
    "backgroundImage": {string},
    "title": {text},
    "region": {string(enum)},
    "introduce": {text},
    "cafe": {text},
    "restaurant": {text},
    "place": {text}',
    "createdAt": {string},
    "updatedAt": {string},
    "filterTags": [ 
     {
       "consultantId": {integer},
       "tag": {string(enum)}
     },
      ...
    ],
    "filterCount": {integer}
  }
```
