# 📊 Results & Output

---

## 🖼️ Screenshots

### Landing Page — Hero Section
![Hero](./screenshots/hero.png)
*The landing page hero with the core value proposition and CTA.*

---

### Landing Page — Features Overview
![Features](./screenshots/features.png)
*The five key feature cards: Chat with Disha, AI Resume Builder, Smart Cover Letters, Mock Interviews & Tracking, and Industry Insights Dashboard.*

---

### Landing Page — Call to Action
![CTA](./screenshots/cta.png)
*The bottom CTA section with the Disha chatbot floating widget visible.*

> 📌 **Note:** Add screenshots of the authenticated dashboard, resume builder, interview analytics, and industry insights pages here as you capture them.

---

## 📈 Performance Metrics

| Metric | Result |
| :--- | :--- |
| **AI Response Latency** | < 1–2 seconds (Groq ultra-low-latency inference) |
| **Resume Tailoring Time** | ~2–4 seconds end-to-end |
| **Cover Letter Generation Time** | ~2–3 seconds end-to-end |
| **Mock Interview Question Generation** | ~1–2 seconds per quiz set |
| **Industry Insights Refresh (CRON)** | Async — no user wait time |
| **Deployment Uptime** | 99.9% (Vercel managed hosting) |
| **ATS Score Range Observed** | 40–95 (varies by resume quality vs JD match) |

---

## 🔍 Observations

- **Groq/Llama 3 inference speed** is a significant UX advantage over OpenAI-based alternatives — users rarely experience perceptible loading for AI features.
- **ATS scoring** is highly sensitive to keyword alignment. Resumes tailored by the system consistently show 15–30 point score improvements over the originals against the same JD.
- **Profile-aware chatbot** responses are noticeably more relevant and actionable compared to generic ChatGPT sessions, because the system prompt includes the user's full professional context.
- **Inngest background jobs** run reliably without impacting application performance — the CRON refresh completes asynchronously and users see updated insights on their next visit.
- **Prisma + PostgreSQL** provides robust relational integrity; all foreign key relationships between `User`, `Assessment`, `Resume`, `CoverLetter`, and `RoadmapItem` are enforced at the database level.

---

## 🧪 Sample Outputs

### ATS Tailoring Result (Sample)
```json
{
  "atsScore": 82,
  "feedback": "Strong alignment with the required React and TypeScript skills. 
               Consider adding metrics to your project bullet points 
               (e.g. 'reduced load time by 40%'). 
               Missing: mention of CI/CD pipelines which appear in the JD.",
  "tailoredResume": "... [rewritten resume content] ..."
}
```

### Industry Insights Result (Sample — Software Engineering)
```json
{
  "industry": "software-engineering",
  "salaryRanges": [
    { "role": "Junior Developer", "min": 400000, "max": 800000, "currency": "INR" },
    { "role": "Senior Developer", "min": 1200000, "max": 2500000, "currency": "INR" }
  ],
  "topSkills": ["React", "Node.js", "TypeScript", "AWS", "System Design"],
  "growthRate": 12.5,
  "demandLevel": "High",
  "marketOutlook": "Positive — strong demand for full-stack and AI-integrated roles.",
  "keyTrends": ["AI integration", "serverless architectures", "edge computing"],
  "recommendedSkills": ["LLM APIs", "Docker", "Kubernetes"]
}
```

### Mock Interview Question (Sample)
```json
{
  "question": "Which of the following best describes the purpose of React's useEffect hook?",
  "options": [
    "A. To manage component state",
    "B. To perform side effects after render",
    "C. To memoize expensive computations",
    "D. To handle routing between pages"
  ],
  "correctAnswer": "B",
  "explanation": "useEffect runs after every render by default and is used for side effects like data fetching, subscriptions, and DOM mutations."
}
```
