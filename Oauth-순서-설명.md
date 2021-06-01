#Oauth 순서


1. github.com 에서 인증해주세요.
 * FE client_id: 4bdf86ae6f902ecb6b59
```
https://github.com/login/oauth/authorize?client_id=4bdf86ae6f902ecb6b59&scope=user
```
 
 
 * iOS client_id: 520492e67c5fff6e4250
```
https://github.com/login/oauth/authorize?client_id=520492e67c5fff6e4250&scope=user
```



2. callback url로 코드 받으시면 됩니다.
   

   example)
   ![image](https://user-images.githubusercontent.com/59398492/120258928-e5895900-c2cd-11eb-8aeb-601f942d1335.png)


 * FE - callback URL 
```
localhost:3000
```

 * iOS - callback URL
```
airbnb://
```



3. 받은 code로 API에 login [POST]요청 보내주세요
   params : code, typeCode
   * FE typeCode: 1
   * iOS typeCode: 2
  
Request  
```
[POST]
http://http://3.34.235.181///login?code=99082810016e3f4370a8&typeCode=2  
```

Response  
```json
{
       "name": null,
       "email": "joonki402@gmail.com",
       "userId": "kjk402",
       "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE2MjI1MTQ1NjIsInVzZXJJZCI6ImtqazQwMiJ9.vE7k5R2-f5qOz6Jzntf0rd2s6R7hpgz5e6jsGbZFvHE"
}
```


4. 받은 token을 활용하여 예약하기, 예약취소하기, 예약내역보기 시에 Header에 포함시켜주세요.

 ```
 Header Key : Authorization
       Value: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE2MjI1MTQ1NjIsInVzZXJJZCI6ImtqazQwMiJ9.vE7k5R2-f5qOz6Jzntf0rd2s6R7hpgz5e6jsGbZFvHE
 ```
