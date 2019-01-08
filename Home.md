
## BASE URL 
#### 👉 52.79.173.137:8080 👈

<br>

## 기능
> update date : 2018-01-09 00:00

- 유저 관련
  - [로그인](로그인)
  - [회원 가입](회원가입)
  - [회원 탈퇴](회원탈퇴)
  - [회원정보 조회](회원정보조회)
  - [마이페이지 조회](마이페이지조회)
  - [마이페이지 수정](마이페이지수정)
  - [인기 유저 조회 (팔로워 많은 순)](인기유저조회)
- 팔로우 및 쪽지 관련
  - [팔로우 / 언팔로우하기](팔로우하기)
  - [팔로워 리스트 조회](팔로워조회)
  - [팔로잉 리스트 조회](팔로잉조회)
  - [쪽지 보내기](쪽지보내기)
  - [내 쪽지함 조회](내쪽지함조회)
  - [상대방과 주고 받은 쪽지 조회](상대방과주고받은쪽지조회)
- 멤버십 및 쿠폰 관련
  - [멤버십 리스트 조회](멤버십리스트조회)
  - [멤버십 적립](멤버십적립)
  - [멤버십 히스토리 조회](멤버십히스토리조회)
  - [쿠폰 리스트 조회](쿠폰리스트조회)
  - [쿠폰 사용](쿠폰사용)
  - [쿠폰 인증 등록](쿠폰인증등록)
  - [쿠폰 인증 삭제](쿠폰인증삭제)
- 핫플레이스 관련
  - [핫플레이스 리스트 조회](핫플레이스조회)
  - [핫플레이스 카페 리스트 조회](핫플레이스카페조회)
  - [추천 핫플레이스 리스트 조회](추천핫플레이스조회)
- 카테고리 관련
  - [컨셉 리스트 조회](컨셉조회)
  - [지역구 리스트 조회](지역구조회)
  - [주메뉴 리스트 조회](주메뉴조회)
  - [카테고리화 카페 조회](카테고리화카페조회)
- 카페 관련
  - [카페 상세 조회](카페상세조회)
  - [카페 이미지 리스트 조회](카페이미지조회)
  - [카페 시그니처 메뉴 조회](카페시그니처메뉴조회)
  - [근처카페 조회](근처카페조회)
  - [찜한 카페 조회](스크랩조회)
  - [카페 찜하기](스크랩하기)
  - [카페 찜하기 취소](스크랩취소)
  - [인기 카페 조회 (찜 개수 순 / 리뷰 개수 순)](인기카페조회)
  - [카페 랭킹 리스트 조회](카페랭킹리스트조회)
- 검증카페 관련 (Pick)
  - [검증카페 베스트 조회](검증카페베스트조회)
  - [검증카페 상세 조회](검증카페상세조회)
  - [검증카페 이미지 조회](검증카페이미지조회)
  - [검증카페 인증 평가 리스트 조회](검증카페인증평가리스트조회)
  - [검증카페 인증 평가 상세 조회](검증카페인증평가상세조회)
- 모카플러스 관련
  - [플러스 주제 리스트 조회](플러스주제리스트조회)
  - [플러스 주제 상세 조회](플러스주제상세조회)
  - [플러스 컨텐츠 리스트 조회](플러스컨텐츠리스트조회)
- 카페에 대한 리뷰 관련
  - [리뷰 상세 조회](리뷰상세조회)
  - [리뷰 작성](리뷰작성)
  - [리뷰 수정](리뷰수정)
  - [리뷰 삭제](리뷰삭제)
  - [리뷰 최신순 조회](리뷰최신순조회)
  - [리뷰 인기순 조회](리뷰인기순조회)
  - [리뷰 좋아요/취소](리뷰좋아요)
- 리뷰에 대한 댓글 관련
  - [댓글 조회](댓글조회)
  - [댓글 작성](댓글작성) 
  - [댓글 수정](댓글수정)
  - [댓글 삭제](댓글삭제)
- 커뮤니티 관련
  - 리뷰/댓글 신고기능
  - [유저 피드 조회](유저피드조회)
  - [소셜 피드 조회](소셜피드조회)
- 검색 관련
  - [홈에서 카페 검색](홈검색)
  - [커뮤니티에서 리뷰 및 유저 검색](커뮤니티검색)

<br>

## path 요약
> update date : 2018-01-09 00:00

| 메소드 | 경로                                                         | 설명                                           | 완료 |
| ------ | --------------------------------------------------------- | ------------------------------------------ | --- |
| POST   | /login                                                    | 로그인                                         | 소연 |
| POST   | /user                                                     | 회원 가입                                     | 소연 |
| GET    | /user/{user_id}                                           | 회원 정보 조회                                 | 지연 |
| DELETE | /user/{user_id}                                           | 회원 정보 삭제                                 | 소연 |
| GET    | /user/{user_id}/mypage                                    | 마이페이지 조회                                | 소연 |
| PUT    | /user/{user_id}/mypage                                    | 마이페이지 수정                                | 소연 |
| GET    | /membership                                               | 맴버십 조회                                    | 선필 |
| POST   | /membership                                               | 멤버십 적립                                    | 선필 |
| GET    | /user/scrap                                               | 스크랩(찜)한 카페 조회                          | 소연    |
| POST   | /user/{cafe_id}/scrap                                     | 스크랩(찜)한 카페 생성                          | 소연    | 
| DELETE | /user/{cafe_id}/scrap                                     | 스크랩(찜)한 카페 삭제                          | 소연    |
| GET    | /coupon                                                   | 쿠폰 조회                                      | 선필 |
| DELETE | /coupon                                                   | 쿠폰 사용해서 삭제                             | 선필 |
| POST   | /coupon/auth                                              | 쿠폰 인증 테이블에 등록                         | 선필 |
| DELETE | /coupon/auth                                              | 쿠폰 인증 테이블에서 삭제                        | 선필 |
| GET    | /user/best                                                | 인기 유저 조회 (팔로워 많은 순)                                    | 지연 |
| POST   | /user/{user_id}/follow                                    | 팔로우/언팔로우하기                                    | 지연 |  
| GET    | /user/{user_id}/following                                 | 팔로잉 리스트 조회                                    | 지연 |
| GET    | /user/{user_id}/follower                                  | 팔로워 리스트 조회                                    | 지연 |
| POST   | /message                                                  | 쪽지 보내기                                    | 소연 |
| GET    | /message                                                  | 쪽지 리스트 조회                                      | 소연 |
| GET    | /message/{user_id}                                        | 상대방과 주고 받은 메세지 조회                    | 소연 | 
| GET    | /push                                                     | 푸시 알림                                      |      |
| GET    | /report                                                   | 리뷰 및 댓글 신고기능                                      |      |
| GET    | /hot_place                                                | 모든 핫플레이스 리스트 조회                                | 선필 |
| GET    | /hot_place/best                                           | 추천 핫플레이스 리스트 조회                               | 지연 |
| GET    | /cafe/hot_place/{hot_place_id}                            | 해당 핫플레이스 카페 리스트 조회                   | 선필 |
| GET    | /cafe/pick/{length}                                       | 검증 카페 리스트  조회 (인기순)                  | 선필 |
| GET    | /cafe/pick/{cafe_id}/detail                               | 검증카페 상세 정보 조회                         | 선필 |
| GET    | /cafe/pick/{cafe_id}/image                                | 검증카페 이미지 조회                            | 선필 |
| GET    | /cafe/pick/{cafe_id}/evaluate/                            | 검증카페 인증위원 평가 리스트                     | 선필 |
| GET    | /cafe/pick/{cafe_id}/<br>evaluate/barista/{barista_id}    | 검증카페 인증위원 평가 상세 조회                      | 선필 |
| GET    | /cafe/{cafe_id}/image                                     | 해당 카페 이미지 리스트 조회                     | 선필 | 
| GET    | /cafe/{cafe_id}/detail                                    | 해당 카페 정보 조회                            | 선필 |
| GET    | /cafe/{cafe_id}/signiture                                 | 해당 카페 시그니처 메뉴 리스트                    | 선필 |
| GET    | /cafe/best/{flag}                                         | 인기 카페 조회 (찜 순 / 리뷰개수 순)                            | 지연 |
| GET    | /cafe/ranking/{length}                                    | 평점 높은순. 카페 리스트 3개 조회                 | 선필 |
| POST   | /cafe/nearbycafe                                          | 지도에서 1KM 이내 반경 조회                     | 소연 |
| GET    | /plus/{length}                                            | 플러스 주제 리스트 조회 (최신순)                  | 소연 |
| GET    | /plus/{plus_subject_id}/detail                            | 플러스 해당 주제 게시글 상세 조회                  | 소연 |
| GET    | /plus/{plus_subject_id}/contents                          | 플러스 해당 주제 컨텐츠 리스트 조회                   | 소연 |
| GET    | /search/cafe/{keyword}                                    | 홈에서 카페 검색                                    | 선필 |
| GET    | /search/community/{keyword}                               | 커뮤니티에서 리뷰 및 회원 검색                              | 선필 |
| GET    | /category/location/{district_id}? <br>concept={concept_id}&menu={menu_id} | 카테고리화 카페 리스트 조회                      | 선필 |
| GET    | /category/district                                        | 지역구 리스트 조회                                 | 선필 |
| GET    | /category/concept                                         | 컨셉 리스트 조회                               | 선필 |
| GET    | /category/menu                                            | 주 메뉴 리스트 조회                               | 선필 |
| POST   | /review                                                   | 리뷰 글 작성                                   | 지연 |
| PUT    | /review/{review_id}                                       | 리뷰 글 수정                                   | 지연 |
| DELETE | /review/{review_id}                                       | 리뷰 글 삭제                                   | 지연 |
| GET    | /review/{review_id}/detail                                | 리뷰 상세 조회                                 | 지연 |
| GET    | /review/{cafe_id}/all                                     | 리뷰 최신순으로 모두 조회                         | 지연 |
| GET    | /review/{cafe_id}/best                                    | 리뷰 베스트 3개 조회                           | 지연 |
| POST   | /review/{cafe_id}/like                                    | 리뷰 좋아요/취소                               | 지연 |
| GET    | /review/{review_id}/comment                               | 리뷰에 대한 댓글 조회                                 | 지연 |
| POST   | /review/comment                                           | 댓글 작성                                      | 지연 |
| PUT    | /review/comment/{comment_id}                              | 댓글 수정                                    | 지연 |
| DELETE | /review/comment/{comment_id}                              | 댓글 삭제                                      | 지연 |
| GET    | /feed/user/{user_id}                                      | 유저 피드 보기                                 | 지연 |
| GET    | /feed/social                                              | 소셜 피드 보기                                 | 지연 |
