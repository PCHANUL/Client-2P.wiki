# 이인용 :video_game:

둘이서 온라인으로 즐기는 미니게임!

`<canvas> + socket.io` = 실시간 데이터의 시각화

# Wireframe

![](https://lh3.googleusercontent.com/pw/ACtC-3efVgMUbhNr1eJLbODo6wtcY-KX3AaxSIwp4IJNfrNI4Twm4LDWe_A39B1WkHQpj7zEZY493WYqBE_jW2J62Zk4RHwxHuVnWtBpMSCsjyN1S9nbVBnol7tbnE-Mg2m2ra9WHK7Pwc6cXNEnXKvBvLlS=w739-h1292-no?authuser=0)

# Gameflow

* 두더지 게임

![](https://lh3.googleusercontent.com/pw/ACtC-3eSzzt0tOWdb6DJtnLi-cbpzNG8CMGEidcoEG030O-uMs7b5CB7GIwkTNjD_3i64j0KAg1qvCm4Zq2fLr9W3zgVk1VdQwsbYdeR8es2PZ1zueNGz81vvvqw9ufOYYmwg-p5OCA4VXil2MZbBW9Hnx37=w1006-h600-no?authuser=0)

# Schema

![](https://lh3.googleusercontent.com/pw/ACtC-3cwMmKlwj9KqxgaCKbEVVBzY6MmPJ38JYBFT6jFV0hnu7qtvu8EddwMIosOz49F80DH9vRFdT8-oWKjlMI-_Av7J3FHzkNJNPTep_u3TeRWy6TalwBV4CN0iPs8c_8mQleyo1eEgfFpdEXk2fBpQ4KA=w790-h547-no?authuser=0)

# Stand up meeting

* 10:00 ~ 10:30 
  * [Week 01](https://github.com/codestates/2P-client/wiki/Week-01)
  * [Week 02](https://github.com/codestates/2P-client/wiki/Week-02)
  * [Week 03](https://github.com/codestates/2P-client/wiki/Week-03)
  * [Week 04](https://github.com/codestates/2P-client/wiki/Week-04)

# Retrospective

* 한 스프린트를 마칠때마다 회고를 기록합니다
  * [회고 기록](https://github.com/codestates/2P-client/wiki/Retrospective)

# Rules :closed_book:

* Code rules :orange_book:
  * npm - 6.14.4
  * node - 12.18.2
  * lint - 6.8.0
  * 변수이름 - camelCase
  * css - BEM
  * commit - 작업위치_작업내용(ADD, FIX, REMOVE, UPDATE ...)
  * branch - feature/#00(이슈번호)/이슈이름
* team rules
  * 평일 저녁 코드리뷰 - 21:00 ~ 22:00
  * 주말 코드리뷰 - 16:00 ~ 17:00(토), 19:00 ~ 20:00(일)
# Stack

Frontend - React, Typescript, Redux, Axios(+@ React Native)

Backend - Express, Express-session, MySQL, Axios, Socket.io

# Project step
* ## Bare minimum
1. 로그인/회원가입/로그아웃 (+ 소셜 로그인)
2. 마이페이지 ( 게임별 승률, 아바타( + 수정), 닉네임(수정 X), 뒤로가기 )
3. 두더지 게임 (2인, 누가 빨리 두더지를 잡나), 타일 매트릭스
4. 대기방 액션 ( 게임 준비 ( 모두가 준비 -> 5초 카운트, 게임 시작), 나가기)
5. 게임 선택 창 ( 게임 선택창, 마우스 오버 이벤트 (방 참가 / 방 생성))
6. 방 선택 (방 생성, 게임 선택으로 돌아가기, 방 보이기 ( + 좌물쇠 ), 인원 수, 진행상황)
7. 게임 결과창 ( + 5초 뒤에 대기방 )
* ## Advanced
1. 다른 게임들 ( 핑퐁, 2인 사천성, 묵찌빠 (하나 빼기) ... )
2. 게임 승률별 랭킹 시스템 ( + 프로필 테두리 같은 상위 유저의 차별화)
3. 방 정렬, 방 검색
4. 게임중 이모티콘 ( 감정 표현 )
* ## Nightmare
1. 초대 링크
2. 공개방/ 비공개방
3. 게임중 나간 경우에 대한 대처 ( 인터넷 상태로 인한 끊김, 고의로 자리비움 ) - 상대방이 나간 경우 알려주는 모달창 / 나간 사람이 자동으로 패

4. 통신 상태 확인 ( + 네트워크 지연 시간 )
5. 다른 게임들 (맞고, 라이츄 배구, 마피아, ...)
6. pvc 기능 (AI)
7. 자동 매칭
#
