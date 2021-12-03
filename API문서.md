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
| 달력 정보 가져오기 | GET | 'calendars/info' |  |  List::UserCalendar
| 메모 추가하기 | POST | 'calendars/memo |  |   
| 메모 불러오기 | GET | 'calendars/memo?dateData |  | CalendarMemo
| 달력 추가하기 | POST | 'calendars/option |  |  "캘린더가 추가되었습니다."
| 달력변경하고 메모가져오기 | GET | 'calendars/option?calendarType |  |   List::CalendarMemo