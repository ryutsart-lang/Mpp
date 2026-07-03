# 🎓 Student Management System (Full Stack)

ระบบจัดการข้อมูลนักศึกษาแบบ Full Stack
**React.js + Tailwind CSS** (Frontend) · **Node.js + Express.js** (Backend) · **MySQL** (Database) · **JWT Authentication**

---

## ✨ คุณสมบัติของระบบ

### 👨‍🎓 ฝั่งนักศึกษา
- **Login** ด้วยรหัสนักศึกษา + รหัสผ่าน (ไม่ใช้ Email)
- **สมัครสมาชิก** — ระบบตรวจสอบรหัสนักศึกษากับฐานข้อมูลที่ Admin เพิ่มไว้
  - หากไม่พบ → `"ไม่พบข้อมูลนักศึกษา กรุณาติดต่อผู้ดูแลระบบ"`
  - หากพบ → สร้างบัญชีและเชื่อม `student_id` (Primary Key) ทันที
- **Dashboard** แสดงข้อมูลนักศึกษา + 4 Cards (หลักสูตร, GPA, ความก้าวหน้า %, กลุ่มเรียน) + Progress Bar
- **ประวัตินักศึกษา** แสดงข้อมูลครบทุกฟิลด์

### 🛠️ ฝั่งผู้ดูแลระบบ (Admin)
- **Login แยก** จากนักศึกษา
- **Dashboard** สรุปจำนวนนักศึกษา / หลักสูตร / GPA เฉลี่ย / ผู้เรียนจบ + กราฟ 4 แบบ
- **จัดการนักศึกษา** — เพิ่ม / แก้ไข / ลบ / ค้นหา / เรียงลำดับ / กรอง / ดูรายละเอียด
- **Import Excel (.xlsx)** นักศึกษาจำนวนมาก
- **จัดการหลักสูตร** — CRUD
- **รายงาน** — ตารางภาพรวม + Export CSV

---

## 📂 โครงสร้างโปรเจกต์

```
00000/
├── backend/                         # Node.js + Express API
│   ├── server.js                    # Entry point
│   ├── package.json
│   ├── .env                         # ตั้งค่า DB / JWT (สร้างเองหรือใช้ .env.example)
│   └── src/
│       ├── app.js                   # Express app + routes
│       ├── config/
│       │   ├── db.js                # MySQL connection pool
│       │   └── seed.js              # Seed data (npm run seed)
│       ├── controllers/
│       │   ├── authController.js
│       │   ├── studentController.js
│       │   ├── curriculumController.js
│       │   ├── adminController.js
│       │   └── importController.js
│       ├── routes/
│       │   ├── authRoutes.js
│       │   ├── studentRoutes.js
│       │   ├── curriculumRoutes.js
│       │   ├── adminRoutes.js
│       │   └── importRoutes.js
│       ├── middleware/
│       │   ├── auth.js              # JWT protect + adminOnly
│       │   └── upload.js            # multer (Excel upload)
│       ├── utils/jwt.js
│       └── database/schema.sql      # ไฟล์ SQL สร้างฐานข้อมูล
│
└── frontend/                        # React + Vite + Tailwind
    ├── index.html
    ├── package.json
    ├── vite.config.js               # proxy /api -> http://localhost:5000
    ├── tailwind.config.js
    ├── postcss.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx                  # Routes + Guards
        ├── index.css                # Tailwind + component classes
        ├── api/
        │   ├── client.js            # axios instance + interceptors
        │   └── index.js             # API definitions
        ├── context/AuthContext.jsx  # Auth state (login/register/logout)
        ├── components/
        │   ├── layout/
        │   │   ├── Sidebar.jsx
        │   │   └── Navbar.jsx
        │   ├── layouts/
        │   │   ├── StudentLayout.jsx
        │   │   └── AdminLayout.jsx
        │   ├── ui/
        │   │   ├── Icons.jsx
        │   │   ├── Alert.jsx
        │   │   ├── Modal.jsx
        │   │   ├── ProgressBar.jsx
        │   │   └── StatCard.jsx
        │   └── admin/StudentForm.jsx
        └── pages/
            ├── student/
            │   ├── StudentLogin.jsx
            │   ├── StudentRegister.jsx
            │   ├── StudentDashboard.jsx
            │   └── StudentProfile.jsx
            └── admin/
                ├── AdminLogin.jsx
                ├── AdminDashboard.jsx
                ├── ManageStudents.jsx
                ├── ManageCurriculums.jsx
                └── AdminReports.jsx
```

---

## 🚀 วิธีติดตั้งและรัน

### 1) เตรียมฐานข้อมูล MySQL
ติดตั้ง MySQL (XAMPP / Laragon / MySQL Workbench ฯลฯ) แล้วเปิดใช้งาน

### 2) ตั้งค่า Backend
```bash
cd backend

# ติดตั้ง dependencies
npm install

# แก้ไขไฟล์ .env ให้ตรงกับ MySQL ของคุณ
#   DB_HOST=localhost
#   DB_USER=root
#   DB_PASSWORD=
#   DB_NAME=student_management

# สร้างฐานข้อมูล + Seed Data (สร้างตาราง, เพิ่มข้อมูลตัวอย่าง, สร้างบัญชี admin)
npm run seed

# รัน backend (port 5000)
npm run dev
```

### 3) ตั้งค่า Frontend (เปิด terminal ใหม่)
```bash
cd frontend

# ติดตั้ง dependencies
npm install

# รัน frontend (port 5173)
npm run dev
```

เปิดเบราว์เซอร์ที่ **http://localhost:5173**

---

## 🔑 บัญชีทดสอบ

| บทบาท | URL | รหัสผู้ใช้ | รหัสผ่าน |
|------|-----|----------|---------|
| **Admin** | http://localhost:5173/admin/login | `admin` | `admin123` |
| **Student** | http://localhost:5173/login | (สมัครเอง — ใช้รหัสนักศึกษาที่ seed ไว้) | — |

> รหัสนักศึกษาตัวอย่างที่ seed ไว้ เช่น `64010001`, `64010002`, ... `64030004`
> นักศึกษาต้อง **สมัครสมาชิกก่อน** ถึงจะ login ได้ (ระบบจะตรวจสอบกับฐานข้อมูลที่ admin เพิ่มไว้)

---

## 📥 รูปแบบไฟล์ Excel สำหรับ Import

ไฟล์ `.xlsx` โดยแถวแรกเป็นหัวคอลัมน์ (รองรับทั้งชื่อ EN และ TH):

| student_id | first_name | last_name | major | class_group | curriculum_name | gpa | progress |
|------------|-----------|-----------|-------|-------------|-----------------|-----|----------|
| 64010001 | สมชาย | ใจดี | วิศวกรรมคอมพิวเตอร์ | กลุ่ม 1 | วิศว... | 3.45 | 78 |

รองรับชื่อ TH ด้วย: `รหัสนักศึกษา, ชื่อ, นามสกุล, สาขา, กลุ่มเรียน, หลักสูตร, GPA, ความก้าวหน้า`

---

## 🔌 REST API

| Method | Endpoint | คำอธิบาย | Auth |
|--------|----------|----------|------|
| POST | `/api/auth/login` | เข้าสู่ระบบ | — |
| POST | `/api/auth/register` | สมัครสมาชิก (ตรวจสอบ student_id) | — |
| GET | `/api/auth/me` | ข้อมูลผู้ใช้ปัจจุบัน | token |
| GET | `/api/students/me` | ประวัตินักศึกษา (ตัวเอง) | student |
| GET | `/api/students/dashboard` | Dashboard นักศึกษา | student |
| GET | `/api/students` | รายการนักศึกษา (search/filter/sort) | admin |
| GET | `/api/students/:id` | รายละเอียดนักศึกษา | admin |
| POST | `/api/students` | เพิ่มนักศึกษา | admin |
| PUT | `/api/students/:id` | แก้ไขนักศึกษา | admin |
| DELETE | `/api/students/:id` | ลบนักศึกษา | admin |
| GET | `/api/curriculums` | รายการหลักสูตร | token |
| POST | `/api/curriculums` | เพิ่มหลักสูตร | admin |
| PUT | `/api/curriculums/:id` | แก้ไขหลักสูตร | admin |
| DELETE | `/api/curriculums/:id` | ลบหลักสูตร | admin |
| GET | `/api/admin/dashboard` | สรุปข้อมูล Admin | admin |
| GET | `/api/admin/dashboard/charts` | ข้อมูลกราฟ | admin |
| POST | `/api/import/students` | Import Excel | admin |

---

## 🎨 UI Design
- **Tailwind CSS** — โทนสี น้ำเงิน / ขาว / เทาอ่อน
- Responsive ทุกอุปกรณ์ (mobile drawer sidebar)
- Components: Sidebar, Navbar, Dashboard Cards, Data Table, Charts (Recharts), Progress Bar, Modal

---

## 🛠️ เทคโนโลยีที่ใช้
- **Frontend:** React 18, React Router 6, Tailwind CSS 3, Recharts, Axios, Vite
- **Backend:** Node.js, Express.js, MySQL2, JWT, bcryptjs, multer, xlsx
- **Database:** MySQL

---

## 📌 หมายเหตุ
- หากเปลี่ยน port backend อย่าลืมแก้ `proxy` ใน `frontend/vite.config.js`
- ไฟล์ `.env` ไม่ถูก commit (มี `.env.example` ให้อ้างอิง)
- Seed script จะ **drop database เดิม** และสร้างใหม่ทุกครั้ง ระวังข้อมูลหาย
