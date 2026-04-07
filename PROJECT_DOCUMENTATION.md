# 🎓 EduTrack Pro: Educational Management System

EduTrack Pro is a state-of-the-art Educational Management System (EMS) designed to streamline academic operations, including user management, student tracking, and attendance monitoring. It features a modern, responsive interface built with React 19 and a robust backend powered by Spring Boot.

---

## 🚀 Vision
To provide educational institutions with a seamless, efficient, and data-driven platform for managing students, faculty, and academic progress with a focus on visual excellence and user experience.

---

## 🛠️ Technical Stack

### **Frontend (EduInsight System)**
- **Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **State Management**: React Hooks & Local Storage
- **Routing**: React Router Dom v7
- **HTTP Client**: Axios

### **Backend (EduTrack Pro API)**
- **Framework**: [Spring Boot 2.5.6](https://spring.io/projects/spring-boot)
- **Language**: Java 17
- **Persistence**: Spring Data JPA (Hibernate)
- **Database**: MySQL 8.0
- **Build Tool**: Maven

---

## 🏗️ System Architecture

The application follows a classic **Client-Server Architecture**:

1.  **Frontend**: A Single Page Application (SPA) that communicates with the backend via RESTful APIs.
2.  **Backend**: A REST API following the Controller-Service-DAO pattern.
3.  **Database**: A relational database (MySQL) for persistent storage of users, students, subjects, and attendance records.

---

## 📂 Project Structure

### **Backend (Spring Boot)**
```text
src/main/java/com/tka/edutrack/api/
├── config/             # Configuration classes (CORS, etc.)
├── controller/         # REST Controllers (API Endpoints)
├── dao/                # Data Access Objects (Repositories)
├── entity/             # JPA Entities (Database Tables)
├── model/              # DTOs and Request/Response Models
└── service/            # Business Logic Layer
```

### **Frontend (React)**
```text
src/
├── pages/              # Main page components (Login, Dashboards)
├── components/         # Reusable UI components
├── assets/             # Images and styles
├── apiService.js       # Centralized API configuration (Axios)
└── App.jsx             # Routing and Protected Route logic
```

---

## 🔑 Key Features

### 1. **Authentication & Role-Based Access**
- Secure login system with role validation (Admin/Faculty).
- Protected routes to ensure users only access authorized sections.
- Profile management for viewing and updating user details.

### 2. **Admin Dashboard**
- **User Management**: Add, update, view, and delete users (Faculty/Admins).
- **Subject Management**: Manage the curriculum by adding and tracking subjects.
- **System Overview**: High-level metrics of the institution.

### 3. **Faculty Dashboard**
- **Student Management**: Add and manage student records within their purview.
- **Attendance System**: 
    - Mark attendance for specific subjects and dates.
    - Select multiple students and record their presence.
- **Course Materials**: Access and manage educational resources.

### 4. **Attendance Analytics**
- View detailed attendance history by subject, faculty, or date.
- Real-time calculations of student presence counts.

---

## 📡 API Reference

### **User Endpoints** (`/user`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/login-user` | Authenticates user and returns details. |
| `POST` | `/register-user` | Registers a new user. |
| `GET` | `/get-all-user` | Retrieves all users. |
| `GET` | `/get-user-by-username/{username}` | Gets specific user details. |
| `PUT` | `/update-user` | Updates user information. |
| `DELETE` | `/delete-user-by-username` | Removes a user by username. |

### **Student Endpoints** (`/student`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/add-student` | Creates a new student record. |
| `GET` | `/get-all-students` | Lists all students. |
| `PUT` | `/update-student` | Updates student details. |
| `DELETE` | `/delete-student/{id}` | Deletes student by ID. |

### **Attendance Endpoints** (`/attendance`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/take-attendance` | Records attendance for a group of students. |
| `GET` | `/get-all-attendance-records` | Retrieves all historical attendance logs. |
| `GET` | `/get-attendance/{faculty}/{subjectId}/{date}` | Filters attendance by specific criteria. |

---

## 🛠️ Setup & Installation

### **Prerequisites**
- Java 17+
- MySQL Server 8.0+
- Node.js & npm

### **Backend Setup**
1.  **Database**: Create a MySQL schema named `aa_ui_attendence418`.
2.  **Configuration**: Update `src/main/resources/application.properties` with your database credentials.
    ```properties
    spring.datasource.url=jdbc:mysql://localhost:3306/aa_ui_attendence418
    spring.datasource.username=your_username
    spring.datasource.password=your_password
    ```
3.  **Run**: Execute `./mvnw spring-boot:run` from the root directory.

### **Frontend Setup**
1.  **Navigate**: `cd "EduInsight System"`
2.  **Install**: `npm install`
3.  **Run**: `npm run dev`
4.  **Access**: Open `http://localhost:5173` in your browser.

---

## ✨ Design Aesthetics
EduTrack Pro leverages **Tailwind CSS 4** for a clean, professional look and **Framer Motion** for smooth transitions between dashboards. The UI uses a soft color palette (Slate/Indigo) and glassmorphism elements to provide a premium feel.

---

## 📄 License
This project is proprietary and developed for educational management purposes.

---
*Created by Antigravity AI for the EduTrack Pro Project.*
