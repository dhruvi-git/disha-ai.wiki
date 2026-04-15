# ⚙️ Methodology / Working

---

## 🔁 Step-by-Step System Working

### Step 1 — User Registration & Onboarding
1. User visits the platform and signs up via **Clerk** (email or OAuth).
2. After authentication, they are redirected to the **onboarding page**.
3. They fill in their profile: industry, years of experience, bio, and skills.
4. This data is saved to the `User` table in PostgreSQL via Prisma.
5. All subsequent AI interactions are personalized using this profile.

---

### Step 2 — Resume Building & ATS Tailoring
1. User navigates to the **Resume Builder**.
2. They write or paste their resume content into the editor.
3. The system saves it as their **base resume** in the `Resume` table.
4. For **ATS Tailoring**: user pastes a target job description.
5. A **Server Action** constructs a prompt combining the user's resume + the JD.
6. The prompt is sent to the **Groq API (Llama 3)**.
7. Groq returns: an **ATS score**, specific improvement recommendations, and a rewritten, tailored resume.
8. Results are displayed inline and saved back to the database.
9. User can export the final resume as a **PDF**.

---

### Step 3 — Cover Letter Generation
1. User navigates to the **Cover Letter** section.
2. They input the company name, job title, and job description.
3. A Server Action retrieves the user's stored resume content + profile.
4. A rich prompt is constructed and sent to the **Groq API**.
5. Groq generates a tailored, professional cover letter.
6. The letter is saved to the `CoverLetter` table and displayed for editing and export.

---

### Step 4 — Mock Interviews
1. User selects **Mock Interview** and their interview category (e.g. technical, behavioral).
2. A Server Action sends the user's skills, industry, and category to the **Groq API**.
3. Groq generates a set of adaptive MCQ-based interview questions.
4. The user answers each question in the UI.
5. On completion, the answers are submitted back to the Server Action.
6. Groq grades the answers and generates an **improvement tip**.
7. The quiz score, questions, answers, and tip are saved to the `Assessment` table.

---

### Step 5 — Interview Analytics Dashboard
1. The dashboard queries all past `Assessment` records for the logged-in user.
2. It computes:
   - Total questions attempted
   - Average accuracy score over time
   - Performance by category (technical vs behavioral)
   - Specific topics with consistently low scores
3. These metrics are visualized using **Recharts** (line charts, bar charts, progress indicators).

---

### Step 6 — Industry Insights (Automated Refresh)
1. On first login to the industry insights page, a Server Action checks if an `IndustryInsight` record exists for the user's industry.
2. If it doesn't exist (or is stale), it triggers the Groq API to generate fresh data.
3. An **Inngest CRON job** also runs on a schedule (e.g. weekly) to proactively regenerate all `IndustryInsight` records.
4. Data includes: salary ranges by role/experience, top skills, growth rate, demand level, market outlook, and recommended skills.
5. This data is displayed on the user's Industry Insights dashboard.

---

### Step 7 — AI Career Chatbot
1. User opens the **Disha AI Chatbot**.
2. On session start, the user's full profile (industry, skills, experience, bio) is injected into the system prompt.
3. The user sends a message.
4. The Server Action appends it to the conversation history and calls the **Groq API**.
5. Groq returns a personalized response grounded in the user's context.
6. Conversation continues in a standard chat interface.

---

## 🔀 Data Flow Diagram

```
User Input
    │
    ▼
React UI (Client Component)
    │
    │  Server Action call
    ▼
Next.js Server Action
    ├──► Prisma ORM ──► PostgreSQL  (read user profile / save results)
    │
    └──► Groq API (Llama 3)
              │
              ▼
         AI Response
              │
    ┌─────────┘
    ▼
Server Action processes response
    │
    ▼
Save to DB via Prisma + Return to Client
    │
    ▼
React UI renders result

─────────────── (Parallel / Async) ───────────────

Inngest CRON Trigger
    │
    ▼
Inngest Worker Function
    │
    ├──► Groq API (generate fresh industry data)
    │
    └──► Prisma ORM ──► PostgreSQL (upsert IndustryInsight)
```

---

## 🧮 Key Algorithms & Techniques

### Prompt Engineering
Every AI feature is powered by carefully structured prompts. The pattern followed is:

```
[System Role Definition]
[User Profile Context: industry, skills, experience, bio]
[Task Instruction]
[Input Data: resume / JD / question category]
[Output Format Specification]
```

This ensures Groq/Llama 3 produces structured, relevant, and personalized outputs rather than generic responses.

### ATS Scoring Logic
The resume tailoring prompt instructs Llama 3 to:
1. Identify keywords and required skills from the JD.
2. Check for their presence and context in the resume.
3. Assign a score (0–100) based on match coverage, formatting, and impact phrasing.
4. Generate specific, actionable recommendations for improvement.

### Background Job Scheduling (Inngest CRON)
```
CRON Expression: "0 0 * * 0"  (every Sunday at midnight)
Job: For each unique industry in the User table,
     call Groq to regenerate IndustryInsight,
     upsert the record in PostgreSQL.
```
Inngest handles retries automatically on failure, ensuring data freshness without manual intervention.
