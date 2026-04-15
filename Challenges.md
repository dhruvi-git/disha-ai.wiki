# ⚠️ Challenges & Limitations

---

## 🧩 Challenges Faced During Development

### 1. Structured AI Output Parsing
**Challenge:** Getting the Groq/Llama 3 model to consistently return well-formed JSON was non-trivial. Early prompts resulted in responses that mixed explanatory prose with JSON, or had minor formatting inconsistencies that caused `JSON.parse()` failures.

**Solution:** Added explicit output format instructions to every prompt, instructing the model to return *only* valid JSON with no preamble, backticks, or prose. Added a try-catch wrapper with a fallback re-prompt on parse failure.

---

### 2. Clerk + Prisma User Synchronization
**Challenge:** Clerk manages authentication state, but the application's business data (industry, skills, resumes, etc.) lives in PostgreSQL. Keeping these two systems in sync — especially on first sign-up — required careful orchestration.

**Solution:** Used Clerk's `auth()` helper in Server Actions to retrieve the `clerkUserId`, then looked up or created the corresponding `User` record in PostgreSQL on every protected request. An onboarding redirect ensures incomplete profiles are completed before accessing the main app.

---

### 3. Inngest Local Development Setup
**Challenge:** Inngest requires a running local dev server (`inngest-cli`) alongside the Next.js app, which added complexity to the development environment. Background functions couldn't be tested without this second process.

**Solution:** Documented the dual-terminal setup clearly. Inngest's local dashboard (at `localhost:8288`) proved invaluable for inspecting function runs, retries, and payloads during debugging.

---

### 4. Resume PDF Export Formatting
**Challenge:** Exporting rich text resume content to a cleanly formatted PDF proved difficult. Markdown-like content from the editor didn't map cleanly to PDF layout without additional processing.

**Solution:** Used a print-specific CSS stylesheet applied to a hidden, formatted DOM element, then triggered the browser's native print-to-PDF functionality. This produced consistent, clean PDF output without a server-side PDF library.

---

### 5. Prompt Token Limits
**Challenge:** For users with long resumes and lengthy job descriptions, the combined prompt occasionally approached Llama 3's context window limits, risking truncated outputs.

**Solution:** Implemented a character limit on the resume and JD inputs at the UI level, with user-facing feedback. Also structured prompts to prioritize the most relevant sections (skills, experience) over formatting boilerplate.

---

### 6. Cold Start Latency on Vercel
**Challenge:** Serverless functions on Vercel can experience cold start delays on the first request after a period of inactivity, briefly impacting the perceived AI response speed.

**Solution:** Partially mitigated by keeping Server Actions lightweight and ensuring Prisma connections are managed via a singleton to avoid re-initialization overhead on warm starts.

---

## 🚧 Limitations of the Current System

| Limitation | Details |
| :--- | :--- |
| **No real-time job data** | Industry insights are AI-generated estimates, not scraped from live job boards (LinkedIn, Naukri, etc.) |
| **English only** | The platform and all AI outputs are in English; no multi-language support |
| **Web only** | No native mobile app; the UI is responsive but not a dedicated mobile experience |
| **No human-in-the-loop coaching** | All guidance is AI-generated; there is no option to connect with a human career coach |
| **MCQ-only interviews** | Mock interviews use multiple-choice format; no open-ended, coding, or verbal interview simulation |
| **Single resume per user** | The current schema supports one active resume per user; multiple resume versions are not yet supported |
| **AI hallucination risk** | Like all LLM-based systems, Groq/Llama 3 can occasionally produce inaccurate industry data or advice; outputs should be treated as guidance, not ground truth |
| **No job application tracking** | The platform does not integrate with job boards or track application status |
