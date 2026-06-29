# 📈 Stockinger - AI-Powered Stock Market Platform

> An AI-powered stock market web application that enables users to explore real-time stock information, receive personalized investment insights, stay updated with daily market news, and manage their investment journey through a secure authentication system.

---

## 🌐 Live Demo

🔗 **Live Website:** https://stock-market-xi-ruddy.vercel.app

## 💻 GitHub Repository

🔗 **GitHub:** https://github.com/Shobha0703/Stock-market

---

# 📖 Overview

Stockinger is a modern full-stack stock market application built using **Next.js 15**, **Better Auth**, **MongoDB**, **Inngest**, **Gemini AI**, and **Finnhub API**.

The platform allows users to create an account, securely authenticate, search stocks, view real-time market information, receive AI-generated investment recommendations, and get personalized welcome emails after registration.

The application demonstrates modern web development concepts including:

* Authentication
* Server Actions
* Background Jobs
* AI Integration
* API Integration
* Responsive UI
* Email Automation
* Production Deployment

---

# ✨ Features

## 🔐 Authentication

* Secure Sign Up
* Secure Login
* Logout
* Session Management
* Password Encryption
* Better Auth Integration

---

## 👤 Personalized User Profile

During registration users provide:

* Full Name
* Email
* Password
* Country
* Investment Goal
* Risk Tolerance
* Preferred Industry

This information is later used to personalize AI recommendations.

---

## 📊 Real-Time Stock Search

Users can search stocks using company names or ticker symbols.

Examples:

* Apple (AAPL)
* Tesla (TSLA)
* Microsoft (MSFT)
* NVIDIA (NVDA)

Stock information includes:

* Current Price
* Company Name
* Symbol
* Exchange
* Country
* Currency

Powered by **Finnhub API**.

---

## 🤖 AI Investment Insights

The application uses **Google Gemini AI** to generate personalized investment suggestions based on user preferences.

AI considers:

* Risk tolerance
* Investment goals
* Preferred industries

Example recommendations include:

* Growth Stocks
* Dividend Stocks
* Technology Investments
* Long-term Portfolio Suggestions

---

## 📰 Daily Market News

Users receive AI-generated summaries of important stock market news.

Features include:

* Market Highlights
* Company News
* Investment Trends
* AI Summary

Background jobs are handled using **Inngest**.

---

## 📧 Automated Welcome Email

After successful registration:

* User receives a personalized welcome email.
* AI generates a custom introduction.
* Email includes a **Go to Dashboard** button.
* Button redirects users directly to the deployed application.

Powered by:

* Inngest
* Gemini AI
* Nodemailer

---

## ⚡ Background Jobs

Inngest is used for:

* Welcome Email
* AI Introduction Generation
* Daily News Processing
* Background Event Handling

---

## 📱 Fully Responsive Design

Responsive across:

* Desktop
* Laptop
* Tablet
* Mobile

---

# 🛠 Tech Stack

## Frontend

* Next.js 15
* React 19
* TypeScript
* Tailwind CSS
* Radix UI
* React Hook Form
* Lucide React

---

## Backend

* Next.js Server Actions
* Better Auth
* MongoDB
* Mongoose
* Inngest

---

## APIs

* Finnhub API
* Google Gemini AI

---

## Email Service

* Nodemailer
* Gmail App Password

---

## Deployment

* Vercel

---

# 📂 Project Structure

```
app/
components/
lib/
 ├── actions/
 ├── better-auth/
 ├── inngest/
 ├── nodemailer/
 ├── constants/
 └── utils/

models/

public/

types/
```

---

# 🚀 Getting Started

## Clone Repository

```bash
git clone https://github.com/Shobha0703/Stock-market.git
```

---

## Navigate to Project

```bash
cd Stock-market
```

---

## Install Dependencies

```bash
npm install
```

---

## Configure Environment Variables

Create a `.env.local` file in the project root.

```env
DATABASE_URL=

BETTER_AUTH_SECRET=
BETTER_AUTH_URL=

NEXT_PUBLIC_APP_URL=

NEXT_PUBLIC_FINNHUB_API_KEY=

GEMINI_API_KEY=

NODEMAILER_EMAIL=
NODEMAILER_PASSWORD=
```

---

## Run Development Server

```bash
npm run dev
```

---

## Run Inngest Dev Server

```bash
npx inngest-cli@latest dev
```

---

Open:

```
http://localhost:3000
```

---

# 📧 Email Workflow

```
User Registration
        │
        ▼
Better Auth
        │
        ▼
Inngest Event
        │
        ▼
Gemini AI
Generates Welcome Message
        │
        ▼
Nodemailer
        │
        ▼
Welcome Email Sent
```

---

# 📰 Daily News Workflow

```
Scheduler
      │
      ▼
Inngest
      │
      ▼
Fetch Market News
      │
      ▼
Gemini AI Summary
      │
      ▼
Dashboard Update
```

---

# 🔒 Authentication Flow

```
User
 │
 ▼
Sign Up
 │
 ▼
Better Auth
 │
 ▼
MongoDB
 │
 ▼
Create Session
 │
 ▼
Dashboard
```

---

# 🎯 Key Highlights

* Secure Authentication
* AI Powered Investment Insights
* Real-Time Stock Search
* Personalized User Experience
* Automated Email Notifications
* Background Job Processing
* Daily Market News
* Production Ready Deployment
* Responsive UI
* Clean Component-Based Architecture

---

# 📚 Concepts Demonstrated

* Next.js App Router
* Server Actions
* Authentication
* Authorization
* MongoDB Integration
* API Integration
* AI Integration
* Event-Driven Architecture
* Background Jobs
* Email Automation
* Environment Variables
* Production Deployment
* Responsive Design

---


# 👩‍💻 Author

**Shobha Goswami**

GitHub: https://github.com/Shobha0703

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 🙌 Acknowledgements

* Next.js
* React
* Better Auth
* MongoDB
* Mongoose
* Inngest
* Google Gemini AI
* Finnhub API
* Nodemailer
* Vercel
* Tailwind CSS
* Radix UI
