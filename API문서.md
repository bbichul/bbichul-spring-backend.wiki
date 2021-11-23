## 📌 로그인/회원가입  
>API 설계  

| 기능 | Method | URL | request | response |  
| :----------- | :-----------: | :----------: | :----------: | -----------: |    
| 카카오 로그인 | auth API | '/v2/user/me' | kakao init |   
| 로그아웃 |  |  | '/v2/user/unlink' |    

>카카오 소셜 로그인 기능 사용

## 📌 출/퇴근 시간 표시  
>API 설계  

| 기능 | Method | URL | request | response |
| :----------- | :-----------: | :----------: | :----------: | -----------: |  
| 체크인/아웃 | POST | api/check | {'present-time': present-time , '':"study-time" :study-time } | {"button-text": 출근 or 퇴근   "msg": CHECK-IN STATUS}