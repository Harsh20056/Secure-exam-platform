# 🛡️ SAMADHAN X: Secure Online Examination Platform

> 🏆 **Top 100 teams across India**, selected for Round 2 of [FAR AWAY 2026](https://faraway.zuup.dev/), India's international youth hackathon, organised by Zuup

An online exam platform with AI proctoring, live invigilator alerts and a secure desktop browser.

### [🚀 View the live site](https://zup-examination.vercel.app)

> The live site currently runs without its backend, so face verification, invigilator alerts and paper broadcast only work when you [run it locally](#-run-it-locally).

---

## 💡 The idea

Online exams are easy to cheat in and hard to supervise. SAMADHAN X checks who is taking the exam, watches for suspicious behaviour while it runs, and tells the invigilator straight away.

It has three parts that work together:

| Part | What it does |
| :--- | :--- |
| **Web app** | Student exam, invigilator dashboard and admin panel |
| **Backend** | Holds exam data and sends live updates with Socket.IO |
| **Secure browser** | Electron desktop app that locks the screen during an exam |

## 🔑 Demo accounts

Use the quick-login buttons on the login page, or sign in with:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Student** | `student@demo.com` | `Password@123` |
| **Invigilator** | `invigilator@demo.com` | `Password@123` |
| **Admin** | `admin@demo.com` | `Password@123` |

## ✨ Features

### Before the exam
- **Face verification** compares the student with a reference photo taken by the invigilator (face-api.js)
- **Multiple display check** in browsers that support it
- **360° room scan** step, where the student shows their surroundings on camera

### During the exam
- **Object check** unlocks the exam once the student shows an item such as a notebook on camera
- **Attention tracking** detects when a student looks away, turns their head or leaves the frame (MediaPipe). The first time is a warning and the second ends the exam.
- **Multiple face detection** ends the exam if someone else appears on camera
- **Full-screen enforcement** ends the exam if the student leaves full screen
- **Live alerts** send each of these incidents to the invigilator

### For invigilators
- Live student list with verification and completion status
- Reference face capture for each student
- Question paper broadcast to connected students as a PDF, with delivery tracking

### For students
- Exam dashboard with a sample 3D seat map (Three.js)
- Help chatbot with preset answers to common exam questions
- Light and dark themes

### Secure browser
- Full-screen kiosk mode that stays on top of other windows
- Detects copy, paste and Escape shortcuts, and switching to another window

## 🛠️ Tech stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Framer Motion |
| AI proctoring | face-api.js, MediaPipe Tasks Vision |
| 3D | Three.js |
| Login and roles | Firebase Authentication, Firestore |
| Backend | Node.js, Express 5, Socket.IO |
| Secure browser | Electron, electron-builder |

## 📁 Project structure

```
└── Project/
    ├── Website/
    │   ├── frontend/     React web app
    │   └── backend/      Express and Socket.IO server
    └── browser/          Electron secure browser
```

## 🏁 Run it locally

You need Node.js 20.19+ or 22.12+, and a [Firebase](https://console.firebase.google.com) project.

### 1. Set up Firebase

1. Turn on **Email/Password** sign-in under Authentication.
2. Create a **Firestore** database.
3. Create accounts from the sign-up page. The app saves each user's chosen role in Firestore.

### 2. Start the backend

```bash
git clone https://github.com/Harsh20056/Secure-exam-platform.git
cd Secure-exam-platform/Project/Website/backend
npm install
npm run dev
```

It runs on `http://localhost:5000`. To use another port, set `PORT` in a `.env` file.

### 3. Start the web app

In a new terminal, from the main project folder:

```bash
cd Project/Website/frontend
npm install
```

Copy `.env.example` to `.env`, then fill in your Firebase values and set `VITE_BACKEND_URL=http://localhost:5000`.

```bash
npm run dev
```

Open `http://localhost:5173`. Before a student can pass face verification, an invigilator needs to add them and capture their reference photo.

### 4. Start the secure browser (optional)

In a new terminal, from the main project folder:

```bash
cd Project/browser
npm install
npm start
```

> **Note:** the secure browser sends its alerts to port `3000`, but the backend uses `5000` by default. Change the address in `Project/browser/main.js` to match your backend.

To build a Windows installer, run `npm run dist`.

## 🔌 Main API endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/students` | List students |
| `POST` | `/api/students` | Add a student |
| `PUT` | `/api/students/:id` | Update a student |
| `POST` | `/api/cheat` | Report an incident |
| `POST` | `/api/publish-exam-paper` | Send the question paper to students |
| `POST` | `/api/submit-exam` | Submit an exam |

## 📌 Current limitations

This is a hackathon prototype, not ready for real exams:

- Exam data is kept in memory, so it resets when the backend restarts.
- The backend API does not check who is calling it yet.
- Users choose their own role when they sign in, so roles are not a real security barrier.
- Parts of the admin panel use sample data.
- The room scan is a guided step. It is not analysed automatically.

## 👥 Team

Built as a team project for FAR AWAY 2026. See everyone who [contributed](https://github.com/Harsh20056/Secure-exam-platform/graphs/contributors).

## 📄 License

All rights reserved by the respective authors.
