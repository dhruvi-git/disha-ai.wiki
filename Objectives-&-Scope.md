# 🎯 Objectives & Scope

---

## 📌 Project Objectives

- **Unify career development tools** into a single AI-powered platform so users never need to switch between multiple services.
- **Automate resume optimization** by scoring resumes against job descriptions using ATS logic and generating tailored versions instantly.
- **Personalize AI interactions** by building a chatbot that is context-aware — trained on the user's own profile, industry, experience, and skills.
- **Enable structured interview preparation** through adaptive, role-specific mock interviews with real-time AI grading.
- **Track interview performance analytically** so users can measure improvement and identify technical weak spots over time.
- **Deliver live industry intelligence** by automatically fetching and refreshing salary ranges, in-demand skills, and market trends for the user's chosen industry via background CRON jobs.
- **Streamline cover letter creation** by generating professionally tailored letters from the user's resume and a target job description in seconds.
- **Ensure scalability and fault-tolerance** through event-driven background processing via Inngest, so the platform handles growth without performance degradation.

---

## 🗺️ Scope of the Project

### In Scope

- User authentication and profile management (industry, experience, skills, bio).
- AI-powered resume building, editing, ATS scoring, and PDF export.
- Resume tailoring against a specific job description with AI-generated recommendations.
- Cover letter generation based on resume content and job description.
- Mock interview generation (MCQ format, technical and behavioral) with AI grading.
- Interview performance dashboard with historical analytics.
- Industry insights (salary ranges, top skills, growth rate, market outlook) with automated background refresh.
- Personalized career chatbot with full profile context.
- Background job processing and scheduling via Inngest.

### Out of Scope

- Human-in-the-loop coaching or live video interviews.
- Job application tracking or direct job board integrations.
- Mobile native apps (iOS / Android) — the platform is web-only.
- Multi-language support (English only at this stage).
- Real-time collaboration between multiple users.

---

## 🧩 Applications / Use Cases

| User | Use Case |
| :--- | :--- |
| **Final-year student** | Build an ATS-optimized resume from scratch, generate cover letters, and prep for campus placements |
| **Working professional** | Tailor an existing resume for a target job, get industry salary benchmarks, and practice for a job switch |
| **Career switcher** | Get a personalized roadmap, identify skill gaps from industry insights, and practice role-specific interview questions |
| **Recruiter / Educator** | Use the platform to understand what ATS-optimized profiles look like and train students accordingly |

---

## 📈 Expected Outcomes

- A fully deployed, production-ready web application accessible at [disha-ai-gold.vercel.app](https://disha-ai-gold.vercel.app/).
- Measurable improvement in resume ATS scores for users who use the tailoring feature.
- Reduction in time taken to generate a tailored resume + cover letter (from hours to under 2 minutes).
- A performance analytics dashboard showing quantifiable interview improvement over sessions.
- Automated industry data refresh ensuring insights are never stale, without any manual intervention.
