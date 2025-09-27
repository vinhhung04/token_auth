
## Token Auth API Testing Guide (by Mr. Huynh Nam)

### a. Go to Profile (GET /profile)
1. Send GET request to `/profile`.
![alt text](img/image.png)

### b. Register (POST /register)
1. In Postman, send POST to `/register` with JSON body:
	 ```json
    {"username": "admin", "password": "12345", "email": "abc@gmail.abc"}
	 ```
![alt text](img/image1.png)
### c. Login (POST /login)
1. In Postman, send POST to `/login` with JSON body:
	 ```json
    {"username": "admin", "password": "12345", "email": "abc@gmail.abc"}
	 ```
2. Copy the token from the response for later use.
![alt text](img/image2.png)
### d. Go to Profile with Token
1. Use the token from login/register as above.
2. Set `Authorization` header: `Bearer <your_token>`.
3. Send GET request to `/profile`.
![alt text](img/image3.png)
Question: Modify code to make token expried?
### Token Expiry Test
**Token now expires in 10 seconds.**
1. Login or register to get a token.
2. Wait more than 10 seconds.
3. Try to access `/profile` with the token.
4. You should receive an `Invalid token` or `Access denied` error.

---
WRITTEN BY MR. HUYNH NAM
