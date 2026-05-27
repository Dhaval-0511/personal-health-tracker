<div align="center">

<img src="https://img.shields.io/badge/HealthTrack-Personal%20Health%20Platform-teal?style=for-the-badge&logo=heart&logoColor=white" alt="HealthTrack" />

# 🏥 HealthTrack — Personal Health Tracker

**A comprehensive, full-stack personal health management platform built for patients, doctors, and administrators.**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Express](https://img.shields.io/badge/Express-4.x-000000?style=flat-square&logo=express)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=flat-square&logo=sqlite)](https://www.sqlite.org/)
[![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Socket.io](https://img.shields.io/badge/Socket.io-4.x-010101?style=flat-square&logo=socket.io)](https://socket.io/)

</div>

---

## 🌟 Overview

**HealthTrack** is a full-stack personal health tracking application that helps users take control of their wellness journey. It combines activity tracking, nutrition logging, sleep analysis, vital signs monitoring, and AI-powered health insights — all in one beautifully designed platform.

The platform supports **three distinct roles** — Patients, Doctors, and Administrators — each with their own tailored dashboard and feature set.

---

## ✨ Features

### 👤 Patient Features

| Feature | Description |
|---------|-------------|
| 🏃 **Activity Tracking** | Log workouts, steps, distance, flights climbed, standing hours, and calories burned with full weekly analytics |
| 🍎 **Nutrition Management** | Track meals by meal type (breakfast, lunch, dinner, snacks), macronutrients (protein, carbs, fats), and total calorie intake |
| 💧 **Water Intake** | Log daily water consumption in ml with quick-add buttons and progress tracking |
| 😴 **Sleep Analysis** | Record sleep duration and quality scores with 7-day trend charts and nightly insights |
| ❤️ **Vital Signs Monitoring** | Track blood pressure, heart rate, SpO₂, blood glucose, body temperature, and BMI |
| 🎯 **Goal Setting** | Create personal health goals with target values, progress bars, and milestone tracking |
| 🤖 **AI Health Insights** | Get personalized recommendations based on real-time health data — categorized as critical alerts, recommendations, and positive notes |
| 📅 **Appointment Management** | Book, view, and manage appointments with connected doctors |
| 📋 **Medical Reports** | Upload, view, and manage medical documents and lab reports |
| 🩺 **Doctor Search & Connect** | Find doctors by specialization and send connection requests |
| 💬 **Real-time Chat** | Communicate with connected doctors via real-time Socket.io powered messaging |
| 🔔 **Notifications** | Receive real-time health alerts and appointment reminders |
| ⚙️ **Profile Settings** | Manage personal health profile including height, weight, and medical history |

### 🩺 Doctor Features

| Feature | Description |
|---------|-------------|
| 📊 **Doctor Dashboard** | Overview of all connected patients with key health metrics at a glance |
| 👥 **Patient Management** | View detailed patient health history, vitals, and recent activity |
| 📝 **Clinical Reports** | Generate and download patient health reports for clinical use |
| 🔗 **Connection Requests** | Accept or decline patient connection requests |
| 📅 **Appointment Calendar** | Manage scheduled appointments across all patients |
| 💬 **Patient Chat** | Real-time messaging with connected patients |

### 🛡️ Admin Features

| Feature | Description |
|---------|-------------|
| 🏠 **Admin Dashboard** | Platform-wide analytics with charts for activities, user growth, and top doctors |
| 👥 **User Management** | View, search, filter, ban/unban all registered users |
| 🩺 **Doctor Approvals** | Review and approve or reject doctor registration requests |
| 🔧 **Feature Toggles** | Enable or disable platform features dynamically |
| 📊 **System Statistics** | Detailed platform-wide metrics — appointments, medical reports, connections |
| 📢 **Content Management** | Manage platform announcements and health tips |

---

## 🏗️ Architecture

```
healthtrack/
├── client/                    # React + Vite Frontend
│   ├── src/
│   │   ├── components/        # Reusable UI components (Sidebar, Cards, Charts)
│   │   ├── pages/             # 28 route-level page components
│   │   │   ├── UserDashboard.tsx
│   │   │   ├── DoctorDashboard.tsx
│   │   │   ├── AdminDashboard.tsx
│   │   │   ├── VitalsPage.tsx
│   │   │   ├── NutritionPage.tsx
│   │   │   ├── SleepPage.tsx
│   │   │   ├── ActivityPage.tsx
│   │   │   ├── GoalsPage.tsx
│   │   │   ├── AISuggestionsPage.tsx
│   │   │   ├── AppointmentsPage.tsx
│   │   │   ├── MedicalReportsPage.tsx
│   │   │   └── ...more
│   │   ├── contexts/          # Auth context & global state
│   │   ├── hooks/             # Custom React hooks
│   │   ├── services/          # API service layer (Axios)
│   │   └── lib/               # Utility functions
│   └── package.json
│
├── server/                    # Express + Socket.io Backend
│   ├── src/
│   │   ├── routes/            # 16 REST API route modules
│   │   │   ├── auth.ts        # JWT authentication
│   │   │   ├── users.ts       # User profiles
│   │   │   ├── vitals.ts      # Vital signs
│   │   │   ├── activities.ts  # Activity tracking
│   │   │   ├── meals.ts       # Nutrition
│   │   │   ├── sleep.ts       # Sleep data
│   │   │   ├── goals.ts       # Health goals
│   │   │   ├── appointments.ts
│   │   │   ├── reports.ts     # Medical reports
│   │   │   ├── doctor.ts      # Doctor management
│   │   │   ├── admin.ts       # Admin controls
│   │   │   ├── ai.ts          # AI suggestions engine
│   │   │   ├── chat.ts        # Real-time messaging
│   │   │   ├── notifications.ts
│   │   │   └── dashboard.ts
│   │   ├── middleware/        # JWT auth middleware
│   │   └── db/               # SQLite migrations & seeding
│   └── package.json
│
└── package.json               # Root monorepo workspace
```

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|-----------|---------|
| **React 18** | UI framework with hooks and context |
| **TypeScript 5** | Type safety across the entire codebase |
| **Vite 7** | Lightning-fast build tool and dev server |
| **Tailwind CSS 3** | Utility-first styling |
| **shadcn/ui** | Accessible, composable UI component library |
| **Recharts** | Beautiful, responsive data visualization charts |
| **TanStack Query** | Server state management and data fetching |
| **React Router v6** | Client-side routing |
| **Socket.io Client** | Real-time WebSocket communication |
| **React Hook Form + Zod** | Form management and schema validation |
| **Axios** | HTTP client for API communication |
| **Lucide React** | Consistent icon library |
| **Sonner** | Toast notification system |

### Backend
| Technology | Purpose |
|-----------|---------|
| **Node.js + Express 4** | REST API server |
| **TypeScript 5** | Type-safe server code |
| **SQLite + sqlite3** | Lightweight embedded database |
| **Socket.io 4** | Real-time bidirectional communication |
| **JWT (jsonwebtoken)** | Stateless authentication |
| **bcryptjs** | Secure password hashing |
| **Multer** | File upload handling for medical reports |
| **Helmet** | HTTP security headers |
| **CORS** | Cross-origin resource sharing |
| **dotenv** | Environment configuration |

---

## 🔌 API Overview

The backend exposes a RESTful API at `http://localhost:3001/api`:

| Endpoint Group | Routes |
|---------------|--------|
| `/api/auth` | Register, Login, JWT refresh |
| `/api/users` | Profile CRUD, avatar upload |
| `/api/vitals` | BP, HR, SpO₂, glucose, BMI |
| `/api/activities` | Workout logs, step count |
| `/api/meals` | Meal entries, macros |
| `/api/water` | Daily water intake |
| `/api/sleep` | Sleep sessions, quality |
| `/api/goals` | Health goal CRUD |
| `/api/appointments` | Booking, status management |
| `/api/reports` | Medical report uploads |
| `/api/doctor` | Doctor search, connections |
| `/api/admin` | User/doctor management |
| `/api/ai` | AI health suggestion engine |
| `/api/chat` | Message history |
| `/api/notifications` | User notifications |
| `/api/dashboard` | Aggregated summary data |

---

## 🔐 Security

- **JWT-based authentication** with token validation on every protected route
- **bcrypt password hashing** with salt rounds
- **Helmet.js** HTTP security headers (XSS, CSRF, clickjacking protection)
- **CORS** configured to only allow the frontend origin
- **Role-based access control** — Patient / Doctor / Admin scoped endpoints
- **HIPAA-aligned** data handling practices
- **File upload validation** for medical report documents

---

## 📱 User Roles

```
                    ┌─────────────────────────────┐
                    │         HealthTrack          │
                    └─────────────┬───────────────┘
                                  │
           ┌──────────────────────┼──────────────────────┐
           │                      │                       │
    ┌──────▼──────┐       ┌───────▼──────┐       ┌───────▼──────┐
    │   Patient   │       │    Doctor    │       │    Admin     │
    │             │       │             │       │              │
    │ • Dashboard │       │ • Patients  │       │ • Users Mgmt │
    │ • Vitals    │       │ • Reports   │       │ • Dr Approve │
    │ • Nutrition │       │ • Chat      │       │ • Analytics  │
    │ • Activity  │◄─────►│ • Appts     │       │ • Features   │
    │ • Sleep     │       │ • Dashboard │       │ • System     │
    │ • Goals     │       └─────────────┘       └─────────────┘
    │ • AI Hints  │
    │ • Chat      │
    └─────────────┘
```

---

## 📊 Database Schema

The SQLite database includes the following core tables:

- `users` — all users with role, profile, and auth data
- `vitals` — blood pressure, heart rate, SpO₂, glucose, BMI records
- `activities` — workout sessions and activity logs
- `meals` — meal entries with macronutrients
- `water_logs` — daily water intake records
- `sleep_logs` — sleep sessions with quality scores
- `goals` — health goals with progress tracking
- `appointments` — doctor-patient appointment scheduling
- `doctor_connections` — many-to-many doctor-patient relationships
- `medical_reports` — uploaded report metadata
- `messages` — real-time chat history
- `notifications` — user notification queue

---

<div align="center">

**HealthTrack** — *Your Health, Your Data, Your Control*

Built with ❤️ using React, TypeScript & Express

</div>
