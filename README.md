# Angel Dominic Lopez
I'm a Full-Stack Web Developer focused on creating exceptional ERP Systems using Next.js 16, React 19, TypeScript, CSS v4, Supabase, zod, and Vercel. 

I'm also a CS student (Data Science track) at TIP Quezon City, graduating in 2027. JavaScript is my main language.

**Things I've built**
- **[ERP for a Private Company](https://github.com/domnclp/ERP-System-Example)**: a payroll and operations system built to replace manual Excel work for about 120 employees and 10–20 admins.
  - **Payroll:** Comprehensive payroll that automatically computes SSS, PhilHealth, PAG-IBIG, Tax and fills in 7 official government PDF forms with pdf-lib. Pay, tax and contributions are pure TypeScript functions using decimal.js, all amounts are exact to the centavo.
  - **Attendance:** records daily time using ZKTeco SpeedFace V3L biometrics and sends late, undertime and overtime through approval before it reaches payroll. 21 Postgres triggers guard each daily record.
  - **Inventory:** tracks items received, released, returned and written off, plus stock counts and year-end lists. Values stock at a moving weighted average cost, across 10 tables and 371 database checks.
  - **Maintenance:** keeps service schedules, reported problems and repair history for vehicles, machines and computers. Built on 5 relational tables with 51 pgTAP checks.
  - **Itinerary:** plans a day's trips with people, a vehicle and up to 10 stops. The Google Routes API suggests the best order, and React PDF produces a printable copy.
  - **Security:** controls what each admin can see and do, and logs changes for audit. Uses Row Level Security on all 59 tables, 127 policies and two-step sign-in.
  - **Quality:** tests every push in GitHub Actions with 1,151 Vitest unit tests, 1,476 pgTAP database checks, a secret scan and a data-leak check.
  - **Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, Supabase (Postgres) and Vercel. Built solo.
- **[Harmonics](https://github.com/domnclp/Harmonics)**: a planner that starts from your schedule instead of a to-do list. You plan the day, track routines, and see your patterns over time. Solo project. React + TypeScript front end, Express + Prisma API, Supabase.
- **[LawGetherness](https://github.com/domnclp/LawGetherness)**: paste a draft barangay ordinance and 200 simulated residents react to it, explain why, and the app turns that into amendments. It runs fully offline on a laptop GPU (Ollama + Gemma 3), so a confidential draft never leaves the room. Built for AppBuildersPH 2026 with Zyrene Tapayan; I wrote the engine.
- **[PathClear](https://github.com/domnclp/PathClear-Model-Pipeline)**: our thesis, with a team of four. It's a smart-glasses project that segments the walkway ahead: Fast-SCNN trained on Cityscapes, cut down to 10 classes, exported to TFLite, plus a TinyML branch for an ESP32.

**What I work with:** JavaScript/TypeScript, React, Node/Express, PostgreSQL (Supabase, Prisma), HTML/CSS, and Python/TensorFlow for the thesis.

**Outside code:** I'm learning Auction Market Theory and order flow (volume profile, footprint charts), working toward trading for a prop firm.

[Email](mailto:EMAIL_HERE) · [LinkedIn](LINKEDIN_URL_HERE)

