Updated all clickable badges to use HTML `<a href="..." target="_blank" rel="noopener noreferrer">` tags so they open in a new tab/window whenever clicked.

> **Heads-up on GitHub:** GitHub's Markdown sanitizer automatically strips `target="_blank"` on `github.com` (they intentionally leave opening a new tab up to the visitor via middle-click / `Ctrl+Click`). Keeping `target="_blank" rel="noopener noreferrer"` is still good practice so it works automatically if you embed or render this README elsewhere.

```markdown
# Mohamed Yehia (`TDH9001`) 👋

**Flutter Developer · Computer Science Graduate · Coding Instructor**  
Egypt 🇪🇬

<a href="https://github.com/TDH9001" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/GitHub-TDH9001-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://linkedin.com/in/YOUR-LINKEDIN" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:your.email@example.com" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Email-Contact-444444?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>

---

## Overview

Computer Science graduate from **Ain Shams University (Faculty of Science)** specializing in production cross-platform applications built with **Flutter**, **BLoC/Cubit**, and **Supabase**. Currently teaching programming and software development at **iSchool** while designing, building, and shipping client products end-to-end — from clean MVVM architecture and database security to web hosting and **Google Play Store** release delivery.

---

## 🛠️ Technical Skills

**Core & Architecture**  
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![BLoC / Cubit](https://img.shields.io/badge/BLoC%20%2F%20Cubit-00A896?style=flat-square&logo=flutter&logoColor=white)
![MVVM](https://img.shields.io/badge/MVVM%20%C2%B7%20Repository-334155?style=flat-square)
![go_router](https://img.shields.io/badge/go__router-02569B?style=flat-square&logo=flutter&logoColor=white)
![l10n / ARB](https://img.shields.io/badge/l10n%20%2F%20ARB%20(AR%2FEN)-334155?style=flat-square)

**Backend, Data & Cloud**  
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%C2%B7%20Auth%20%C2%B7%20Edge%20Functions%20%C2%B7%20RLS-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare-R2%20%C2%B7%20CDN-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Hive](https://img.shields.io/badge/Hive-334155?style=flat-square)
![Secure Storage](https://img.shields.io/badge/Secure%20Storage-334155?style=flat-square)
![Dio & REST](https://img.shields.io/badge/Dio%20%2F%20REST%20APIs-334155?style=flat-square)

**Release & Deployment**  
![Google Play](https://img.shields.io/badge/Google%20Play-AAB%20%C2%B7%20Signing%20%C2%B7%20Rollouts-01875F?style=flat-square&logo=googleplay&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-SMTP-181717?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 🚀 Selected Projects

### 🚗 Abo-Sadam Automotive
<a href="https://abo-sadam-automotive.vercel.app/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Web-In%20Production-2EA44F?style=flat-square" alt="Web In Production" /></a>
<img src="https://img.shields.io/badge/Google%20Play-Deploying-01875F?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play Deploying" />
<a href="https://abo-sadam-automotive.vercel.app/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Live%20App-Vercel-181717?style=flat-square&logo=vercel&logoColor=white" alt="Live App on Vercel" /></a>

Production car dealership platform delivered for a commercial client — live on the web via **Vercel** and actively being deployed to the **Google Play Store** (`com.abosadam.automotive`).

- **Customer Experience:** Responsive showroom catalog and vehicle detail views with full technical specifications, photo/video galleries, direct WhatsApp/phone/Maps actions, and rate-limited buy/sell inquiry workflows.
- **Staff Operations Portal:** Role-restricted dashboard covering inventory management, customer inquiry triage, analytics, financial ledger tracking, and presigned media uploads to **Cloudflare R2**.
- **Android & Play Store Readiness:** Configured for Google Play release with signed Android App Bundles (AAB), adaptive icons, minimal scoped permissions, and live Privacy Policy & Terms of Service pages backed by dynamic business configuration.
- **Architecture & Security:** Feature-first **MVVM**, `flutter_bloc` (Cubit), `go_router`, **Supabase** (PostgreSQL with Row-Level Security and JWT-verified Edge Functions), `flutter_secure_storage`, custom-branded theming, and full Arabic (RTL) / English (LTR) localization.

---

### 🎫 HelpDesk Lite
<img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square" alt="Status Completed" />
<a href="https://helpdesk-lite-indol.vercel.app/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Live%20Demo-Vercel-181717?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo on Vercel" /></a>

Cross-platform support ticketing platform covering the full issue resolution workflow — customers submit and converse on tickets while agents and managers triage queues, assign ownership, and monitor team performance.

- Implemented with feature-first **MVVM**, `flutter_bloc`, `go_router`, and **Hive** local caching.
- Supports Arabic / English localization and full Light / Dark theme switching.

---

### 🎓 Sci Connect *(B.Sc. Capstone Project)*
<img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square" alt="Status Completed" />

University companion platform developed as my Computer Science graduation project for students and faculty at **Ain Shams University**.

- Features real-time messaging, an integrated assistant chatbot, academic schedule management, file and voice sharing, and faculty-level moderation controls for course chat groups.
- Built on **Firebase** (Authentication, Firestore, Storage, Cloud Functions) with bilingual Arabic / English support.

---

### 🛍️ Local Brand
<img src="https://img.shields.io/badge/Status-In%20Development-D97706?style=flat-square" alt="Status In Development" />

Multi-vendor commerce platform modeled after Shopify, allowing independent brands to operate dedicated storefronts while customers browse individual shops with direct vendor communication and delivery coordination.

---

## 💼 Experience & Education

- **Coding & Development Instructor** — *iSchool*  
  Teaching programming fundamentals and software development practices to students.
- **B.Sc. in Computer Science** — *Ain Shams University, Faculty of Science*

---

## 📬 Contact

Open to **Flutter engineering roles**, **technical consulting**, and **client product development**.

- **LinkedIn:** <a href="https://linkedin.com/in/YOUR-LINKEDIN" target="_blank" rel="noopener noreferrer">linkedin.com/in/YOUR-LINKEDIN</a>
- **Email:** <a href="mailto:your.email@example.com" target="_blank" rel="noopener noreferrer">your.email@example.com</a>
```
