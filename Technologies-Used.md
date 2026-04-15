# 🛠️ Technologies Used

---

## 💻 Programming Languages

| Language | Usage |
| :--- | :--- |
| **TypeScript** | Primary language for both frontend and backend (Next.js, Server Actions, Prisma) |
| **JavaScript** | Runtime environment (Node.js), configuration files |
| **SQL** | Underlying query language for PostgreSQL (abstracted via Prisma ORM) |
| **Markdown** | Documentation and README |

---

## ⚙️ Frameworks & Libraries

### Frontend
| Library | Version | Purpose |
| :--- | :--- | :--- |
| **Next.js** | 15 | Full-stack React framework (App Router, SSR, Server Actions) |
| **React** | 19 | UI component library |
| **Tailwind CSS** | 3 | Utility-first CSS framework for rapid styling |
| **Shadcn UI** | Latest | Pre-built, accessible React components built on Radix UI |
| **Recharts** | Latest | Data visualization library for interview analytics dashboard |

### Backend / Server
| Library | Version | Purpose |
| :--- | :--- | :--- |
| **Next.js Server Actions** | 15 | Type-safe server-side logic without a separate API server |
| **Prisma ORM** | 6 | Type-safe database client and schema management |
| **Inngest SDK** | Latest | Event-driven background job and CRON task management |
| **Groq SDK** | Latest | Client SDK for the Groq AI inference API |

### AI / ML
| Technology | Purpose |
| :--- | :--- |
| **Groq API** | High-speed LLM inference endpoint |
| **Llama 3 (Meta)** | Foundation large language model powering all AI features |

---

## 🔧 Tools & Services

| Tool | Category | Purpose |
| :--- | :--- | :--- |
| **Git** | Version Control | Source code management and collaboration |
| **GitHub** | Repository Hosting | Remote repository, issues, wiki, and CI |
| **Vercel** | Cloud Deployment | Hosting, serverless functions, and edge network |
| **Clerk** | Authentication SaaS | User sign-up, sign-in, and session management |
| **PostgreSQL** | Relational Database | Persistent data storage for all application models |
| **Prisma Studio** | Database GUI | Visual database inspection and management during development |
| **Inngest CLI** | Local Dev Tool | Local Inngest dev server for testing background jobs |
| **npm** | Package Manager | Dependency management |
| **VS Code** | IDE | Development environment |

---

## 🗄️ Database

| Property | Detail |
| :--- | :--- |
| **Database** | PostgreSQL |
| **ORM** | Prisma 6 |
| **Schema Models** | `User`, `Assessment`, `Resume`, `CoverLetter`, `IndustryInsight`, `RoadmapItem` |
| **Connection** | Via `DATABASE_URL` environment variable |
| **Studio** | Prisma Studio at `localhost:5555` |

---

## 🖥️ Hardware

This is a cloud-native web application and does not require any specific hardware beyond a standard development machine. All compute-intensive operations (AI inference, background jobs) are handled by cloud services:

- **AI Inference** — Groq Cloud (GPU-accelerated inference)
- **Application Hosting** — Vercel (serverless, auto-scaling)
- **Database** — PostgreSQL (cloud-hosted or local for development)
