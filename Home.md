Welcome to the TripTeller-BACKEND wiki!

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
- `사용자 프로필 이미지 URL`: `https://storage.googleapis.com/usercontents//profile/${profileImageId}` \
- `컨설턴트 배경사진 이미지 URL`: `https://storage.googleapis.com/usercontents//background/${backgroundImageId}`

### PRODCUTION
