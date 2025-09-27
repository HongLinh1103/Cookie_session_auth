# Lab6 – Cookie Session Auth Demo

## Câu A – Chạy chương trình
<img src="img/chaychuongtrinh.png" alt="" />

## Câu B – Đăng ký tài khoản (Register)
### 🔹 Đăng ký tài khoản mới
1. Sử dụng **Postman** → `POST /auth/register`  
2. Chuyển sang tab **Body** → **raw**.
3. Nhập dữ liệu JSON:  
 ```json
{
  "username": "linh",
  "password": "12345"
} 
```
4. Nhấn **Send** để gửi request.
5. Kết quả trả về: 
 ```json
{
  "message": "User registered successfully!"
}
 ```
<img src="img/register1.png" alt="" />

### 🔹 Kiểm tra tài khoản mới trong database
1. Collection **users**
- Sau khi gửi request Register, hệ thống đã lưu thông tin user mới 
- Password được mã hóa (hash) bằng bcrypt nên trong DB không lưu plain text.
→ Đây là bước xác nhận rằng đăng ký thành công và user đã được lưu vào database.
<img src="img/register2.png" alt="" />

2. Collection **sessions**
- Sau khi đăng ký xong, collection này vẫn trống vì bạn chưa login.
- Khi bạn thực hiện **Login** , server sẽ tạo một session, lưu vào collection sessions, đồng thời trả cookie cho client.
<img src="img/register3.png" alt="" />

## Câu C – Đăng nhập tài khoản (Login)
### 🔹 Đăng ký tài khoản vừa tạo
1. Sử dụng **Postman** → `POST /auth/login`  
2. Chuyển sang tab **Body** → **raw**.
3. Nhập dữ liệu JSON:  
 ```json
{
  "username": "linh",
  "password": "12345"
} 
```
4. Nhấn **Send** để gửi request.
5. Kết quả trả về: 
```json
{
  "message": "Login successful!"
}
```
<img src="img/login1.png" alt="" />

### 🔹 Kiểm tra session trong MongoDB
Vào collection sessions: thấy có một document mới chứa thông tin session, bao gồm:

- _id: id của session.

- expires: thời điểm session hết hạn.

- session: dữ liệu session được lưu (cookie, user…).
<img src="img/login2.png" alt="" />

## Câu D – Profile (Truy cập thông tin user)
1. Sử dụng **Postman** → `GET /auth/profile`  
2. Chuyển sang tab **Body** → **raw**.
3. Nhập dữ liệu JSON:  
 ```json
{
  "username": "linh",
  "password": "12345"
} 
```
4. Nhấn **Send** để gửi request. Do trước đó đã **Login** thành công, Postman sẽ tự động gửi kèm **cookie session** trong request.
5. Kết quả trả về thông tin user đã đăng nhập:
 ```json
{
  "_id": "68d7b442a30477e52da1906a",
  "username": "linh",
  "__v": 0
} 
```
<img src="img/profile.png" alt="" />

## Câu E – Đăng xuất (Logout)
### 🔹 Gửi request Logout
1. Sử dụng **Postman** → `GET /auth/logout`  
2. Chuyển sang tab **Body** → **raw**.
3. Nhập dữ liệu JSON:  
 ```json
{
  "username": "linh",
  "password": "12345"
} 
```
4. Nhấn **Send** để gửi request.
5. Kết quả trả về: 
 ```json
{
  "message": "Logout successful!"
} 
```
<img src="img/logout1.png" alt="" />

### 🔹 Kiểm tra cookie trên client
- Sau khi logout, vào tab Cookies của Postman → thấy không còn cookie nào được lưu
<img src="img/logout2.png" alt="" />

### 🔹 Kiểm tra trên MongoDB
- Trước khi logout: có 1 document lưu session.
- Sau khi logout: collection trống (This collection has no data).
<img src="img/logout3.png" alt="" />