# 🐳 VivuChat – Docker Compose Deployment
repository chứa **cấu hình Docker Compose** để
triển khai toàn bộ hệ thống trò chuyện, bao gồm:

-   **Backend (NestJS)**
-   **Frontend (React)**
-   **MySQL Database**
-   **Redis**

------------------------------------------------------------------------

## 📁 Cấu Trúc Thư Mục

    .
    ├── docker-compose.yml
    ├── .env.example
    └── README.md

------------------------------------------------------------------------

## ⚙️ 2. Requirements

Trước khi chạy dự án, hãy đảm bảo hệ thống của bạn có:

-   **Docker** ≥ 20.x\
-   **Docker Compose** ≥ 2.x\
-   `.env` file (copied from `.env.example`)

------------------------------------------------------------------------

## 📝 3. Thiết lập biến môi trường

Copy file:

``` bash
cp .env.example .env
```

Sau đó mở `.env` và điền toàn bộ thông tin cần thiết như:

-   Database (MySQL)
-   Email service
-   JWT secrets
-   Redis
-   Cloudflare R2

------------------------------------------------------------------------

## 🐳 4. Chạy ứng dụng

Chạy toàn bộ hệ thống:

``` bash
docker compose up -d
```

Kiểm tra logs:

``` bash
docker compose logs -f
```

------------------------------------------------------------------------

## 🌐 5. Access Applications

  Service                URL
  ---------------------- -----------------------
  Frontend (React)       http://localhost:3000
  Backend (NestJS API)   http://localhost:3001
  MySQL                  localhost:3305
  Redis                  localhost:6379

------------------------------------------------------------------------

## 🔄 6. Rebuild Containers

Nếu bạn thay đổi code FE/BE và muốn rebuild:

``` bash
docker compose pull
docker compose up -d --build
```

------------------------------------------------------------------------

## 🛑 7. Stop All Services

``` bash
docker compose down
```

Nếu muốn xóa toàn bộ dữ liệu MySQL + Redis:

``` bash
docker compose down -v
```

------------------------------------------------------------------------

## 🧱 8. Services Included

### ✅ Backend (NestJS)

-   Image: `daonguyen2941/chat-backend:latest`
-   Port: `3001`
-   Github: [Backend](https://github.com/DaoNguyen2941/app-chat-nestjs.git)
### ✅ Frontend (React)

-   Image: `daonguyen2941/chat-frontend:dev`
-   Port: `3000 → 80`
-   Github: [Frontend](https://github.com/DaoNguyen2941/app-chat-react.git)
### 🗄️ MySQL 

-   Image: `mysql:8.0`
-   Port: `3305 → 3306`
-   Volume: `mysql_data`

### ⚡ Redis

-   Image: `redis:latest`
-   Port: `6379`
-   Volume: `redis_data`

------------------------------------------------------------------------

## 📩 9. Notes

-   Nhớ **không commit file `.env` thật lên GitHub**.
-   Nếu bạn deploy server (VPS / cloud), update API URL trong FE.
-   Các image FE/BE cần được build và push trước khi chạy Compose.

------------------------------------------------------------------------

## 📧 Liên hệ

Email: daonguyen2941@gmail.com

GitHub: @DaoNguyen2941