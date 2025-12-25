# 🚜 HeavyOps

**Heavy Machine Operations & Performance Tracking System**

HeavyOps is a web-based system designed to manage and monitor heavy machines (such as JCBs, excavators, and similar equipment) that are paid based on working hours. The system provides a centralized platform for machine owners and operators to track jobs, daily working hours, earnings, and expenses with transparency and accuracy.

This project is built using the **MERN stack** and focuses on solving a real-world operational problem while demonstrating full-stack development skills.

---

## 📌 Problem Statement

In many construction and machinery-based industries, machine owners rely on manual records, phone calls, or messaging apps to track:

- Machine working hours
- Job-wise earnings
- Repair and maintenance costs
- Weekly or monthly performance

This often leads to:

- ❌ Inaccurate data
- ❌ Lack of transparency
- ❌ Disputes between owners and operators
- ❌ No proper historical performance analysis

---

## 💡 Solution – HeavyOps

HeavyOps provides a secure, role-based system where:

- **Owners** can manage machines and monitor performance
- **Operators** can log daily work records and manage jobs
- All data is structured, searchable, and available in one place

The system is designed to be simple for the initial version while remaining scalable for future enhancements.

---

## 👥 User Roles

### 👤 Owner

- Register and log in securely
- Add and manage multiple machines
- Assign one operator per machine
- View machine-wise dashboards
- Analyze:
  - Working hours
  - Earnings
  - Repair costs
  - Job history
- Filter data by date, machine, and job status

### 👷 Operator

- Register and log in securely
- Access assigned machine
- Create new jobs
- Add daily work records:
  - Working hours
  - Earnings
  - Repair or maintenance costs
- Complete jobs and start new ones

---

## ⚙️ Core Features

- ✅ Role-based authentication (Owner / Operator)
- ✅ One-to-one machine–operator assignment
- ✅ Job-based work tracking
- ✅ Daily work record logging
- ✅ Owner dashboards with summaries
- ✅ Secure REST APIs
- ✅ Clean and scalable architecture

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Tailwind CSS
- Recharts / Chart.js (for analytics)
- Axios

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Bcrypt

---

## 🧱 System Architecture (High Level)
```
Owner ─┐
       ├── Web App (React)
Operator┘
            ↓
        REST API (Express)
            ↓
        MongoDB Database
```

---

## 🗂️ Data Models (Simplified)

- **User** – Owner or Operator accounts
- **Machine** – Heavy machines owned by owners
- **Job** – Work assignments for machines
- **WorkRecord** – Daily logs of hours, earnings, and costs

---

## 🚀 Getting Started (Local Setup)

### Prerequisites

- Node.js
- MongoDB
- Git

### Clone Repository
```bash
git clone https://github.com/your-username/heavyops.git
cd heavyops
```

### Backend Setup
```bash
cd server
npm install
npm run dev
```

### Frontend Setup
```bash
cd client
npm install
npm start
```

---

## 🔐 Security Considerations

- 🔒 Password hashing using bcrypt
- 🔒 JWT-based authentication
- 🔒 Role-based access control
- 🔒 Operators can only access their assigned machine data

---

## 📈 Future Enhancements

- [ ] Payment tracking and settlements
- [ ] Mobile-friendly UI / mobile app
- [ ] Job approval workflows
- [ ] Edit-locking for completed records
- [ ] File uploads for repair receipts
- [ ] GPS-based work validation
- [ ] Multi-operator shift support

---

## 🎯 Purpose of This Project

HeavyOps is built as:

- A **real-world full-stack project**
- A **learning platform** for MERN stack
- A **portfolio project** for software engineering internships

It demonstrates system design, backend security, frontend architecture, and practical problem-solving.

---

## 📄 License

This project is currently under development. Licensing will be added in future versions.

---

## 👨‍💻 Author

**Janith Shan**  
Software Engineering Undergraduate  
Sri Lanka 🇱🇰

---



---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you!

---

## 📧 Contact

For any inquiries, please reach out via [GitHub](https://github.com/your-username).
