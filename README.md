# 🔐 Local Passport Auth Service

Ứng dụng **Authentication Service** sử dụng **Node.js, Express, MongoDB** và **Passport.js (Local Strategy)**.  
Hệ thống này cho phép người dùng **đăng ký, đăng nhập, đăng xuất** với xác thực bằng **username/email + password**.

---

## 🚀 Công nghệ sử dụng
- **Node.js + Express.js** – Backend framework
- **MongoDB + Mongoose** – Database & ODM
- **Passport.js (Local Strategy)** – Xác thực người dùng với username/email + password
- **Bcrypt.js** – Hash mật khẩu
- **Express-session** – Lưu session đăng nhập
- **Body-parser** – Xử lý request body

---

## 📂 Cấu trúc thư mục
```bash
local_passport_auth_service/
│── config/
│ └── passport.js # Cấu hình passport local strategy
│── models/
│ └── User.js # Mongoose user schema
│── routes/
│ └── auth.js # Routes cho login, register, logout
│── public/
│ └── results/ # Ảnh minh họa
│── app.js # Điểm khởi động chính
│── package.json
│── package-lock.json
│── .gitignore
│── README.md
```

## ▶️ Cách chạy
```bash
# 1. Clone repo
git clone https://github.com/your-username/local_passport_auth_service.git
cd local_passport_auth_service

# 2. Cài dependencies
npm install

# 3. Chạy server
npm start
```

Server chạy tại: http://localhost:3000

## 🔑 Tính năng chính

✅ Đăng ký tài khoản mới (hash mật khẩu bằng bcrypt)

✅ Đăng nhập bằng email/username + password (sử dụng Passport Local Strategy)

✅ Lưu trạng thái đăng nhập bằng session

✅ Đăng xuất (xóa session + cookie)

✅ Middleware bảo vệ route chỉ cho phép user đã login truy cập

## 🖼️ Ảnh minh họa
## Đăng ký
![register](public/results/register.png)

## Đăng nhập
![login](public/results/login.png)

## Xem profile
![login](public/results/profile.png)
