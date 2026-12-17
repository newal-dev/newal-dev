# Hi, I'm Newal

**Full-stack web developer · security-minded** · Based in Ethiopia · Open to freelance and remote work

I build websites and web apps for businesses and organizations: logins and dashboards, multiple languages (English, Amharic, Afaan Oromoo, Tigrinya), and privacy built in from the start. I'm a 4th-year Computer Science student (3.94 GPA) and during my internship at a logistics company I built its website and helped build its internal operations system.

📫 **Have a project?** Email **newalelias71@gmail.com** or message me on [LinkedIn](https://www.linkedin.com/in/newal-mohammed1). Tell me what you need in a few lines and I'll reply with a plan and a quote.

🌐 **Portfolio:** [newal-dev.github.io/newal-portfolio](https://newal-dev.github.io/newal-portfolio/)

---

## What I can build for you

* **Business websites and landing pages:** mobile-friendly, fast on slow connections, in English, Amharic or other Ethiopian languages
* **Web apps with logins and dashboards:** different roles (admin, staff, customer), records, invoices, file uploads, PDF export
* **APIs and databases:** Node.js, Express, PostgreSQL, documented and tested
* **Fixes and improvements to an existing site:** bugs, speed, accessibility (WCAG 2.2 AA) and a basic security check

### Starting prices

| What | Starting at | Usually ready in |
|---|---|---|
| Landing page (one page) | $100 | about 1 week |
| Business website (up to 5 pages) | $250 | 2–3 weeks |
| Web app with logins and dashboards | $600 | quoted per project |
| Fixes and small changes | $10 / hour | |

Every project gets a fixed quote before work starts. Prices go up with more pages, more languages or more features.

**How I work:** I reply within 24 hours. You pay 50% to start and 50% before launch. Two rounds of changes are included, and you own the code and the site when it's paid for.

---

## 💼 Experience

**Reflect Logistics and Transport PLC · Web Developer Intern**
Built the company's public website, and helped design and build its internal operations system: a role-based platform (Boss, Operations, Secretary, Finance) for shipments, fleet, customers and finance.
* Shipment lifecycle from request to payment, with a full audit history and invalid status changes rejected
* Settlement invoices calculated server-side and checked against the company's real paper forms, with PDF export
* Document uploads (IDs, licences, vehicle papers) and payment dispute lookup by plate number

**Internal system tech:** Next.js, Node.js, Express, Prisma, PostgreSQL, Cloudinary · *private to the company, so its code isn't public*

**ConDigital · AI Trainer**
Recorded step-by-step demonstrations of real marketing workflows, used as training data to teach AI systems how to carry out those tasks.

---

## 🏆 Featured Projects

### 🔹 Dimts: hidden, encrypted GBV support · BRUH-Enat Women's Tech Innovation Hackathon 2026
**Team lead, full stack and pitch** (with Megdelawit Abrham, AI and voice, and Axumawit Hailay, design)

To anyone else it's a working recipe site. Behind one button, a woman can say or tap what she needs, see real support services near her, and ask for a call-back at a safe time. Built around one question: *what if an abuser checks her phone?*
* **Encrypted on her phone** before it is sent (ECDH P-256, AES-256-GCM): the server stores requests it cannot read
* **Written threat model:** quick exit, no traces on the phone, a code that reveals nothing if she's forced to show it, no request logs, auto-delete after 30 days, and an honest list of what it can't protect against
* Privacy claims are **tested**, not just promised: 67 automated tests, including browser tests that check nothing is stored and a database dump that holds no phone numbers
* Voice-first in Amharic, four languages, and a **USSD** menu for basic phones

**Tech:** Node.js, Express, SQLite, Web Crypto, Playwright, axe-core, GitHub Actions
- **Live demo (synthetic data):** https://home-recipes-mqnp.onrender.com (press **Tips**)
- **Code:** [newal-dev/dimts](https://github.com/newal-dev/dimts) · **Threat model:** [THREAT_MODEL.md](https://github.com/newal-dev/dimts/blob/main/docs/THREAT_MODEL.md)

### 🔹 Inclusive Access: accessible sign-up and job plug-in · Top 3, ALX Accessibility Hackathon
Built with Team Pixel. A plug-in any website can add with two lines of code, offering accessible sign-up, job search and job applications, plus a form for employers to post jobs.
* Works in **six languages**: English, አማርኛ, Afaan Oromoo, ትግርኛ, Soomaali and Sidaamu Afoo
* Voice input and read-aloud on every step; full keyboard and screen-reader support (NVDA, TalkBack)
* Web Component in Shadow DOM, so the host site's CSS can't break it
* **150+ automated tests** (unit, voice, API and axe-core browser tests) run on every push, plus a WCAG 2.2 AA report

**Tech:** Node.js, Web Components, Docker, Playwright, axe-core, OpenAPI
- **Live:** https://inclusive-access.onrender.com/site/savanna/pages/signup.html
- **Code:** [newal-dev/inclusive-access](https://github.com/newal-dev/inclusive-access)

### 🔹 Mini Multi-Tenant Property Listing Platform
Role-based property listing platform with Admin, Owner and User roles. Built end-to-end and deployed live.
* JWT auth with role-based access control enforced at the middleware, service and database level
* Cloudinary image upload with server-side type and size validation
* Transactional publishing, soft deletes, database-enforced unique constraints, pagination and filtering
* Server-side rendered public listings (Next.js) plus protected, role-specific dashboards

**Tech:** Node.js, Express, Prisma, PostgreSQL, Next.js, TanStack Query, JWT, Cloudinary
- **Live:** https://mini-property-listing-platform-khnu.vercel.app/
- **Code:** [newal-dev/mini-property-listing-platform](https://github.com/newal-dev/mini-property-listing-platform)

### More
* **EduTrack:** student management system with authentication, roles and CRUD ([live PHP demo](https://student-management-web.kesug.com/login.php))
* **Todo App:** React and Express task manager with JWT authentication and protected routes

---

## 🔐 Security

I build security into the web work above, and I'm training toward a security role.

**What I build in:** hashed passwords, permission checks on the server (not just hidden buttons), validated input and uploads, and secrets kept out of the code. When a project handles sensitive data, I write a threat model first, as in Dimts.

**Learning path:**
* 🟢 OverTheWire Bandit (Linux, SSH, permissions): Level 12/34, in progress
* ⚪ picoCTF and TryHackMe
* ⚪ An entry-level security certification

---

## 🛠️ Tech Stack

**Languages:** JavaScript, SQL, PHP

**Frontend:** HTML, CSS, React (Vite), Next.js (App Router, SSR), TanStack Query, Web Components

**Backend:** Node.js, Express.js, Prisma ORM, REST APIs, OpenAPI

**Databases:** PostgreSQL, MySQL, SQLite, SQL Server

**Security:** JWT and bcrypt, role-based access control, Web Crypto (ECDH, AES-GCM, PBKDF2), Content-Security-Policy, threat modelling

**Cloud and tools:** Vercel, Render, Neon, Cloudinary, Docker, GitHub Actions, Playwright, axe-core, Postman, Git
