<details>
<summary>Week2 Stand up Meeting 2020.07.20</summary>

* date : 2020.07.20
* participants : `최원준, 오원섭, 최필립, 박찬울`
* sprint : `sprint2`
* significant
  * 패킷정리
  * client
    * 컴포넌트 구성 마무리
    * 라우터 설정
  * server
    * 방만들기 거의 완료, 채팅 시작
    * 로그인 구현
    * 대기방 정리
* etc
  * 배포는 목요일
  * 이번주 안으로
  
</details>
<details>
<summary>Week2 Stand up Meeting 2020.07.21</summary>

* date : 2020.07.21
* participants : `최원준, 오원섭, 최필립, 박찬울`
* sprint : `sprint2`
* significant
  * client
    * 채팅 소켓 데이터 정리
    * 게임시작은 서버에서 결정
  * server
    * 로그인 구현완료
    * 마이페이지, 로그아웃구현시작
  * 채팅방장이 겹친다면?
  * 방장이 나가면 방은 터진다.
  * 데이터 사용에 따른 저장공간 구분
</details>
<details>
<summary>Week2 Stand up Meeting 2020.07.22</summary>

* date : 2020.07.22
* participants : `최원준, 오원섭, 최필립, 박찬울`
* sprint : `sprint2`
* significant
  * client
    * 리듀서 통합
    * 다른 페이지로 이동하는 상황 핸들링
  * server
    * 마이페이지 API 생성
    * 채팅 웹 서버 구현방법
* etc
  * 게임ID정리
  * 게임시작 로딩페이지
  
</details>
<details>
<summary>Week2 Stand up Meeting 2020.07.23</summary>

* date : 2020.07.23
* participants : `최원준, 오원섭, 최필립, 박찬울`
* sprint : `sprint2`
* significant
  * client
    * 클라이언트와 서버연결
    * 로그인 구현
    * 채팅 구현
  * server
    * selectRoom 페이지에서 방 생성인 표시
    * isLocked로 잠긴화면 서버에서 비밀번호 확인
* etc 
  * 
  
</details>
<details>
<summary>Week2 Stand up Meeting 2020.07.24</summary>

* date : 2020.07.24
* participants : `최원준, 오원섭, 최필립, 박찬울`
* sprint : `sprint2`
* significant
  * 패킷정리
  * client
    * 로그인유지 클라이언트 쿠키활용
    * 채팅방의 메세지중복문제
    * 클라이언트 리듀서정리
  * server
    * 서버 분리구현(채팅, 게임)
* etc
  * 
  
</details>
<details>
<summary>Weekend Stand up Meeting 2020.07.25 - 26</summary>

* date : 2020.07.25 - 26
* participants : `최원준, 오원섭, 최필립, 박찬울`
* sprint : `sprint2`
* significant

서버가 분리되어야한다면 클라이언트도 분리되어야하는가
 - 게임서버가 계속 연결되어 있어야한다.
 - 테스트를 할 때 번거로움이 존재한다.

하나의 클라이언트에서 모든 화면을 렌더링하고
게임서버들에 접속하여 서버에서 처리하는 데이터들을 받아서 화면에 보여준다.

클라이언트
 - 게임중 유저가 나가면 게임화면에는 유저가 나갔다는 알림과 함께 카운터가 시작
 - 나간 유저는 어느화면으로 이동하던지 다시 게임화면으로 돌아간다.
 - 게임방 아이디는 클라이언트 쿠키에 저장되어 어느화면에서든 다시 접속

* etc

  
</details>