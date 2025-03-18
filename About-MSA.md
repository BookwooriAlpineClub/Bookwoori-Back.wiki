# 시스템 아키텍처
![image](https://github.com/user-attachments/assets/19d40702-52d4-456d-83fe-7eebfc111848)
  
# 서버 소개
## API 게이트웨이
|이미지|설명|
| :---: | :---|
|<img src="https://github.com/user-attachments/assets/8316f996-16ba-4ef9-bfdd-3fe666f53916" width="400">|<h4>◾️ 서버 역할</h4> JWT 인증 및 권한 부여, API 라우팅<br>Spring Boot, Spring Security, OAuth2 등 다양한 컴포넌트와 조합 가능 <h4>◾️ 주요 기능</h4>1. API 라우팅<br> <blockquote>`Predicate` 기준에 따라 API를 라우팅</blockquote>2. JWT 인증 및 권한 부여<blockquote>`AuthorizationHeaderFilter`를 통해 인증된 사용자인지 검증한 이후 라우팅된 서비스로 사용자 정보 전달</blockquote>3. 중앙집중형 보안<blockquote>`Spring Cloud Gateway`에서 전역 CORS 정책과 `Spring Security` 활용</blockquote><h4>◾️ 사용 기술</h4>Spring Cloud Gateway<br>Spring Security|

## Core 서버
|이미지|설명|
| :---: | :---|
|<img src="https://github.com/user-attachments/assets/de39ad13-b491-4eb0-ba00-d2f4c3372d49" width="350">|<h4>◾️ 서버 역할</h4>전반적인 비즈니스 로직을 담당<h4>◾️ 주요 기능</h4>1. 회원 정보 관리<blockquote>회원 프로필 / 경험치 / 메시지룸 CRUD</blockquote>2. 독서 모임 서버 관리<blockquote>서버 / 카테고리 / 채널 CRUD 및 위치 변경<br>스프링 스케줄러를 활용한 클라이밍 채널 상태 관리</blockquote>3. 개인 책 기록 관리<blockquote>알라딘 API를 활용한 도서 검색<br>개인 책 기록 / 리뷰 CRUD</blockquote><h4>◾️ 사용 기술</h4>MySQL<br>Redis<br>OpenFeign|

## Auth 서버
|이미지|설명|
| :---: | :---|
|<img src="https://github.com/user-attachments/assets/45829668-ebe0-4c89-8c34-f2c9f79fe197" width="350">|<h4>◾️ 서버 역할</h4>회원가입 / 로그인 / 토큰 발급 등<br>전반적인 인증 로직을 담당<h4>◾️ 주요 기능</h4>1. 회원가입 및 로그인<blockquote>카카오 로그인 몌API를 이용한 회원가입 및 로그인 기능 제공</blockquote>2. 토큰 재발급<blockquote>Redis를 이용한 리프레시 토큰 관리<br>토큰 재발급 API 구현</blockquote><h4>◾️ 사용 기술</h4>JWT<br>OAuth2<br>Redis<br>OpenFeign|

## Chat 서버
|이미지|설명|
| :---: | :---|
|<img src="https://github.com/user-attachments/assets/9c007c8f-2cdb-4690-88ad-2efd243c4599" width="350">|<h4>◾️ 서버 역할</h4>WebSocket & STOMP 를 사용한 실시간 채팅 서비스 제공<h4>◾️ 주요 기능</h4>1. 웹소켓 연결<blockquote>웹소켓 연결 시 JWT 토큰을 통해 사용자 검증, 웹소켓 세션에 사용자 고유 ID 저장</blockquote>2. 다이렉트 채팅<blockquote>일대일 채팅 메시지 전송 / 답장 / 반응 기능 제공</blockquote>3. 채널 채팅<blockquote>그룹 채팅 메시지 전송 / 답장 / 반응 기능 제공</blockquote><h4>◾️ 사용 기술</h4>WebSocket<br>STOMP<br>Zookeeper<br>Kafka<br>JWT<br>MongoDB<br>OpenFeign|

## Notification 서버
|이미지|설명|
| :---: | :---|
|<img src="https://github.com/user-attachments/assets/59014c67-e804-4d57-9111-e3598b52774a" width="500">|<h4>◾️ 서버 역할</h4>알림이 필요한 기능에 대해 클라이언트에게 푸시 알림 전송<h4>◾️ 주요 기능</h4>1. 알림 구독<blockquote>디바이스가 실시간 알림을 받을 수 있도록 (해당 디바이스의 FCM 토큰이 포함된) 알림 구독 요청을 받으면, 해당 디바이스가 SSE 방식으로 실시간 알림을 받을 수 있도록 함</blockquote>2. 알림 전송<blockquote>다이렉트 메시지 수신 / 그룹 채팅 메시지 수신 / 클라이밍 채널 생성 등의 경우에 유저에게 푸시 알림 전송</blockquote><h4>◾️ 사용 기술</h4>FCM<br>SSE<br>MySQL<br>Redis<br>MongoDB|
