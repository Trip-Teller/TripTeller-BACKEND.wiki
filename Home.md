Welcome to the TripTeller-BACKEND wiki!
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
