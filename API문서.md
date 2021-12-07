## 📌 로그인/회원가입  


## 📌 출/퇴근 시간 표시  
>API 설계  

| 기능 | Method | URL | request | response |
| :----------- | :-----------: | :----------: | :----------: | -----------: |  
| 체크인/아웃 | POST | api/check | {'present-time': present-time , '':"study-time" :study-time } | {"button-text": 출근 or 퇴근   "msg": CHECK-IN STATUS}

## 📌 팀 페이지 기능 
>API 설계  

| 기능 | Method | URL | request | response |  
| :--------: | :--------: | :-------: | :-------: | :--------: |    
| 팀 소속 여부 확인 | GET | '/team' |  | message |
| 팀 만들기 | POST | '/team' | {teamname : team} | teamname |
| 팀원 출결 현황 조회 | GET | '/team/task' |  | user list |
| 팀 가입 | POST | 'team/signup' | {teamname:invitename} | message |
| 팀명 조회 | POST | 'team/checkname' | {teamname:teamname} | message |
| to do list 진행상황 그래프 | POST | '/team/progressbar' | | {doneCount:doneCount, percent:percent} |
| to do list 저장 | POST | '/team/task' | {task : task} | teamTask |
| to do list 가져오기 | GET | '/team/task' |  | teamTask |
| to do list 상태 변경 | POST | '/team/changetask' | {id:id} |  |
| to do list 삭제 | POST | '/team/deletetask' | {id:id} | {doneCount:doneCount, percent:percent} |
 

## 📌 캘린더 일정 기능
>API 설계

| 기능 | Method | URL | request | response |  
| :----------- | :-----------: | :----------: | :----------: | -----------: |   
| 달력 정보 가져오기 | GET | 'calendars/infos' |  |  List::UserCalendar
| 메모 추가하기 | PUT | 'calendars/memo |  |   
| 메모 불러오기 | GET | 'calendars/memo?date | date=0000Y00M0 | CalendarMemo
| 달력 추가하기 | POST | 'calendars/option |  |  "캘린더가 추가되었습니다."
| 달력변경하고 메모가져오기 | GET | 'calendars/option?type | type=CalendarType |   List::CalendarMemo

## 📌 마이페이지 기능
>API 설계  

| 기능 | Method | URL | request | response |  
| :----------- | :-----------: | :----------: | :----------: | -----------: |    
| 일별 공부시간 그래프 | POST | '/line-graph' | year, month | day_list, day_time_list
| 요일별 공부시간 그래프 | POST | '/bar-graph' | year, month | monday, tuesday,wednesday, thursday, friday, saturday, sunday
|개인 목표 설정 |GET|'/goal'| | end_date, start_date, goal_hour
|개인 목표 설정|PUT|'/goal'|end_date, start_date, goal_hour |end_date, start_date, goal_hour
|각오 세터|GET|'/resolution'||resolution
|각오 |PUT|'/resolution'|resolution| resolution
## 📌 회원가입, 로그인, 탈퇴 기능
>API 설계 
 
| 기능 | Method | URL | request | response|
| :----------- | :-----------: | :-----------: | :-----------:  | :-----------: 
| **회원가입 기능** |**Post** |  **/signup**  | **{username:username,  password:password}**| alert
| **로그인 기능** | **Post** |   **/login** | **{username:username,  password:password}**|alert
| **닉네임 중복체크 기능** | **Post** | **/check** |**{"username":username}**|message
| **회원탈퇴 기능** | **Post** | **/status** |**{"status": true}**|alert

## 📌 메인페이지 기능
>API 설계  

| 기능 | Method | URL | request | response|
| :----------- | :-----------: | :-----------: | :-----------:  | :-----------: 
|**공부시작시 check-in 기능** |**Post** | **/user** | **{"isstudying": true}**|
| **공부시간 저장 및 check-out 기능** |**Post** | **/time** | **{"study_time":(study_time), "isstudying": false}**|alert
|**00시 기준 전날, 당일 공부시간 저장**  | **Post** | **/ytime**| **{"study_time":(study_time), "isstudying":false,"yesterday_time":localStorage.getItem("yesterday_study_time")}**|alert
| **명언 보여주기 기능** |**Get** | |**wise**|

