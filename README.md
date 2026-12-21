<div align="center">

<h1>Science Registry — PAF-IAST Science Society</h1>

<p>Interactive student registration and anonymous event feedback platform backed by Supabase, featuring a real-time admin vault and CSV/Excel exports.</p>

<p>![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)</p>

<p><a href="https://pafss-registry.vercel.app"><strong>Live Demo &rarr; pafss-registry.vercel.app</strong></a></p>

<p>Built and maintained by <strong>Hamza Rehman</strong> (<a href="https://github.com/HamzaRehman-CS/Science-Registry">HamzaRehman-CS/Science-Registry</a>).</p>

<p><a href="#key-features">Features</a> · <a href="#tech-stack">Tech Stack</a> · <a href="#project-structure">Project Structure</a> · <a href="#getting-started">Getting Started</a></p>

</div>

---

## Overview

Built for the **PAF-IAST Science Society**, this platform combines a polished public submission portal (`/`) with a dedicated real-time moderation & management dashboard (`/admin`) backed by **Supabase**.

## Key Features

- **Interactive Public Portal (`/`):** Guided submission flow with role/designation tagging, vibe selection, and random prompt ideas for society events.
- **Privacy-First Design:** Submissions keep author identity private while presenting clean structured entries in the moderation stream.
- **Real-Time Admin Vault (`/admin`):**
  - Live Supabase feed with search and category filtering
  - Quick-copy and moderation/delete actions
  - One-click **Excel / CSV export** (`xlsx`) for event presentations
- **Smooth Motion UI:** Animated transitions built with Framer Motion and Tailwind CSS.

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Frontend | **React, TypeScript, Vite** | Type-safe SPA with fast HMR and optimized production builds |
| Styling & Motion | **Tailwind CSS, Framer Motion, Lucide React** | Responsive modern UI and micro-interactions |
| Data & Storage | **Supabase (`@supabase/supabase-js`), PostgreSQL (`pg`)** | Real-time cloud storage and database schema (`supabase_schema.sql`) |
| Exports | **SheetJS (`xlsx`)** | Spreadsheet exports for event organizers |
| Hosting | **Vercel** | Production deployment |

## Project Structure

```text
Science-Registry/
├── data/                # Reference data files
├── public/              # Static assets
├── src/                 # React + TypeScript application source
├── supabase_schema.sql  # Database schema definition
└── vercel.json          # SPA routing configuration
```

## Getting Started

```bash
git clone https://github.com/HamzaRehman-CS/Science-Registry.git
cd Science-Registry
npm install
```

Copy `.env.example` to `.env` and add your Supabase credentials, then run:

```bash
npm run dev
```

> **Security Note:** Store admin credentials and Supabase keys in environment variables only. Never commit `.env` files to Git.

---

<div align="center">
  <sub>Built by <a href="https://github.com/HamzaRehman-CS">Hamza Rehman</a> · <a href="https://hamza-rehman.vercel.app">Portfolio</a> · <a href="https://pafss-registry.vercel.app">Live Demo</a></sub>
</div>
