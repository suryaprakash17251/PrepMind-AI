# 🧠 PrepMind AI — Backend

AI-powered interview intelligence backend built with **Express 5**, **MongoDB**, **Google Gemini AI**, and **Puppeteer**.

## Prerequisites

- [Node.js](https://nodejs.org/) `>= 18.x`
- [MongoDB](https://www.mongodb.com/) — local instance or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- A **Google Gemini API Key** — [Google AI Studio](https://aistudio.google.com/)

## Installation

```bash
npm install
```

## Environment Variables

Create a `.env` file in this directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/prepmind_ai
JWT_SECRET=your_super_secret_jwt_key_here
GOOGLE_GENAI_API_KEY=your_google_genai_api_key_here
```

## Usage

```bash
# Development (with nodemon)
npm run dev

# Server starts on http://localhost:5000
```

## API Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register a new user |
| `POST` | `/api/auth/login` | Public | Login and receive auth cookie |
| `GET` | `/api/auth/logout` | Public | Logout (clears cookie, blacklists token) |
| `GET` | `/api/auth/get-me` | 🔒 Private | Get the currently authenticated user |
| `POST` | `/api/interview` | 🔒 Private | Generate a new interview report |
| `GET` | `/api/interview` | 🔒 Private | Get all reports for the logged-in user |
| `GET` | `/api/interview/:interviewId` | 🔒 Private | Get a specific report by ID |
| `POST` | `/api/interview/resume/pdf/:interviewReportId` | 🔒 Private | Generate & download AI-polished resume PDF |
