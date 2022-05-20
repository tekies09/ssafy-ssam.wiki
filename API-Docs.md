<br>

# MyTeamController

| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `DELETE` | /api/myteam| /:teamId | 나만의 팀 삭제 |
| `POST` | /api/myteam/createMyTeam | X | 나만의 팀 생성 |
| `PUT` | /api/myteam/modifyMyTeam | X | 나만의 팀 수정 |
| `GET` | /api/myteam/teamPlayerList| /:myTeamId | 나만의 팀 선수 리스트 |
| `GET` | /api/myteam/userTeamList | /:userId | 유저가 만든 나만의 팀  |

<br>

# PlayerController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /api/player| /:playerId | 선수 기본정보 조회 |
| `GET` | /api/player/daysdetail | ?playerId={playerId}&pOrh={pOrh}&days={days} | 선수 날짜별 스탯 상세조회 |
| `GET` | /api/player/hitterList | ?year={year}&page={page}&limit={limit} | 타자 연도별 기록 + 선수이름 + 팀 |
| `GET` | /api/player/pitcherList | ?year={year}&page={page}&limit={limit} | 투수 연도별 기록 + 선수이름 + 팀 |
| `GET` | /api/player/situation | ?playerId={playerId}&pOrh={pOrh}&years={years} | 선수 상황별 스탯 조회 |
| `GET` | /api/player/yearNameList | ?year={year} | 연도별 선수 이름 조회 |
| `GET` | /api/player/yearsdetail | ?statusId={statusId}&pOrh={pOrh}&years={years} | 선수 연도별 스탯 상세조회 |


<br>

# SchduleController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /api/schedule | X | 전체 경기 일정 및 결과 조회 |
| `GET` | /api/schedule | ?today={today} | 선택한 날 기준 7일 간 경기 일정 조회  |
| `GET` | /api/schedule/today | ?today={today} | 선택한 날 경기 일정 조회 |

<br>

# NoticeController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /api/notice | /:boardId | 공지사항 게시판 특정 글 정보 조회 |
| `GET` | /api/notice/allcount | X | 공지사항 게시판 전체 개수 조회 |
| `GET` | /api/notice/list | ?title={title}&page={page}&limit={limit}&username={username} | 공지사항 게시판 정보를 페이지네이션으로 조회 |
| `DELETE` | /api/notice/delete | /:boardId | 공지사항 게시판 특정 글 삭제 |
| `POST` | /api/notice/post | ?title={title}&content={content}&userId={userId} | 공지사항 게시판 글 작성 |
| `PUT` | /api/notice/update | ?boardId={boardId}&title={title}&content={content} | 공지사항 게시판 글 수정 |

<br>

# BattleCommunityController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /api/battle | /:boardId | 배틀 커뮤니티 게시판 특정 글 정보 조회 |
| `GET` | /api/battle/allcount | X | 배틀 커뮤니티 게시판 전체 개수 조회 |
| `GET` | /api/battle/list | ?title={title}&page={page}&limit={limit}&nickname={nickname} | 배틀 커뮤니티 게시판 정보를 페이지네이션으로 조회 |
| `DELETE` | /api/battle/delete | /:boardId | 배틀 커뮤니티 게시판 특정 글 삭제 |
| `POST` | /api/battle/post | ?bbTitle={bbTitle}&myTeamId={myTeamId}&userId={userId} | 배틀 커뮤니티 게시판 글 작성 |
| `PUT` | /api/battle/update | ?battleBoardId={battleBoardId}&bbTitle={bbTitle}&myTeamId={myTeamId} | 배틀 커뮤니티 게시판 글 수정 |

<br>

# UserContorller
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /api/user/emaildupcheck | /:email | 이메일 중복체크 |
| `GET` | /api/user/nickdupcheck | /:nick | 닉네임 중복체크 |
| `GET` | /api/user/iddupcheck | /:id | 아이디 중복체크 |
| `GET` | /api/user/findid | /:email | 아이디정보를 등록된 이메일로 전송 |
| `GET` | /api/user/findpw | /:email/:username | 비밀번호 정보를 등록된 이메일로 전송 |
| `GET` | /api/user/info | X | jwt토큰을 이용하여 마이페이지조회 |
| `POST` | /api/user/join | X | 계정 정보를 받아 생성 |
| `POST` | /api/user/login| X | 로그인 정보를 받아 jwt 토큰 반환 |
| `POST` | /api/user/logout | X | jwt 토큰을 받아 로그아웃처리 |
| `PUT` | /api/user/modify | X | jwt 토큰을 받아 인증후 받아온 정보로 수정 진행 |
| `DELETE` | /api/user/resign | X | jwt 토큰을 받아 인증후 회원탈퇴 진행 |
<br>

# FreeCommunityController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /api/free | /:boardId | 토론 커뮤니티 게시판 특정 글 정보 조회 |
| `GET` | /api/free/allcount | X | 토론 커뮤니티 게시판 전체 개수 조회 |
| `GET` | /api/free/list | ?title={title}&page={page}&limit={limit}&username={username} | 토론 커뮤니티 게시판 정보를 페이지네이션으로 조회 |
| `DELETE` | /api/free/delete | /:boardId | 토론 커뮤니티 게시판 특정 글 삭제 |
| `POST` | /api/free/post | ?title={title}&content={content}&userId={userId} | 토론 커뮤니티 게시판 글 작성 |
| `PUT` | /api/free/update | ?boardId={boardId}&title={title}&content={content} | 토론 커뮤니티 게시판 글 수정 |

<br>

# FreeBoardReplyController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /api/free | /:freeboardid /comments | 토론 커뮤니티 게시판 특정 글의 댓글 목록 조회 |
| `POST` | /api/free | /:freeboardid /comments | 토론 커뮤니티 게시판 댓글 작성 |
| `PUT` | /api/free | /:freeboardid /comments /:replyid | 토론 커뮤니티 게시판 댓글 수정 |
| `DELETE` | /api/free/delete | /:freeboardid /comments /:replyid | 토론 커뮤니티 게시판 댓글 삭제 |