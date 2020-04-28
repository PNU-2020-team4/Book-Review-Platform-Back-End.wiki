Base URL : https://pnubookreview.herokuapp.com

**1. /ConnectionTest : 연결 테스트**

Request data : x
Response data : { responseCode : 200 }

**2. /login : 회원가입, 로그인**

Request data : 
```json
data = {
"id":"12", 
"name":"Hi", 
"nick":"Test", 
"birth":"0912", 
"email":"test@test.com", 
"age":"19-20", 
"gender":"M"
}
```
Response data : 
```json
{
"id":"12", 
"name":"Hi", 
"nick":"Test", 
"birth":"0912", 
"email":"test@test.com", 
"age":"19-20", 
"gender":"M", 
"hist_cnt": 0
}
```
**3. /mypage : 개인정보 조회**
