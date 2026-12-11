# 🎙️ Intervue.AI — AI-Powered Voice & Video Interview System

<div align="center">

![Node.js](https://img.shields.io/badge/Backend-Node.js%20%2F%20Express-green?style=for-the-badge&logo=node.js)
![React](https://img.shields.io/badge/Frontend-React%20%2F%20Vite-blue?style=for-the-badge&logo=react)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-brightgreen?style=for-the-badge&logo=mongodb)
![Gemini AI](https://img.shields.io/badge/AI-Google%20Gemini-orange?style=for-the-badge&logo=google)
![TailwindCSS](https://img.shields.io/badge/Styling-TailwindCSS-blueviolet?style=for-the-badge&logo=tailwindcss)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

**Intervue.AI** is an advanced, production-grade AI-powered mock interview and career preparation platform. It simulates real-world technical and behavioral interviews using generative AI voice interactions, real-time resume parsing, and granular performance scoring.

</div>

---

## 🌟 Key Features

- **🤖 AI Voice & Text Interviews**: Conduct live conversational mock interviews with Google Gemini AI, complete with speech synthesis and real-time STT (Speech-to-Text).
- **📄 Smart Resume Parser**: Upload PDF resumes to automatically extract skills, experience, and education to tailor interview questions dynamically.
- **📊 Comprehensive Analytics & Scoring**: Receive detailed feedback, breakdown scores (Communication, Technical Accuracy, Confidence), and actionable tips.
- **🔐 Secure Authentication**: Full authentication suite supporting Email/Password (bcrypt + JWT), Google OAuth, and GitHub OAuth.
- **📈 Interview History & Tracking**: Review past interview transcripts, audio recordings, and performance trends over time.
- **⚙️ Customizable Settings**: Tailor interview difficulty, persona, focus areas (Frontend, Backend, System Design, HR), and speech settings.

---

## 🏗️ Project Architecture & Tech Stack

### **Frontend**
- **Framework**: React 19 with Vite (Lightning-fast bundling & HMR)
- **Styling**: TailwindCSS & Framer Motion (Smooth animations & responsive modern UI)
- **Routing**: React Router DOM v7
- **Icons**: Lucide React

### **Backend**
- **Runtime**: Node.js & Express.js
- **Database**: MongoDB with Mongoose ODM
- **AI Integration**: `@google/generative-ai` (Gemini API) & Groq API
- **Security & Middleware**: Helmet, Express Rate Limit, CORS, JSON Web Tokens (JWT), Bcrypt.js
- **File Processing**: Multer & PDF-Parse for resume uploads

---

## 📁 Folder Structure

```text
Intervue.AI/
├── backend/
│   ├── controllers/      # Route controllers (Auth, Interview, Resume, Settings)
│   ├── middleware/       # Authentication & validation middlewares
│   ├── models/           # Mongoose schemas (User, Interview, Resume)
│   ├── routes/           # Express API route endpoints
│   ├── uploads/          # Local storage for resume PDFs and recordings
│   ├── utils/            # Helper utilities (AI prompts, parsers)
│   ├── .env.example      # Environment variables template
│   ├── server.js         # Entry point for Express server
│   └── package.json      # Backend dependencies & scripts
│
├── frontend/
│   ├── public/           # Static assets
│   ├── src/
│   │   ├── assets/       # Images and icons
│   │   ├── components/   # Reusable UI components (Navbar, VoiceAssistant, etc.)
│   │   ├── context/      # React context providers (Auth, Theme)
│   │   ├── pages/        # Main views (Dashboard, InterviewRoom, Result, Settings)
│   │   ├── services/     # API client service wrappers
│   │   ├── utils/        # Frontend helper utilities
│   │   ├── App.jsx       # Root React component
│   │   └── main.jsx      # React entry point
│   ├── index.html        # HTML template
│   ├── vite.config.js    # Vite configuration
│   └── package.json      # Frontend dependencies & scripts
│
├── .gitignore            # Global git ignore rules
└── README.md             # Project documentation
```

---

## 🚀 Getting Started & Installation

### **Prerequisites**
Ensure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [MongoDB](https://www.mongodb.com/) (Running locally or a MongoDB Atlas connection string)

### **1. Clone the Repository**
```bash
git clone https://github.com/rishab0003/Intervue.AI.git
cd Intervue.AI
```

### **2. Backend Setup**
Navigate to the backend folder, install dependencies, and configure environment variables:
```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory (you can copy `.env.example`):
```env
PORT=5055
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/ai_interview_db
JWT_SECRET=your_super_secret_jwt_key
FRONTEND_URL=http://localhost:5173
GEMINI_API_KEY=your_google_gemini_api_key
```

### **3. Frontend Setup**
Navigate to the frontend folder and install dependencies:
```bash
cd ../frontend
npm install
```

---

## 🏃‍♂️ How to Run the Application

You need to run both the backend server and the frontend development server concurrently.

### **Run Backend:**
```bash
cd backend
npm run dev
```
*The backend server will start at `http://localhost:5055`.*

### **Run Frontend:**
Open a separate terminal window and run:
```bash
cd frontend
npm run dev
```
*The frontend development server will start at `http://localhost:5173` (or the URL specified by Vite).*

---

## 🔑 AI Model & API Integration

Intervue.AI integrates with **Google Gemini AI** (`@google/generative-ai`) to generate tailored interview questions in real-time, evaluate user responses, and provide structured feedback reports. 

1. Get your free API key from [Google AI Studio](https://aistudio.google.com/).
2. Add the key to `backend/.env` as `GEMINI_API_KEY`.

---

## 📸 Screenshots

*(Add screenshots of your Dashboard, Interview Room, and Performance Report here)*

| Dashboard Overview | AI Interview Voice Room |
| :---: | :---: |
| *[Screenshot Placeholder]* | *[Screenshot Placeholder]* |

| Resume Analysis & Feedback | Settings & Customization |
| :---: | :---: |
| *[Screenshot Placeholder]* | *[Screenshot Placeholder]* |

---

## 🔮 Future Improvements

- [ ] WebRTC live video streaming support for real-time body language and eye-contact analysis.
- [ ] Integration with advanced Speech-to-Text (Whisper API) for enhanced voice recognition accuracy.
- [ ] Leaderboard & Peer Mock Interview matching system.
- [ ] Multi-language interview support (Spanish, French, German, Mandarin).

---

## 🛡️ License

This project is open-source and available under the [MIT License](LICENSE).

---
🤖 Generated with [Claude Code](https://claude.com/claude-code)
