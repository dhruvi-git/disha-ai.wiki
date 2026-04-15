# 📐 System Architecture

---

## 🗺️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (React / Next.js)                │
│                    Client UI & Dashboard                     │
└──────────────────────┬──────────────────┬───────────────────┘
                       │ Server Actions   │ SSO / Auth
                       ▼                  ▼
┌──────────────────────────┐   ┌──────────────────────┐
│  Next.js Server Actions  │   │  Clerk Authentication │
│      (Backend Layer)     │   └──────────────────────┘
└────┬──────────┬──────────┘
     │          │
     ▼          ▼
┌─────────┐  ┌──────────────────────────┐
│  Groq   │  │       Prisma ORM         │
│  API    │  └──────────┬───────────────┘
│ Llama 3 │             │
└─────────┘             ▼
                ┌───────────────┐
                │  PostgreSQL   │
                │   Database    │
                └───────────────┘
                       ▲
                       │ Async Data Inserts
              ┌────────┴────────┐
              │  Inngest Worker │
              │ (Background Jobs│
              │  & CRON Tasks)  │
              └─────────────────┘
```

> **Upload the architecture image to your Wiki** by dragging it into any Wiki page editor on GitHub. Replace this diagram with the image once uploaded.

---

## 🔄 Data Flow Explanation

1. **User opens the app** → Next.js serves the React UI (App Router, SSR).
2. **Authentication** → Clerk handles sign-in/sign-up. On success, a user record is created/fetched from PostgreSQL via Prisma.
3. **User action (e.g. generate cover letter)** → The React client calls a **Next.js Server Action** (no separate REST API needed).
4. **Server Action** builds a prompt using the user's stored profile (industry, skills, experience) + any user input (e.g. job description), then calls the **Groq API (Llama 3)** for inference.
5. **Groq returns AI output** → Server Action processes and saves results (resume, cover letter, assessment) to **PostgreSQL via Prisma**.
6. **Industry Insights refresh** → An **Inngest CRON job** runs on a scheduled basis, calls the Groq API to generate fresh industry data, and writes it back to the database asynchronously — without blocking any user request.
7. **User views results** → The React UI fetches updated data from the database and renders it.

---

## 🧩 Modules / Components Description

### 1. Frontend (React 19 + Next.js 15)
The user-facing layer. Built with the Next.js App Router for server-side rendering, route-based code splitting, and seamless integration with Server Actions. Styled with Tailwind CSS and Shadcn UI for a consistent, accessible component library.

### 2. Authentication (Clerk)
Handles the full authentication lifecycle — sign-up, sign-in, session management, and user identity. On first login, users are directed to an onboarding flow where they set their industry, experience, bio, and skills, which are stored in the database and used to personalize all AI interactions.

### 3. Backend — Next.js Server Actions
Type-safe server-side functions that run on the server without needing a separate REST or GraphQL API. Server Actions handle all business logic: constructing AI prompts, calling Groq, reading/writing to the database via Prisma, and returning results to the client.

### 4. AI Engine (Groq API — Llama 3)
Groq provides ultra-low-latency LLM inference on the Llama 3 model. It powers every AI feature: resume tailoring, cover letter generation, mock interview question generation, AI grading, chatbot responses, and industry insight generation. The low latency (often under 1 second) is critical for a smooth user experience.

### 5. ORM & Database (Prisma + PostgreSQL)
Prisma ORM provides a type-safe query interface to the PostgreSQL relational database. The schema covers six core models: `User`, `Assessment`, `Resume`, `CoverLetter`, `IndustryInsight`, and `RoadmapItem`.

### 6. Background Jobs (Inngest)
Inngest manages event-driven and scheduled background tasks. The key job is a CRON function that periodically regenerates `IndustryInsight` records for each industry via the Groq API, ensuring users always see fresh market data. Inngest provides fault tolerance with automatic retries on failure.

### 7. Deployment (Vercel)
The Next.js application is deployed on Vercel with zero-configuration. Vercel's edge network handles global distribution, automatic HTTPS, and serverless function scaling.
