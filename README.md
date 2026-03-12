<div align="center">

<img src="public/logo.png" alt="Sens-AI Logo" width="120" />

# 🤖 Sens-AI — Your AI Career Coach

**Accelerate your professional growth with personalized AI-driven coaching, tailored to your unique journey.**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://react.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma)](https://www.prisma.io)
[![Clerk](https://img.shields.io/badge/Clerk-Auth-6C47FF?style=for-the-badge&logo=clerk)](https://clerk.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

[🚀 Live Demo](https://www.youtube.com/watch?v=UbXpRv5ApKA&t=145s) · [🐛 Report Bug](https://github.com/deepanshu-yadav3245/sens-ai/issues) · [💡 Request Feature](https://github.com/deepanshu-yadav3245/sens-ai/issues)

<img src="public/banner.jpeg" alt="Sens-AI Banner" width="900" style="border-radius:12px;" />

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [🛠️ Tech Stack](#️-tech-stack)
- [🚀 Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Database Setup](#database-setup)
  - [Running the App](#running-the-app)
- [📁 Project Structure](#-project-structure)
- [🔄 How It Works](#-how-it-works)
- [📊 Key Statistics](#-key-statistics)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🧠 **AI-Powered Career Guidance** | Get personalized career advice and insights powered by Google Gemini AI |
| 📝 **Smart Resume Builder** | Generate ATS-optimized resumes with AI assistance and download as PDF |
| 💌 **Cover Letter Generator** | Create compelling, role-specific cover letters in seconds |
| 🎯 **Interview Preparation** | Practice with AI-generated, role-specific questions and get instant feedback |
| 📈 **Industry Insights** | Stay ahead with real-time salary data, growth trends, and market analysis |
| 📊 **Progress Dashboard** | Track your improvement with detailed performance analytics and charts |
| 🌐 **50+ Industries Covered** | Tailored guidance across a wide range of professional sectors |
| 🔒 **Secure Authentication** | Powered by Clerk — fast, secure, and seamless sign-in/sign-up |

---

## 🛠️ Tech Stack

### Frontend
- **[Next.js 15](https://nextjs.org)** — React framework with App Router & Turbopack
- **[React 19](https://react.dev)** — UI library
- **[Tailwind CSS 4](https://tailwindcss.com)** — Utility-first CSS framework
- **[Radix UI](https://radix-ui.com)** — Accessible, unstyled UI primitives
- **[Lucide React](https://lucide.dev)** — Clean, consistent icon set
- **[Recharts](https://recharts.org)** — Charts and data visualizations
- **[React Hook Form](https://react-hook-form.com)** + **[Zod](https://zod.dev)** — Form handling and validation

### Backend & Data
- **[Prisma ORM](https://www.prisma.io)** — Type-safe database access
- **[PostgreSQL](https://www.postgresql.org)** — Relational database
- **[Inngest](https://inngest.com)** — Background job processing (weekly industry insight updates)
- **[Google Generative AI (Gemini)](https://ai.google.dev)** — AI content generation

### Auth & Deployment
- **[Clerk](https://clerk.com)** — Authentication and user management
- **[Vercel](https://vercel.com)** — Recommended deployment platform

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org) `>= 18`
- [npm](https://www.npmjs.com) or [yarn](https://yarnpkg.com)
- A [PostgreSQL](https://www.postgresql.org) database

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/deepanshu-yadav3245/sens-ai.git

# 2. Navigate into the project directory
cd sens-ai

# 3. Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the root directory and fill in the required values:

```env
# Database
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Google Generative AI
GEMINI_API_KEY=your_gemini_api_key

# Inngest
INNGEST_EVENT_KEY=your_inngest_event_key
INNGEST_SIGNING_KEY=your_inngest_signing_key
```

> 💡 Copy the variable names above into a new `.env` file in the project root and fill in your own values.

### Database Setup

```bash
# Generate the Prisma client
npx prisma generate

# Push the schema to your database
npx prisma db push
```

### Running the App

```bash
# Start the development server (with Turbopack)
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the app.

```bash
# Build for production
npm run build

# Start the production server
npm run start

# Run the linter
npm run lint
```

---

## 📁 Project Structure

```
sens-ai/
├── app/
│   ├── (auth)/              # Sign-in / Sign-up pages (Clerk)
│   ├── (main)/
│   │   ├── dashboard/       # Career insights dashboard
│   │   ├── resume/          # AI resume builder
│   │   ├── ai-cover-letter/ # Cover letter generator
│   │   ├── interview/       # Mock interview & quiz
│   │   └── onboarding/      # User onboarding form
│   ├── api/
│   │   └── inngest/         # Inngest background jobs
│   ├── globals.css
│   ├── layout.js
│   └── page.jsx             # Landing page
├── actions/                 # Next.js server actions
│   ├── user.js
│   ├── resume.js
│   ├── cover-letter.js
│   ├── interview.js
│   └── dashboard.js
├── components/              # Reusable UI components
├── data/                    # Static data (features, FAQs, etc.)
├── hooks/                   # Custom React hooks
├── lib/                     # Utility functions & Prisma client
├── prisma/
│   └── schema.prisma        # Database schema
├── public/                  # Static assets
└── next.config.mjs
```

---

## 🔄 How It Works

```
1. 🧑‍💼  Sign Up & Onboard   →  Tell us your industry and experience level
2. 📄  Build Documents      →  Generate ATS-optimized resumes & cover letters
3. 🎤  Practice Interviews  →  Answer AI-generated questions, get instant feedback
4. 📊  Track Progress       →  View quiz scores, trends, and improvement tips
```

---

## 📊 Key Statistics

| Metric | Value |
|---|---|
| Industries Covered | 50+ |
| Interview Questions | 1,000+ |
| Success Rate | 95% *(platform target)* |
| AI Support | 24/7 |

---

## 🤝 Contributing

Contributions are welcome and appreciated! Here's how to get started:

```bash
# 1. Fork the repository

# 2. Create your feature branch
git checkout -b feature/your-feature-name

# 3. Commit your changes
git commit -m "feat: add your feature"

# 4. Push to your branch
git push origin feature/your-feature-name

# 5. Open a Pull Request
```

Please make sure your code follows the existing code style and passes linting:

```bash
npm run lint
```

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

Built with ❤️ by [Deepanshu Yadav](https://github.com/deepanshu-yadav3245)

⭐ **Star this repo** if you found it helpful!

</div>
