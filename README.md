<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile-hero-dark.svg"><img src="assets/profile-hero-light.svg" alt="Hi, I'm Taha Saiyed. Full-stack developer in Vancouver, BC. I build privacy-first tools for everyday admin. Next.js, TypeScript, Java, Spring Boot. Open to full-time and internship roles." width="100%"></picture>
</p>

<p align="center">
  <a href="https://github.com/TahaSaiyed08?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-github-dark.svg"><img src="assets/button-github-light.svg" alt="GitHub: browse my repositories" width="125"></picture></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/taha-saiyed/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-linkedin-dark.svg"><img src="assets/button-linkedin-light.svg" alt="LinkedIn" width="144"></picture></a>
</p>

<p align="center">
  <a href="#-right-now">Current focus</a> ·
  <a href="#-featured-projects">Featured projects</a> ·
  <a href="#-tech-stack">Tech stack</a> ·
  <a href="#-experience">Experience</a>
</p>

---

```ts
const taha = {
  location:  "Vancouver, BC",
  studying:  "Post-Bacc Diploma, Computer & Information Systems @ Douglas College",
  previously: "BCA @ Swarrnim University",
  builds:    ["full-stack web apps", "Android apps", "REST APIs"],
  caresAbout: ["privacy", "clean data models", "apps that do one job well"],
  lookingFor: "full-time full-stack developer role or internship (graduating April 2027)",
  offline:   ["Pump Peak", "Evans Peak", "kayaking around Bowen Island"],
};
```

I like turning tedious admin, like tracking job applications or remembering when documents expire, into small, fast tools that don't ask for more of your data than they need. When I'm not shipping code, I'm usually on a trail somewhere in BC.

### 🔭 Right now

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/currently-telemetry-dark.svg"><img src="assets/currently-telemetry-light.svg" alt="Right now: looking for a full-time full-stack role or internship; building goal-to-done, a Claude Code plugin; maintaining Soma18 on Cloudflare Workers." width="100%"></picture>
</p>

- Looking for a **full-time full-stack role or internship** in Metro Vancouver (graduating April 2027)
- Building **[goal-to-done](https://github.com/TahaSaiyed08/goal-to-done)**, a Claude Code plugin that proves a goal is finished with evidence for every item
- Maintaining the **[Soma18](https://github.com/TahaSaiyed08/soma18-showcase)** site, store and member area on Cloudflare Workers

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/section-divider-dark.svg"><img src="assets/section-divider-light.svg" alt="" width="100%"></picture>

### 🚀 Featured projects

<table>
  <tr>
    <td width="50%"><a href="https://github.com/TahaSaiyed08/soma18-showcase"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-soma18-dark.svg"><img src="assets/card-soma18-light.svg" alt="Soma18, featured client work: website, hosting and online store for a daily 18-minute mind-body practice. Live at soma18.ca." width="100%"></picture></a></td>
    <td width="50%"><a href="https://github.com/TahaSaiyed08/lifeos"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-lifeos-dark.svg"><img src="assets/card-lifeos-light.svg" alt="LifeOS: tracks subscriptions, insurance policies and document expiry dates, and warns you before they become a problem." width="100%"></picture></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/TahaSaiyed08/tersa"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-tersa-dark.svg"><img src="assets/card-tersa-light.svg" alt="Tersa: a compact, type-safe programming language built for AI-written code. Compiles to Python." width="100%"></picture></a></td>
    <td width="50%"><a href="https://github.com/TahaSaiyed08/Savy"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-savy-dark.svg"><img src="assets/card-savy-light.svg" alt="Savy, built at HackCamp 2026: matches what you actually buy to this week's grocery flyers and finds the cheapest store for your basket." width="100%"></picture></a></td>
  </tr>
</table>

**[Soma18](https://github.com/TahaSaiyed08/soma18-showcase):** I built and maintain the website, hosting and online store for Soma18: serverless APIs on Cloudflare Workers (Hono, D1, R2), Stripe payments that only unlock after the server confirms them, and member-only video through expiring signed links. Live at [soma18.ca](https://soma18.ca).

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/TahaSaiyed08/lifeos">🗂️ LifeOS</a></h4>
      <p>Tracks subscriptions, insurance policies and document expiry dates, and warns you before they become a problem.</p>
      <ul>
        <li>In-browser document scanner (pdf.js + OCR): sensitive files never leave your machine</li>
        <li>Read-only Gmail scan that keeps the facts it needs and discards the email</li>
        <li>Per-user data isolation with Postgres row-level security</li>
      </ul>
      <p><sub>Next.js · TypeScript · Supabase · Prisma</sub></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/TahaSaiyed08/ApplyFlow">📋 ApplyFlow</a></h4>
      <p>Android app for tracking job applications from "applied" to "offer", with interview and follow-up reminders.</p>
      <ul>
        <li>Works fully offline on a local Room database</li>
        <li>Scheduled reminders with WorkManager</li>
        <li>Stats by status and month, plus CSV export</li>
      </ul>
      <p><sub>Java · Android · SQLite (Room)</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🏥 Home Care Management Database</h4>
      <p>Scheduling and caregiver-assignment system for a home care service.</p>
      <ul>
        <li>Led a 4-person team designing normalized MySQL tables</li>
        <li>Node.js API with role-based access for patients, caregivers and admins</li>
        <li>Finished two weeks early, scored 98%</li>
      </ul>
      <p><sub>MySQL · Node.js</sub></p>
    </td>
    <td width="50%" valign="top">
      <h4>🏆 Vision2Reality Hackathon: 3rd place</h4>
      <p>Led a team of 4 building a growth plan for the startup SOMA18.</p>
      <ul>
        <li>Designed the startup's landing page</li>
        <li>Wrote 100 days of content scripts</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/TahaSaiyed08/LOOP">📈 THESIS</a></h4>
      <p>Daily stock and ETF research for first-time investors: a transparent 0 to 100 score, a bull case and a bear case for every pick, and an email when the news challenges your goal.</p>
      <ul>
        <li>1st prize, Investly Roadmap, and 3rd overall on the n8n track, LOOP Buildathon 2026</li>
        <li>I built the backend, the n8n daily workflow, the data pipeline and the deployment</li>
        <li>Ranking is plain math; AI only writes the explanations</li>
      </ul>
      <p><sub>Node.js · n8n · Gemini · Alpaca · Render</sub></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/TahaSaiyed08/goal-to-done">✅ goal-to-done</a></h4>
      <p>A Claude Code plugin: type a goal, approve one contract, and get working code with evidence for every item.</p>
      <ul>
        <li>Safety hook that blocks git push during a run</li>
        <li>Before-and-after proof: 0 of 7 items passing before, 7 of 7 after, in a live run</li>
        <li>Tested scripts, with an honest list of what has not been tested yet</li>
      </ul>
      <p><sub>Claude Code · Shell · Python</sub></p>
    </td>
  </tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/section-divider-dark.svg"><img src="assets/section-divider-light.svg" alt="" width="100%"></picture>

### 🛠️ Tech stack

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/skills-matrix-dark.svg"><img src="assets/skills-matrix-light.svg" alt="Languages: JavaScript (ES6+), TypeScript, Java, SQL, C/C++, HTML, CSS. Frontend: React, Next.js 14 (App Router), Tailwind CSS, TanStack Query. Backend: Node.js, Spring Boot, REST APIs, Prisma, JPA/Hibernate. Data and cloud: PostgreSQL, MySQL, MongoDB, SQLite, Supabase, Vercel, Git." width="100%"></picture>
</p>

<details>
<summary>Text version</summary>

| | |
|---|---|
| **Languages** | JavaScript (ES6+), TypeScript, Java, SQL, C/C++ |
| **Frontend** | React, Next.js 14 (App Router), Tailwind CSS, TanStack Query |
| **Backend** | Node.js, Spring Boot, REST APIs, Prisma, JPA/Hibernate |
| **Data & cloud** | PostgreSQL, MySQL, MongoDB, Supabase, Vercel |

</details>

---

### 💼 Experience

**IT Support & Web Development Intern** · Kipling Media, Vancouver
- Built and maintained 5+ client websites in React and WordPress
- Sped up web app reports by rewriting slow SQL queries and adding indexes

**Web Development Intern** · Web Nodes, Ahmedabad
- Built responsive frontend components for a hospital management platform

---

### ⚡ Recent activity

<!--START_SECTION:activity-->
1. 🎉 Merged PR [#30](https://github.com/krish-arora-88/SurRealDeal/pull/30) in [krish-arora-88/SurRealDeal](https://github.com/krish-arora-88/SurRealDeal)
2. 💪 Opened PR [#30](https://github.com/krish-arora-88/SurRealDeal/pull/30) in [krish-arora-88/SurRealDeal](https://github.com/krish-arora-88/SurRealDeal)
<!--END_SECTION:activity-->

<sub>Updated automatically every 6 hours by a GitHub Action.</sub>

---

### 🤝 Let’s connect

I’m open to full-time full-stack developer roles and internships.

<p>
  <a href="https://www.linkedin.com/in/taha-saiyed/">Connect on LinkedIn</a> ·
  <a href="https://github.com/TahaSaiyed08?tab=repositories">Browse my repositories</a>
</p>
