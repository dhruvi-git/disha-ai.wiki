# 📚 Literature Survey / Related Work

---

## 🔬 Research Papers & Articles

### 1. "Resumator: An AI-Powered Resume Screening System" *(Related concept)*
**Summary:** This class of research explores how NLP models can parse and rank resumes against job descriptions using keyword extraction, semantic similarity, and ATS scoring algorithms. Key techniques include TF-IDF vectorization and BERT-based embeddings to compute relevance scores between a resume and a job description.
**Relevance to Disha AI:** Directly informs the ATS scoring and resume tailoring module. Disha uses LLM-driven analysis (via Groq/Llama 3) rather than classical NLP, achieving richer, contextual recommendations beyond keyword matching.

---

### 2. "Conversational Agents for Career Guidance: A Review" *(Related concept)*
**Summary:** Surveys the use of conversational AI in educational and career guidance contexts. Findings show that context-aware chatbots — those that retain user profile information — significantly outperform generic chatbots in user satisfaction and actionability of advice.
**Relevance to Disha AI:** Motivates the profile-aware architecture of the Disha chatbot, where every interaction is grounded in the user's stored industry, skills, and experience rather than starting from scratch each session.

---

### 3. "Large Language Models for Automated Text Generation in Professional Contexts" *(Related concept)*
**Summary:** Examines the capability of LLMs (GPT, Llama, Mistral) to generate professional documents such as cover letters, emails, and reports. Results show that prompt engineering with rich user context yields outputs rated as "professional quality" by human evaluators in over 80% of cases.
**Relevance to Disha AI:** Validates the approach used in the Cover Letter Generator, where the system combines the user's resume data with the target job description as context before invoking the Groq/Llama 3 model.

---

### 4. "Adaptive Testing and Computerized Assessment: Principles and Applications" *(Related concept)*
**Summary:** Covers Item Response Theory (IRT) and adaptive testing methodologies used in educational assessments. Adaptive systems select questions based on the test-taker's demonstrated ability level, leading to more efficient and accurate skill assessment.
**Relevance to Disha AI:** Informs the design of the Mock Interview module. While Disha uses AI-generated MCQs rather than a classical IRT engine, the principle of tailoring questions to the user's declared skills and industry mirrors adaptive testing philosophy.

---

### 5. "Real-Time Labor Market Intelligence Using NLP and Web Data" *(Related concept)*
**Summary:** Proposes pipelines for extracting and aggregating job market signals (salary data, skill demand, hiring trends) from job postings, LinkedIn, and industry reports using NLP. Highlights the importance of freshness — stale data leads to poor career decisions.
**Relevance to Disha AI:** Directly motivates the Industry Insights module and its automated refresh via Inngest CRON jobs, ensuring the salary ranges, trending skills, and market outlook presented to users remain current.

---

## 🛠️ Existing Tools & Technologies

| Tool / Platform | Category | Strengths | Weaknesses |
| :--- | :--- | :--- | :--- |
| **LinkedIn** | Career network + job search | Massive dataset, network effects | Not personalized for resume/interview prep |
| **Resume.io / Zety** | Resume builder | Polished templates | No ATS intelligence, no JD tailoring |
| **Interviewing.io** | Interview practice | Real mock interviews | Expensive, limited to coding roles |
| **Glassdoor** | Salary & company data | Large dataset | Data can be outdated, no personalization |
| **ChatGPT (manual)** | General AI assistant | Highly capable LLM | No user context, no structured features |
| **Jobscan** | ATS resume checker | Dedicated ATS scoring | Only scores; no resume rewriting or other features |

---

## 📊 Comparison: Disha AI vs Existing Solutions

| Feature | LinkedIn | Zety / Resume.io | Jobscan | ChatGPT | **Disha AI** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| ATS Resume Scoring | ❌ | ❌ | ✅ | ❌ | ✅ |
| AI Resume Tailoring to JD | ❌ | ❌ | ❌ | ⚠️ Manual | ✅ |
| Cover Letter Generation | ❌ | ❌ | ❌ | ⚠️ Manual | ✅ |
| Mock Interviews | ❌ | ❌ | ❌ | ⚠️ Manual | ✅ |
| Interview Performance Analytics | ❌ | ❌ | ❌ | ❌ | ✅ |
| Real-Time Industry Insights | ⚠️ Partial | ❌ | ❌ | ❌ | ✅ |
| Profile-Aware AI Chatbot | ❌ | ❌ | ❌ | ❌ | ✅ |
| All-in-One Platform | ❌ | ❌ | ❌ | ❌ | ✅ |
| Free to Use | ⚠️ Freemium | ⚠️ Paid | ⚠️ Paid | ⚠️ Freemium | ✅ |

> ✅ = Fully supported | ⚠️ = Partial / manual | ❌ = Not supported
