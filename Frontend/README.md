# 🧠 HireMind AI — Frontend

AI-powered interview intelligence frontend built with **React 19**, **Vite 8**, **React Router 7**, and **SCSS**.

## Prerequisites

- [Node.js](https://nodejs.org/) `>= 18.x`
- Backend server running on `http://localhost:5000`

## Installation

```bash
npm install
```

## Usage

```bash
# Development server (HMR enabled)
npm run dev
# App starts on http://localhost:5173

# Production build
npm run build

# Preview production build
npm run preview
```

## Routes

| Route | Component | Access | Description |
|---|---|---|---|
| `/login` | `Login.jsx` | Public | User authentication page |
| `/register` | `Register.jsx` | Public | New account creation page |
| `/` | `Home.jsx` | 🔒 Protected | Dashboard with report history & new report form |
| `/interview/:interviewId` | `interview.jsx` | 🔒 Protected | Full interview report details view |

## Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| **React** | 19.x | UI component library |
| **Vite** | 8.x | Build tool & dev server |
| **React Router** | 7.x | Client-side routing |
| **Axios** | 1.x | HTTP client for API requests |
| **SASS / SCSS** | 1.x | Modular, maintainable styling |
