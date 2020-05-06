## 온라인 야구게임

<details markdown="1">
<summary>
기획서 요구사항 내용 정리

</summary>

# 1.게임 첫 화면

![](https://postfiles.pstatic.net/MjAyMDA1MDRfMjcw/MDAxNTg4NTcxODkyOTYw.g00etd3yEBJm2hDxJEKN0t8QjCW9M5sKcUlMhrIctz0g.-wgKcbNIMKVr0tNFlmEHOGZdYYNYotNjeK9Dy1YWlDIg.PNG.ehak3/1.png?type=w580)



- 첫 화면은 사용자가 참가할 수 있는 게임 목록이 나타난다.
- **게임 목록**
  - 게임별로 상대 팀이 양쪽에 표시 (왼쪽 : 원정팀 / 오른쪽 : 홈팀)
  - 팀 이름 위에 hover 시 팀 이름 색깔이 변경, 마우스를 떼면 다시 원래 색으로 변경
  - 팀 이름 클릭 시 게임 진행 화면으로 전환 후 게임 시작
  - 팀 이름 클릭 시 다른 사람이 이미 해당 팀을 선점한 상태라면 게임 참가 불가, 4번 문구 변경
  - 4번 문구는 "참가할 게임을 선택하세요!"가 초기 문구, 선점된 팀 클릭 시 "이미 선택된 팀입니다. 다른 팀을 선택해주세요!" 로 문구 변경
  - 마우스가 5번 영역에 있을 때 스크롤이 나타나고, 스크롤 시 더 많은 게임 목록을 볼 수 있다. 





# 2.게임 진행 화면

### [ 수비 ]

![](https://postfiles.pstatic.net/MjAyMDA1MDRfMTQ1/MDAxNTg4NTcxODkyOTU5.nLY8esaUAGSRTh5MTM3-AjYfEurpTP3fUvKRCNtT8ksg.hrBpMgxxu_bC08GSf7FO2XjK_rCNhpM1AMTM55mv90Ig.PNG.ehak3/2.png?type=w580)



- 홈팀 선택 후 게임 시작 시 위와 같은 게임 진행 화면이 나타난다.
- **화면 상단**
  - 원정팀 이름, 홈팀 이름, 각 팀의 점수가 표시
  - 내가 플레이 하고 있는 팀을 알 수 있도록 표시
- **진행 현황판 (화면 중간)**
  - 1,2,3루에 나간 주자 표시
  - 주자 이동 시 라인을 따라 이동하는 애니메이션 구현
  - 진행 현황판 왼쪽 상단에 **스트라이크,볼,아웃** 개수가 색이 채워진 동그라미로 표현
  - 현재 게임 회차와 선택한 팀이 공격인지 수비인지 알 수 있도록 표시 (ex. 2회초 수비)
  - 수비 시에는 중앙에 4번과 같은 PITCH 버튼이 나타난다.
- **PITCH 버튼**
  - 버튼 클릭 시 투수가 공을 던진다. 
  - 확률에 따라 스트라이크,볼,안타 중 하나로 처리
  - 스트라이크 3개 시 아웃
  - 볼 4개 시 안타 -> 주자가 1루로 진루
  - 처리된 결과가 전체 화면에 반영 (파울과 데드볼 등은 무시)

- **화면 우측 상단**
  - 현재 투수 이름과 투구 수 표시
  - 타석에 있는 타자 이름과 타석, 안타 수 표시 
- **중계영역 (화면 우측 하단)**
  - 투수가 공을 던질 때마다 업데이트
  - 현재 타자 이름은 타자가 공을 치는 동안 강조된 색깔로 상단에 고정
  - 투수가 새로 공을 던질 때마다 고정된 타자 이름 아래 내용들이 밀리면서 새로운 공과 볼 카운트 나타남
  - 다음 타자로 교체되면 지난 타자의 이름의 색깔이 변경되고 다른 내용들과 마찬가지로 함께 아래로 
  - 중계 영역 스크롤 가능, 지나간 내용 볼 수 있다. 

### [ 공격 ]


![](https://postfiles.pstatic.net/MjAyMDA1MDRfNzEg/MDAxNTg4NTczNDgwMjAy.pV3f-6YG3tyy1Ulg__T0lOY8BXf6BpWclkikHGnR01Ag.51VUYkx0jO8ynlqH-7l_41jit0vNudPYl4bsOOCDrQog.PNG.ehak3/2.png?type=w580)


- 원정팀 선택 후 게임 시작 시 위와 같은 게임 진행 화면이 나타난다.
- 게임 진행 화면은 주기적으로 최신 데이터로 업데이트
- **화면 상단**
  - 수비 화면과 동일
- **진행 현황판**
  - 수비 화면과 동일 , 다만 공격 시에는 PITCH 버튼이 없다.

- **화면 우측 상단**
  - 수비 화면과 동일
- **중계영역 (화면 우측 하단)**
  - 수비 화면과 동일





# 3.상세 점수 팝업

![](https://postfiles.pstatic.net/MjAyMDA1MDRfMjMx/MDAxNTg4NTcxODkyOTM1.M94pqVDmX6m6HzhXp7Z7W_NQc6TSCkTgLoYIeQx-HJUg.LwdksSKFS6R1B9PGD4Fk_XSyH8BTRR5FqBeZ0DOKmtYg.PNG.ehak3/3.png?type=w580)



- 게임 화면에서 마우스를 상단 라인 방향으로 가져가면 위에서 아래로 슬라이드로 상세 점수 팝업이 나타난다.
- 게임 진행 회차별로 점수가 표시
- 원정팀이 위, 홈팀이 아래에 표시
- 내가 플레이 하고 있는 팀을 알 수 있도록 표시
- 맨 우측에는 득점 표시
- 현재 공격팀 표시
- 상세 점수 팝업이 뜰 때 게임 진행 화면은 어둡게 처리
- 팝업 영역 외 다른 곳을 클릭하면 상세 점수 팝업은 다시 슬라이드 되면서 사라짐
- 팝업 영역 사라지면 게임 진행 화면은 다시 밝게 처리




# 4.선수 명단 팝업

![](https://postfiles.pstatic.net/MjAyMDA1MDRfMjAy/MDAxNTg4NTcxODkyOTQw.CKG62iVuf4q8w9AFxFEN7cjn6SdwssQwRGWGLMfWy_cg.muHljSsV6-1y56QhWliDs8w97n5NJHdqWtDyf9LOFEog.PNG.ehak3/4.png?type=w580)



- 게임 화면에서 마우스를 하단 라인 방향으로 가져가면 아래에서 위로 슬라이드 되면서 선수 명단 팝업이 나타난다.
- 팝업 상단에 팀 이름 표시
- 원정팀은 왼쪽에, 홈팀은 오른쪽에 위치
- 현재 내가 플레이하고 있는 팀을 알 수 있도록 표시
- 각 팀의 선수들 명단이 목록으로 표시
- 타석, 안타, 아웃 횟수를 표시하고 평균치를 표시
- 공격팀은 현재 타자, 수비팀은 현재 투수를 표시
- 하단에는 Totals 항목으로 전체 선수의 타석, 안타, 아웃 횟수를 합산해서 표시
- 선수 명단 팝업이 뜰 때 게임 진행화면 어둡게 처리
- 팝업 영역 외 다른 곳을 클릭하면 선수 명단 팝업은 슬라이드 되면서 아래로 사라지고, 게임 진행 화면은 다시 밝게 보여짐 

</details>

▶ #### [요구사항 Feature 단위 정리 스프레드시트](https://docs.google.com/spreadsheets/d/1t7h25WyfNYnkbhv6lIoLrdrdeowFeFBwVWVROR-xb_M/edit#gid=0)
