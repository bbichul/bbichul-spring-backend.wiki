# 삐출 API 문서

## 📌 팀 페이지 기능 
>API 설계  

| 기능 | Method | URL | 
| :--------: | :--------: | :-------: | 
| 팀 소속 여부 확인 | GET | /teams |  | message |
| 팀 만들기 | POST | /teams |  | 
| 팀원 출결 현황 조회 | GET | /teams/status?teamid={id} |  | 
| 팀 가입 | POST | /teams/signup | {teamname:invitename} | message |
| 팀명 중복 조회 | GET | /teams?teamnaem={teamname} | {teamname:teamname} | message |
| to do list의 전체 진행상황 그래프 조회 | GET | /teams/task/graph?teamid={id} | | {doneCount:doneCount, percent:percent} |
| to do list의 task 저장 | POST | /teams/task | {task : task} | teamTask |
| to do list의 task 조회 | GET | /teams/task |  | teamTask |
| to do list의 task 상태 변경 | PUT | /teams/task/status | {id:id} |  |
| to do list의 task 삭제 | DELETE | /teams/task | {id:id} | {doneCount:doneCount, percent:percent} |
 

## 📌 캘린더 일정 기능
>API 설계

| 기능 | Method | URL | 
| :----------- | :-----------: | :----------: |
| 달력 정보 가져오기 | GET | /calendars |  |  List::UserCalendar
| 메모 추가하기 | PUT | /calendars/calendar/memo |  |   
| 메모 불러오기 | GET | /calendars/calendar/memo?id&date |id=calendarId&date=0000Y00M0 | CalendarMemo
| 달력 추가하기 | POST | /calendars/calendar |  |  "캘린더가 추가되었습니다."
| 달력변경하고 메모가져오기 | GET | /calendars/calendar?id | id=calendarId|   List::CalendarMemo

## 📌 마이페이지 기능
>API 설계  

| 기능 | Method | URL | 
| :----------- | :-----------: | :----------: |   
| 일별 공부시간 그래프 | GET | /users/graph?year={year}&month={month}&graph=line | year, month | day_list, day_time_list
| 요일별 공부시간 그래프 | GET |users/graph?year={year}&month={month}&graph=week| year, month | monday, tuesday,wednesday, thursday, friday, saturday, sunday
|개인 목표 조회 |GET|/users/goal| | end_date, start_date, goal_hour
|개인 목표 설정|PUT|/users/goal|end_date, start_date, goal_hour |end_date, start_date, goal_hour
|각오 조회|GET|/users/resolution||resolution
|각오 |PUT|/users/resolution|resolution| resolution
## 📌 회원가입, 로그인, 탈퇴 기능
>API 설계 
 
| 기능 | Method | URL |
| :----------- | :-----------: | :-----------: | 
| **회원가입 기능** |**Post** |  **/users/signup**  | **{username:username,  password:password}**| alert
| **로그인 기능** | **Post** |   **/users/login** | **{username:username,  password:password}**|alert
| **닉네임 중복체크 기능** | **Post** | **/users/check** |**{"username":username}**|message
| **회원탈퇴 기능** | **Post** | **/users/status** |**{"status": true}**|alert

## 📌 메인페이지 기능
>API 설계  

| 기능 | Method | URL | 
| :----------- | :-----------: | :-----------: | 
|**공부시작시 check-in 기능** |**Post** | **/times/check-in** | **{"isstudying": true}**|
| **공부시간 저장 및 check-out 기능** |**Post** | **/times/check-out** | **{"study_time":(study_time), "isstudying": false}**|alert
|**00시 기준 전날, 당일 공부시간 저장** |**Post** | **/yesterdays/time**  |**{"study_time":(study_time), "isstudying":false,"yesterday_time":localStorage.getItem("yesterday_study_time")}**|alert|
| **명언 보여주기 기능** |**Get** |**/wise** ||

