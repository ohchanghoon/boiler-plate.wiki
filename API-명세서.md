``### 📍바로가기

* <a href="#-회원가입API">회원가입API</a>
* <a href="#-로그인API">로그인API</a>
* <a href="#-로그아웃API">로그아웃API</a>

### 회원가입API
* Request <br>

URL : /api/users/register <br>
Method : POST <br>
Content-type : application/json; <br>
```javascript
{
   name: String,
   email: String,
   password: String
}
```
* 예시
```javascript
{
   name: "changhoon",
   email: "och@gmail.com",
   password: "1234567"
}
```

* Response <br>

status

> 성공 , 실패

***
### 로그인API
> 성공 , 실패

***
### 로그아웃API
> 성공 , 실패