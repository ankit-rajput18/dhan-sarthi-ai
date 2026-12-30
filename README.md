# 💰 DhanSarthi AI - Hackathon Edition

## 👥 Team Information

**Team Name:** Vibe Coder's 
**Project Name:** DhanSarthi AI  
**Team Members:** Ankit Rajput, Mohit Patil, Vaibhav Sonay, Yash Patil

## 🎯 Project Overview

**DhanSarthi AI** is your intelligent personal finance companion that simplifies money management for young professionals. Our platform combines traditional financial tracking with cutting-edge AI to provide personalized insights, automate financial tasks, and empower users to make smarter financial decisions.

In a world where financial literacy is crucial yet often overlooked, DhanSarthi bridges the gap between complex financial concepts and everyday users through an intuitive interface and an AI-powered mentor.

## ✨ Key Features

### 🤖 AI Money Mentor
Chat with our Gemini-powered AI mentor to get personalized financial advice, explanations of complex concepts, and actionable insights based on your financial data.

### 📊 Smart Financial Dashboard
Get a comprehensive overview of your financial health with real-time data visualization, spending patterns, and predictive analytics.

### 🏦 Intelligent Loan Analyzer
Track EMIs, calculate optimal repayment strategies, and receive alerts for upcoming payments to avoid late fees.

### 💡 Personalized Tax Guidance
Receive customized tax-saving recommendations based on your income bracket and financial profile, helping you maximize savings legally.

### 🎯 Goal-Based Savings Planner
Set financial goals, track progress, and receive smart allocation suggestions to achieve targets faster.

### 📅 Expense Calendar & Tracking
Log daily expenses with an intuitive calendar interface and gain insights into spending habits through categorized analytics.

### 🔔 Smart Notifications
Proactive alerts for unusual spending, upcoming payments, goal milestones, and tax-saving opportunities.

### 🧠 Adaptive Financial Memory
Our system learns your financial patterns, remembers your goals, and provides increasingly relevant insights over time.

## 🛠️ Tech Stack

## Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![ShadcnUI](https://img.shields.io/badge/ShadcnUI-000000?style=for-the-badge&logo=shadcnui&logoColor=white)

## Backend
![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![ExpressJS](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)

## AI/ML
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E7CC3?style=for-the-badge&logo=googlegemini&logoColor=white)

## DevOps & Tools
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-4F6FEB?style=for-the-badge&logo=render&logoColor=white)
![NPM](https://img.shields.io/badge/NPM-CB3837?style=for-the-badge&logo=npm&logoColor=white)

## 🔗 Links

- **Live Demo:** [DhanSarthi AI Live Preview](https://dhan-sarthi-ai.vercel.app/)
- **Presentation Deck:** [DhanSarthi AI Pitch Deck](https://drive.google.com/drive/folders/1vNe1fSwk-7ZfDA9mh6739TGtwu0_Gcok?usp=drive_link)

## 🏗️ Architecture

```
DhanSarthi AI/
├── src/                    # Frontend React application
│   ├── components/         # Reusable UI components
│   ├── pages/              # Application pages
│   ├── contexts/           # React context providers
│   ├── hooks/              # Custom React hooks
│   └── services/           # API service layer
├── backend/                # Node.js backend
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API endpoints
│   ├── services/           # Business logic
│   ├── middleware/         # Authentication & validation
│   └── server.js           # Main server entry point
└── public/                 # Static assets
```

## 🚀 Local Development Setup

### Prerequisites

- Node.js and npm
- MongoDB running locally, or a MongoDB connection string
- A Gemini API key for AI features

### Configure environment variables

Copy the example files to the local environment files. From the project root, run in PowerShell:

```powershell
Copy-Item .env.example .env
Copy-Item backend\.env.example backend\.env
```

The root `.env` configures the frontend API URL. `backend/.env` configures the API, MongoDB connection, JWT signing secret, and Gemini integration. Replace the placeholder `JWT_SECRET` with a long, random value and `GEMINI_API_KEY` with your own key. Do not put secrets in the frontend `.env`; Vite variables prefixed with `VITE_` are included in the client bundle.

### Install and run

Install dependencies from the project root and backend:

```powershell
npm install
Set-Location backend
npm install
```

Start the backend in one terminal:

```powershell
npm run dev
```

Start the frontend in a second terminal from the project root:

```powershell
npm run dev
```

The frontend runs at `http://localhost:8080` and the backend API at `http://localhost:5001/api`. Keep `.env` files private; only commit the `.env.example` templates.

## 🌟 Why DhanSarthi?

Financial stress affects millions of young professionals who lack proper guidance. Traditional banking apps offer data but not insights. DhanSarthi transforms raw financial data into actionable intelligence through:

1. **Personalization:** Every insight is tailored to your unique financial situation
2. **Accessibility:** Complex financial concepts explained in simple terms
3. **Proactivity:** Anticipates financial challenges before they become problems
4. **Integration:** Seamlessly connects all aspects of personal finance

## 🏆 Hackathon Achievements

This project was developed as part of a hackathon with the following accomplishments:
- Integrated Google Gemini AI for personalized financial advice
- Implemented a complete financial tracking ecosystem in under 24 hours
- Created an intuitive UI/UX focused on accessibility and ease of use

---

<div align="center">
  
**Built with ❤️ by Team Zenith | Empowering Financial Futures**

</div>
</parameter_content>
