# 🔨 Implementation

---

## 🔗 Repository

**GitHub:** [github.com/dhruvi-git/disha.ai](https://github.com/dhruvi-git/disha.ai)

---

## 🚀 Project Setup

### Prerequisites
- Node.js v18+
- PostgreSQL installed and running locally
- API keys for Clerk, Groq, and Inngest

### 1. Clone & Install
```bash
git clone https://github.com/dhruvi-git/disha.ai.git
cd disha.ai
npm install
```

### 2. Configure Environment Variables
Create a `.env` file in the root:

```env
# ─── Database ──────────────────────────────────────────────
DATABASE_URL="postgresql://<username>:<password>@localhost:5432/<your_database>"

# ─── Groq AI ───────────────────────────────────────────────
GROQ_API_KEY="your_groq_api_key"

# ─── Clerk Authentication ──────────────────────────────────
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_clerk_publishable_key"
CLERK_SECRET_KEY="your_clerk_secret_key"
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

# ─── Inngest ───────────────────────────────────────────────
INNGEST_SIGNING_KEY="your_inngest_signing_key"
INNGEST_EVENT_KEY="your_inngest_event_key"
```

### 3. Initialize the Database
```bash
npx prisma generate
npx prisma db push
```

### 4. Run Development Servers

**Terminal 1 — Next.js:**
```bash
npm run dev
```

**Terminal 2 — Inngest Worker:**
```bash
npx inngest-cli@latest dev
```

App runs at: `http://localhost:3000`
Prisma Studio at: `http://localhost:5555` (run `npx prisma studio`)

---

## 🗂️ Code Structure

```
disha.ai/
│
├── app/                        # Next.js App Router
│   ├── (auth)/                 # Clerk sign-in / sign-up routes
│   ├── (main)/                 # Protected application routes
│   │   ├── dashboard/          # Main dashboard
│   │   ├── resume/             # Resume builder & tailor
│   │   ├── cover-letter/       # Cover letter generator
│   │   ├── interview/          # Mock interview & analytics
│   │   ├── industry-insights/  # Industry dashboard
│   │   └── onboarding/         # New user onboarding
│   ├── api/
│   │   └── inngest/            # Inngest webhook endpoint
│   └── layout.tsx              # Root layout (Clerk provider)
│
├── actions/                    # Next.js Server Actions
│   ├── resume.ts               # Resume CRUD + ATS tailoring
│   ├── cover-letter.ts         # Cover letter generation
│   ├── interview.ts            # Mock interview + grading
│   ├── industry.ts             # Industry insights fetch
│   ├── dashboard.ts            # Dashboard data aggregation
│   └── user.ts                 # User profile management
│
├── components/                 # Reusable React components
│   ├── ui/                     # Shadcn UI base components
│   ├── resume-editor.tsx       # Rich text resume editor
│   ├── quiz.tsx                # Interview MCQ component
│   ├── analytics-chart.tsx     # Recharts-based charts
│   └── chatbot.tsx             # AI chatbot UI
│
├── inngest/                    # Inngest background jobs
│   ├── client.ts               # Inngest client setup
│   └── functions/
│       └── industry-refresh.ts # CRON: refresh industry data
│
├── lib/                        # Shared utilities
│   ├── prisma.ts               # Prisma client singleton
│   ├── groq.ts                 # Groq client setup
│   └── utils.ts                # Helper functions
│
├── prisma/
│   └── schema.prisma           # Database schema
│
├── public/
│   └── screenshots/            # App screenshots
│
├── .env                        # Environment variables (not committed)
├── next.config.ts              # Next.js configuration
├── tailwind.config.ts          # Tailwind CSS configuration
└── package.json
```

---

## 🔑 Key Code Snippets

### Prisma Client Singleton (`lib/prisma.ts`)
Prevents multiple Prisma client instances in development due to hot reloading.

```typescript
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db =
  globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = db;
}
```

---

### ATS Resume Tailoring Server Action (`actions/resume.ts`)
Builds a rich prompt combining the user's profile + resume + JD, then calls Groq.

```typescript
export async function tailorResume(resumeContent: string, jobDescription: string) {
  const { userId } = auth();
  const user = await db.user.findUnique({ where: { clerkUserId: userId } });

  const prompt = `
    You are an expert ATS resume consultant.
    
    Candidate Profile:
    - Industry: ${user.industry}
    - Experience: ${user.experience} years
    - Skills: ${user.skills.join(", ")}
    
    Current Resume:
    ${resumeContent}
    
    Target Job Description:
    ${jobDescription}
    
    Respond with a JSON object containing:
    1. atsScore: number (0-100)
    2. feedback: string (specific improvements)
    3. tailoredResume: string (rewritten resume content)
  `;

  const response = await groq.chat.completions.create({
    model: "llama3-70b-8192",
    messages: [{ role: "user", content: prompt }],
  });

  // Parse and save result
  const result = JSON.parse(response.choices[0].message.content);
  await db.resume.update({
    where: { userId: user.id },
    data: { atsScore: result.atsScore, feedback: result.feedback },
  });

  return result;
}
```

---

### Inngest Industry Refresh CRON (`inngest/functions/industry-refresh.ts`)
Automatically refreshes industry insight data on a weekly schedule.

```typescript
import { inngest } from "../client";
import { db } from "@/lib/prisma";
import { groq } from "@/lib/groq";

export const refreshIndustryInsights = inngest.createFunction(
  { id: "refresh-industry-insights" },
  { cron: "0 0 * * 0" }, // Every Sunday midnight
  async ({ step }) => {
    const industries = await step.run("fetch-industries", async () => {
      return db.industryInsight.findMany({ select: { industry: true } });
    });

    for (const { industry } of industries) {
      await step.run(`refresh-${industry}`, async () => {
        const prompt = `Generate current market insights for the ${industry} industry as JSON with: salaryRanges, growthRate, demandLevel, topSkills, marketOutlook, keyTrends, recommendedSkills.`;
        
        const response = await groq.chat.completions.create({
          model: "llama3-70b-8192",
          messages: [{ role: "user", content: prompt }],
        });

        const data = JSON.parse(response.choices[0].message.content);
        
        await db.industryInsight.upsert({
          where: { industry },
          update: { ...data, lastUpdated: new Date() },
          create: { industry, ...data },
        });
      });
    }
  }
);
```

---

## 🔗 Integration Details

| Integration | How It Works |
| :--- | :--- |
| **Clerk → Prisma** | After Clerk auth, a webhook or middleware creates/syncs the `User` record in PostgreSQL using `clerkUserId` as the foreign key |
| **Server Actions → Groq** | Server Actions call the Groq SDK directly on the server; no API key is ever exposed to the client |
| **Inngest → Next.js** | The Inngest worker hits the `/api/inngest` route (an HTTP endpoint) to trigger and receive events; functions run in the Inngest cloud |
| **Prisma → PostgreSQL** | All DB reads/writes go through the typed Prisma client; schema changes are applied via `prisma db push` |
