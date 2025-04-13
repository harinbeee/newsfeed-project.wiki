![5it](https://github.com/user-attachments/assets/9e22969e-b91c-423d-aa67-b8ee9240efb2)

# 테이블 구조
## `Users` 테이블

|컬럼명|타입|제약조건|설명
|-|-|-|-
|user_id|BIGINT|PK, AUTO_INCREMENT|사용자 고유 ID
|email|VARCHAR(255)|NOT NULL, UNIQUE|사용자 이메일
|password|VARCHAR(255)|NOT NULL|비밀번호
|username|VARCHAR(255)|NOT NULL|사용자 이름
|nickname|VARCHAR(255)|NOT NULL|닉네임
|created_at|TIMESTAMP|DEFAULT CURRENT_TIMESTAMP|생성일시
|updated_at|TIMESTAMP|DEFAULT CURRENT_TIMESTAMP<br/>ON UPDATE CURRENT_TIMESTAMP|수정일시
|phone|VARCHAR(255)|NULLABLE|전화번호
|profile_picture|VARCHAR(255)|NULLABLE|프로필 사진 경로
|description|VARCHAR(255)|NULLABLE|자기소개
|is_deleted|BOOL|NULLABLE|탈퇴 여부

## `Boards` 테이블
|컬럼명|타입|제약조건|설명
|-|-|-|-
|board_id|BIGINT|PK, AUTO_INCREMENT|게시글 고유 ID
|user_id|BIGINT|FK → users(user_id)|작성자 ID
|title|VARCHAR(255)|NOT NULL|게시글 제목
|content|TEXT|NOT NULL|게시글 내용
|board_image|VARCHAR(512)|NULLABLE|게시글 이미지
|created_at|TIMESTAMP|DEFAULT CURRENT_TIMESTAMP|생성일시
|updated_at|TIMESTAMP|DEFAULT CURRENT_TIMESTAMP<br/> ON UPDATE CURRENT_TIMESTAMP|수정일시


## `Comments` 테이블
|컬럼명|타입|제약조건|설명
|-|-|-|-
|comment_id|BIGINT|PK, AUTO_INCREMENT|댓글 고유 ID
|user_id|BIGINT|FK → users(user_id)|댓글 작성자
|board_id|BIGINT|FK → boards(board_id)|대상 게시글 ID
|content|TEXT|NOT NULL|댓글 내용
|created_at|TIMESTAMP|DEFAULT CURRENT_TIMESTAMP|생성일시
|updated_at|TIMESTAMP|DEFAULT CURRENT_TIMESTAMP<br/> ON UPDATE CURRENT_TIMESTAMP|수정일시

## `Likes` 테이블
|컬럼명|타입|제약조건|설명
|-|-|-|-
|id|BIGINT|PK, AUTO_INCREMENT|좋아요 고유 ID
|user_id|BIGINT|FK → users(user_id)|좋아요 누른 사용자
|board_id|BIGINT|FK → boards(board_id)|게시글 ID (nullable 아님)
|comment_id|BIGINT|FK → comments(comment_id)|댓글 ID (nullable, 게시글 or 댓글에만 적용)
>`comment_id` 는 NULL이 될 수 있습니다.
>
> 게시글 또는 댓글 중 하나만 좋아요가 적용됩니다.

## `Likes` 테이블
|컬럼명|타입|제약조건|설명
|-|-|-|-
|friends_id|BIGINT|PK, AUTO_INCREMENT|친구 관계 고유 ID
|to_user_id|BIGINT	FK → users(user_id)|친구 요청 받은 사용자
|from_user_id|BIGINT|FK → users(user_id)|친구 요청 보낸 사용자

## `Likes` 테이블
|컬럼명|타입|제약조건|설명
|-|-|-|-
|id|BIGINT|PK, AUTO_INCREMENT|요청 고유 ID
|to_user_id|BIGINT|FK → users(user_id)|요청 받은 사용자
|from_user_id|BIGINT|FK → users(user_id)|요청 보낸 사용자

<br/>

# 테이블 간 관계

## 1. User 중심 관계
  - `users` 테이블은 모든 엔티티의 중심으로 작용하며, 대부분의 외래키가 `user_id` 를 참조합니다.

## 2. 게시글 (boards) 관계
- 하나의 유저는 여러 개의 게시글을 작성할 수 있습니다. (`1:N`)
- 게시글 하나에 여러 개의 댓글이 달릴 수 있습니다. (`1:N`)
- 게시글에 좋아요가 달릴 수 있습니다. (`1:N`, `likes.board_id`)

## 3. 댓글 (comments) 관계
- 하나의 유저는 여러 댓글을 작성할 수 있습니다. (`1:N`)
- 하나의 게시글에는 여러 댓글이 달립니다. (`1:N`)
- 댓글도 좋아요의 대상이 됩니다. (`likes.comment_id`)

## 4. 좋아요 (likes) 관계
- 사용자는 게시글 혹은 댓글에 좋아요를 누를 수 있습니다.
- `likes` 테이블은 게시글 ID 또는 댓글 ID를 참조하여 각각 좋아요를 구분합니다.
- 게시글 좋아요: `comment_id = NULL`
- 댓글 좋아요: `board_id` 는 게시글 대상, `comment_id` 는 댓글 대상

## 5. 친구 (friends) 관계
- 친구는 `from_user_id` , `to_user_id` 간의 양방향 관계입니다.
- 실제 친구 상태가 된 이후에 저장됩니다.

## 6. 친구 요청 (friend_requests) 관계
- 친구 요청이 발생할 때 `friend_requests` 에 기록됩니다.
- 친구 수락 후 `friends` 테이블로 옮겨가는 구조로 사용 가능합니다.

