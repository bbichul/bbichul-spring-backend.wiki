## 📌 로그인/회원가입  
>API 설계  

| 기능 | Method | URL | request | response |  
| :----------- | :-----------: | :----------: | :----------: | -----------: |    
| 카카오 로그인 | POST | '/v2/user/me' | kakao init |   
| 로그아웃 |  |  | '/v2/user/unlink' |    

>카카오 소셜 로그인 기능 사용

## 📌 출/퇴근 시간 표시  
>API 설계  

| 기능 | Method | URL | request | response |
| :----------- | :-----------: | :----------: | :----------: | -----------: |  
| 체크인/아웃 | POST | api/check | {'present-time': present-time , '':"study-time" :study-time } | {"button-text": 출근 or 퇴근   "msg": CHECK-IN STATUS}


## 📌 캘린더 일정 기능
>API 설계

| 기능 | Method | URL | request | response |  
| :----------- | :-----------: | :----------: | :----------: | -----------: |   
| 달력 정보 가져오기 | GET | 'calendars/info' |  |  List::UserCalendar
| 메모 추가하기 | POST | 'calendars/memo |  |   
| 메모 불러오기 | GET | 'calendars/memo?dateData |  | CalendarMemo
| 달력 추가하기 | POST | 'calendars/option |  |  "캘린더가 추가되었습니다."
| 달력변경하고 메모가져오기 | GET | 'calendars/option?calendarType |  |   List::CalendarMemo>