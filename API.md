
# 💻 HTTP API 문서

### v1.0.0
swagger로 API를 이전했습니다.
![swagger 문서 캡처](https://user-images.githubusercontent.com/54929514/144734866-2ad7f206-46aa-4db4-a004-a6d092806fb3.png)

--- 

### v0.0.1

## 그룹 목록 API
- GET 그룹 전체 목록 가져오기
- POST 그룹 생성 하는 API
- GET 참여 그룹 목록 가져오기 

## 유저 API
- GET 로그인 API
    -> 멘토 값을 찾아서 있으면 세션에 isMentored 넣어서 브라우저에 보내줌
    -> 브라우저에서는 isMentored 없으면 알람띄워서 -> 프로필에서 설정하세요! alert
- POST 로그아웃 API
- POST 멘토 신청 API (프로필 페이지에서 함)
- PATCH 프로필 정보 수정 API
- GET 프로필 정보 가져오기 API /:id

### 멘토 API
- GET 멘토 전체 목록 가져오기

## 기술 스택 API
~~- GET 기술 스택 모든 목록 가져오기~~

## 카테고리 API
~~- GET 카테고리 모든 목록 가져오기~~

