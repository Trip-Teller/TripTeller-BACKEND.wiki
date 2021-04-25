
#### `공지`
- 현재 production으로의 배포는 이루어지지 않았습니다. 테스트는 dev에서 해주세요.
- api에 어떠한 경우 어떤 에러가 발생하는지 작성되어있지 않습니다. 전체 api 작성 후 천천히 추가할 예정입니다.
- 구현된 API는 `REST-API` 형태입니다. 트립텔러의 메인 페이지의 경우 `컨설턴트 목록 API`를 사용하시고 지역별 페이지의 경우 `컨설턴트 목록 API`의 필터링 기능을 이용하여 구현하시면 됩니다.
- 에러 발생시 및 api 서버 에러 발생시 바로 문의 해주세요!

- 4/26 - 5/2 -> 로그아웃, 컨설팅 데이터 목록 API 구현 예정
#### 개발 완료 확인
- [x] 회원가입 API
- [x] 로그인 API 
- [ ] 로그아웃 API
- [ ] 회원 삭제 API
- [x] 컨설턴트 등록 API
- [x] 컨설턴트 정보 API
- [x] 컨설턴트 목록 API - 아직 취향 필터링 쿼리문 개발 안됨
- [ ] 컨설턴트 삭제 API
- [x] 컨설팅 데이터 등록 API
- [x] 컨설팅 데이터 정보 API
- [ ] 컨설팅 데이터 목록 API
- [ ] 컨설팅 취소 API

# 링크
------
- [사용자 관련 API](https://github.com/Trip-Teller/TripTeller-BACKEND/wiki/%EC%9C%A0%EC%A0%80-%EA%B4%80%EB%A0%A8-API)
- [컨설턴트 관련 API](https://github.com/Trip-Teller/TripTeller-BACKEND/wiki/%EC%BB%A8%EC%84%A4%ED%84%B4%ED%8A%B8-%EA%B4%80%EB%A0%A8-API)

# Base URL
---
## DEV
`https://trip-teller-dev-tnb2rokc2q-du.a.run.app`

## PRODUCTION
`https://trip-teller-main-tnb2rokc2q-du.a.run.app`

# 이미지 업로드 버킷
---------
## 개요
모든 이미지 파일은 확장자 없이 gcp storage에 버킷에 업로드 되며 파일명은 uuid 형식으로 설정됩니다.

## 환경별 파일 세부 경로
### DEV
- `사용자 프로필 이미지 URL`: `https://storage.googleapis.com/usercontents//profile/${profileImageId}` 
- `컨설턴트 배경사진 이미지 URL`: `https://storage.googleapis.com/usercontents//background/${backgroundImageId}`

### PRODCUTION
