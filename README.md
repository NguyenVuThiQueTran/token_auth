## token_auth

22664681 - Nguyễn Vũ Thị Quế Trân

npm install 
npm init -y 
npm install express 
npm install cookie-parser 
npm install express-session 
npm install mongoose

## Chạy project
node app.js

5. token_auth

## a. go to profile

Method: GET
URL: http://localhost:3000/api/auth/profile
![alt text](public/results/profile.png)

## b. go to register
Method: POST
URL: http://localhost:3000/api/auth/register
![alt text](public/results/register.png)

## c. login
Method: GET
URL: http://localhost:3000/api/auth/login
![alt text](public/results/login.png)

Copy token to acces resource later.
## d. Go to profile with token
Method: GET
URL: http://localhost:3000/api/auth/profile
![alt text](public/results/profiles.png)