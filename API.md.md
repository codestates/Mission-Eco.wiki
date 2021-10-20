# API Document
[Memory.log API Documents](https://app.gitbook.com/@spaces-1/s/memorylo/)
참고 이미지 👇🏻
<img src=https://user-images.githubusercontent.com/48914716/87520278-b4a43380-c6bd-11ea-81bf-cc699d302622.jpeg width=260 height=564/>
___
## 요청이 필요한 부분 체크

### 렌딩 페이지

### 로그인

- [ ] 로그인 요청/post

- [ ] auth 요청(유저정보 받아오는 요청)/get ⇒ 유저정보 state 저장

### 회원가입

- [ ] 이메일 유효성 검사(DB에 일치하는 이메일 있는지 여부)/post

- [ ] 닉네임 유효성 검사(DB에 일치하는 이메일 있는지 여부)/post

- [ ] 회원가입 요청/post

### 마이페이지(기본)

- [ ] 챌린지 좋아요 리스트/미디어 좋아요 리스트/샵 좋아요 리스트/ 내 게시글 리스트 요청/get(응답에 다 넣어서 보내주기)

- [ ] 내 게시글 삭제 요청/delete ⇒ advanced

### 마이페이지 - 회원정보 수정

- [ ] 기존 비밀번호 확인/post

- [ ] 닉네임 유효성 검사 요청(db 중복 여부)/post

- [ ] 닉네임 변경/비밀번호 변경 요청/patch

- [ ] 회원 탈퇴 요청/delete

### 챌린지 페이지

- [ ] 챌린지 리스트 요청/get(레벨 별 필러링해서 응답)

- [ ] 챌린지 좋아요 요청/post

- [ ] 챌린지 좋아요 취소 요청(ex) post article/13/unlike)

### 챌린지별 상세  페이지

- [ ] 해당 챌린지의 포스팅 리스트 요청/get

### 챌린지별 포스팅 생성 모달 or 페이지

- [ ] 챌린지 포스팅 생성 요청/post

### 추천 미디어 페이지

- [ ] 미디어 리스트 요청/get

- [ ] 미디어 좋아요 추가 요청/post

- [ ] 미디어 좋아요 삭제 요청/post

### 제로웨이스트 샵 페이지

- [ ] 온라인 샵 부분 리스트 요청/get

- [ ] 샵 좋아요 추가 요청/post

- [ ] 샵 좋아요 삭제 요청/post