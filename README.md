# 📄✨ AI-Powered Resume Analyzer  
AI-driven resume analysis with ATS scoring, actionable insights, and job-aware optimization.

The **AI-Powered Resume Analyzer** is a modern web application designed to help job seekers improve their resumes using automated AI evaluation.  
It analyzes PDF resumes, calculates ATS (Applicant Tracking System) scores, and provides categorized, actionable suggestions — all through a clean, responsive UI.

Built with **React**, **TypeScript**, **Zustand**, and powered by **Puter.js** for authentication, file storage, and AI services.

---

## 🖼 Preview

<img width="1543" height="868" src="https://github.com/user-attachments/assets/637146d3-a68d-4516-9bcb-2074f34cdb5d" />

---

## 🚀 Features

### 🔍 AI Resume Evaluation  
Upload your resume and receive deep, structured analysis:
- ATS compatibility  
- Tone & clarity  
- Content completeness  
- Structure & formatting  
- Skill extraction & alignment  

<img width="943" height="792" src="https://github.com/user-attachments/assets/06078bd9-fe0c-49b0-abbc-9a300f0e6650" />

### 📊 ATS Score  
Instantly see how well your resume performs in automated recruitment systems.

<img width="1779" height="857" src="https://github.com/user-attachments/assets/ede0463f-1d8d-4227-86c1-9428815bbdff" />

### 💡 Actionable Tips  
Includes categorized improvement suggestions with explanations.

<img width="1885" height="806" src="https://github.com/user-attachments/assets/8cbcbcf4-7d87-4a2e-a7f9-d2d0b3efefdd" />

### 🎯 Job-Aware Feedback  
Provide your job description to receive role-specific optimization.

### 🔐 Secure Storage  
All files are managed securely using **Puter.js**.

### 👤 Authentication  
Sign in/out with Puter.js for personalized sessions.

### 📱 Fully Responsive  
Optimized for desktop, tablet, and mobile.

### 🗑 One-Click Data Wipe  
Easily delete all uploaded files and generated insights.

---

## 🛠 Tech Stack

### Frontend
- React 19  
- TypeScript  
- React Router 7 (SSR included)  
- Tailwind CSS + tw-animate-css  
- Zustand  
- Vite  

### AI & Backend Services
- Claude Sonnet 4 (AI model)  
- Puter.js (Auth, File Storage, AI, KV Store)  
- pdfjs-dist (PDF rendering)

---

## 📁 Project Structure

```

ai-resume-analyzer/
├── app/
│   ├── components/      # Reusable UI Components
│   ├── lib/             # Puter.js, PDF utils, helpers
│   ├── routes/          # Pages & views
│   ├── app.css          # Tailwind styles
│   └── root.tsx         # App root & error boundaries
├── constants/           # Static data + prompt templates
├── public/              # Images, icons, pdf worker
├── types/               # TypeScript interfaces & types
├── .react-router/       # Router build artifacts
├── vite.config.ts       # Vite config
├── package.json
└── README.md

````

---

## ⚡ Quick Start

### Prerequisites
- Node.js 20+  
- npm

### Installation

```sh
git clone https://github.com/yourusername/AI-Powered-Resume-Analyzer.git
cd ai-resume-analyzer
npm install
npm run dev
````

Visit:

```
http://localhost:5173
```

### Production Build

```sh
npm run build
npm run start
```

---

## 📝 Usage

1. **Sign In** with Puter.js
2. Go to **Upload Resume**
3. Upload your resume (PDF)
4. Optionally enter a job description
5. Click **Analyze**
6. Review:

   * ATS score
   * Detailed feedback
   * Resume preview
7. Clear your account data using **Wipe App Data**

---

## 📂 Resources

* Puter.js Docs → [https://puter.com/docs](https://puter.com/docs)
* React Router → [https://reactrouter.com/](https://reactrouter.com/)

---

## 🤝 Contributing

1. Fork the repo
2. Create a new branch

```sh
git checkout -b feature/your-feature
```

3. Commit your work
4. Push & open a Pull Request

---

## 🧾 License

Distributed under the **MIT License**.

```
