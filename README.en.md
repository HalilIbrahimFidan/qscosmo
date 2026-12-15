<div align="center">

<p>
  <a href="./README.md">🇹🇷 Türkçe</a> &nbsp;|&nbsp; <strong>🇬🇧 English</strong>
</p>

<a href="https://qscosmo.com">
  <img src="./docs/assets/banner-en.jpg" alt="QSCOSMO — Next-Generation Smart Exam and Evaluation Platform" width="100%" />
</a>

<br />
<br />

<img src="./docs/assets/logo.svg" alt="QSCOSMO Logo" width="76" height="76" />

# QSCOSMO

### AI-Powered Smart Assessment, Survey, Optical Form (OMR), Live Quiz & Academic Community Ecosystem

<p>
  <a href="https://qscosmo.com"><strong>🌐 Live Platform (qscosmo.com)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://halilibrahimfidan.github.io/qscosmo/"><strong>✨ Showcase Landing Page</strong></a>
  &nbsp;·&nbsp;
  <a href="https://qscosmo.com/guides"><strong>📚 Academic Guides</strong></a>
  &nbsp;·&nbsp;
  <a href="./ROADMAP.md"><strong>🗺️ Roadmap</strong></a>
  &nbsp;·&nbsp;
  <a href="./CHANGELOG.md"><strong>📜 Changelog</strong></a>
</p>

<p>
  <a href="https://qscosmo.com"><img src="https://img.shields.io/badge/Live-qscosmo.com-6366F1?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Site" /></a>
  <img src="https://img.shields.io/badge/Web-v2.9.4-0EA5E9?style=for-the-badge" alt="Web Version" />
  <img src="https://img.shields.io/badge/Mobile-v1.0.8_(Android_%26_iOS)-10B981?style=for-the-badge&logo=expo&logoColor=white" alt="Mobile Version" />
  <img src="https://img.shields.io/badge/100%25_Ad--Free-Zero_Tracking-8B5CF6?style=for-the-badge" alt="100% Ad-Free" />
  <img src="https://img.shields.io/badge/KVKK_%26_GDPR-Compliant-14B8A6?style=for-the-badge&logo=shield&logoColor=white" alt="KVKK & GDPR Compliant" />
  <img src="https://img.shields.io/badge/Languages-TR_%2F_EN-F59E0B?style=for-the-badge" alt="TR/EN" />
</p>

</div>

---

> [!NOTE]
> **About This Repository:** This repository is the official **public product showcase, high-level architecture overview, roadmap, and community feedback hub** for **QSCOSMO**. The web and mobile source code remains proprietary and closed-source. For bug reports, feature requests, or academic collaboration inquiries, please use the [Issues](https://github.com/HalilIbrahimFidan/qscosmo/issues) tab or visit [qscosmo.com/contact](https://qscosmo.com/contact).

---

## 🌟 What Is QSCOSMO?

**QSCOSMO** is a **100% ad-free, zero-tracking** next-generation assessment, survey, and academic learning ecosystem built for educators, institutions, communities, and students.

Within a single unified platform, it combines **multi-provider AI quiz & survey generation**, a **scientific LaTeX & KaTeX question studio**, a **print-ready PDF & optical answer sheet engine**, **mobile camera OMR scanning**, **real-time live quiz arenas (CosmoQuiz Live)**, **psychometric & AI pedagogical analytics**, and **child-safe learning communities**.

---

## 📸 Live Platform Preview

<table>
  <tr>
    <td width="50%">
      <img src="./docs/assets/screenshots/web-home-ai-studio.png" alt="QSCOSMO AI Creation Studio" />
      <p align="center"><strong>🤖 Minimalist AI Creation Studio (Home)</strong><br /><sub>5-step AI & manual exam/survey builder over a 60 FPS WebGL Liquid Hologram canvas</sub></p>
    </td>
    <td width="50%">
      <img src="./docs/assets/screenshots/web-explore-hero.png" alt="QSCOSMO Discovery and Community Hub" />
      <p align="center"><strong>🧭 Explore & Community Ecosystem</strong><br /><sub>Unified hub for product overview, code/QR join, global catalog, and communities</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/assets/screenshots/web-academic-guides.png" alt="QSCOSMO Academic Knowledge Base" />
      <p align="center"><strong>📚 Academic Knowledge Base (/guides)</strong><br /><sub>Methodological guides on Classical Test Theory (CTT), Cronbach's Alpha, Bloom's Taxonomy, OMR & APA 7</sub></p>
    </td>
    <td width="50%" align="center">
      <img src="./docs/assets/screenshots/mobile-login.png" alt="QSCOSMO Mobile Application" width="215" />
      <p align="center"><strong>📱 QSCOSMO Mobile (Android & iOS)</strong><br /><sub>Lumina dark interface, Google SSO, hardware biometric quick login, and full web parity</sub></p>
    </td>
  </tr>
</table>

---

## ✨ Core Modules & Capabilities

### 🤖 1. Minimalist AI Creation Studio & Multi-Provider Failover
- **5-Step Guided Flow:** Topic/Instructions → Type & Scope → Source Document (`.pdf`, `.docx`, `.txt`, `.md`) → Question Count & Difficulty → Formats & Exam Proctoring.
- **Guest Draft Persistence:** Unauthenticated drafts and uploaded reference documents are preserved safely in the browser so creators seamlessly resume or auto-generate after sign-in.
- **Multi-LLM Failover Engine:** Resilient automatic fallback across multiple AI providers (Gemini, Groq, DeepSeek) with circuit-breaker protection.
- **Prompt-Injection Isolation:** User topics and uploaded source documents are strictly isolated inside structural untrusted-data boundaries.

### 📝 2. Scientific Quiz, Survey & Question Authoring Suite
- **9+ Question & Survey Types:** Single-Choice, Multiple-Select (with strict penalty/partial scoring), True/False, Matching, Ordering, Fill-in-the-Blanks, Open-Ended/Essay (with rubrics & dedicated grading mode), 1–5 Star Rating, and 5-Point Likert Scale.
- **Live KaTeX Math & Formula Toolbar:** Instant rendering for fractions, radicals, integrals, limits, piecewise functions, matrices, vectors, and Greek symbols.
- **IDE Code Blocks:** Syntax-highlighted, line-numbered code snippets across 15+ programming languages (Python, JS, TS, Java, C++, PHP, SQL, HTML/CSS, and more).
- **Drag-and-Drop Question Map & Safe Publishing:** Deep change detection, instant reordering, and publish guards preventing accidental publication of unsaved edits.
- **Dedicated Instructor Grading Suite:** Score shielding for open-ended exams (`pending_review`), rubric-guided instructor scoring, written feedback, and automatic participant notifications.

### 📄 3. Print-Ready LaTeX / PDF Booklets & Mobile OMR Scanner
- **Publication-Grade Exam Papers:** Customizable cover page, institutional logo, 2D mathematical typesetting, diagonal multi-page watermarks, student booklets, and answer keys.
- **Raw LaTeX Export:** Inspect and copy clean `.tex` source output for academic typesetting workflows.
- **Mobile Camera OMR Scanning:** Scan physical optical bubble sheets with a smartphone camera for instant automated grading and scorecards.

### ⚡ 4. CosmoQuiz Live — Real-Time Multiplayer Arena
- **6-Digit PIN & QR Code Lobby:** Frictionless join experience across Web and Mobile devices.
- **Real-Time WebSocket Synchronization:** Synchronized question transitions, countdowns, and live response metrics with sub-second updates.
- **Cross-Platform Management Desk & Podium:** Co-host sessions seamlessly across desktop and mobile with speed-and-accuracy scoring and animated podium leaderboards.

### 📊 5. Psychometric Analytics, AI Pedagogical Reports & Regional Map
- **Interactive Charts:** Apache ECharts visualizations for score distributions, pass rates, and item difficulty analysis.
- **AI Pedagogical Insights (CTT / APA 7):** Bilingual (TR/EN) AI-generated pedagogical evaluation reports grounded in Classical Test Theory.
- **Privacy-First Regional Map:** City/country-level participant distribution rendered without browser GPS prompts or third-party GeoIP sharing.
- **Instructor Reports:** Structured PDF tables and filtered CSV exports including student numbers and guardian attribution where applicable.

### 👥 6. Communities & Child-Safe Academic Compliance
- **Rich Community Feeds:** Posts up to 10,000 characters, up to 8 file attachments per post with inline previews (PDF, Word, PowerPoint, live KaTeX `.tex`, and zoomable Lightbox image preview), join requests, and bulk email invitations via Excel/CSV/TXT.
- **Tiered Age Gate (KVKK / GDPR Art. 8 / COPPA):**
  - **Under 13:** Direct individual registration is disabled; accounts may only be created under verified 18+ parent/guardian supervision and explicit consent.
  - **Ages 13–17:** Mandatory parental/guardian consent acknowledgment with strict data minimization.
  - **Minor Safeguards & Peer Privacy:** Under-18 members cannot create public communities; student numbers and guardian names remain hidden from peer members and visible only to authorized instructors/community managers.

### 🛡️ 7. CosmoGUARD Exam Integrity & Passwordless Auth
- **Cross-Platform Integrity Telemetry:** Unified Web & Mobile violation audit timeline (fullscreen exits, tab/app switches with duration tracking) plus optional per-exam proctoring toggle.
- **Active Session Grace Period:** Participants who started before an exam's deactivation window can finish and submit safely without losing progress.
- **CosmoGUARD & Biometric Sign-In:** Passwordless web sign-in via QR code or 6-digit TOTP, 2FA, Google OAuth2, and dedicated hardware-backed Face ID / Fingerprint login on mobile.

---

## 🏗️ High-Level System Architecture

```mermaid
flowchart LR
    subgraph Clients["Client Layer (Lumina UI — TR / EN)"]
        Web["🌐 Web & PWA\nReact 18 · Inertia.js · TailwindCSS\nWebGL Hologram · KaTeX · ECharts"]
        Mobile["📱 Mobile App\nReact Native · Expo\nCamera OMR · Biometrics · CosmoGUARD"]
    end

    subgraph Edge["Edge & Application Layer"]
        Caddy["⚡ Caddy v2 + PHP-FPM 8.2\nZstd/Gzip · Immutable Cache · CSP"]
        Core["🧩 Laravel 12 Core\nAuth · Quiz Engine · Communities\nServer Timer Clamping · Rate Limiting"]
    end

    subgraph Services["Data & External Services"]
        DB[("🗄️ PostgreSQL\nUUID · RLS · Daily Backups")]
        Realtime["⚡ Realtime & WebSockets\nLive Quiz Arena · Presence"]
        AI["🤖 Multi-LLM Failover\nGemini → Groq → DeepSeek\nPrompt Isolation"]
        PDF["📄 DomPDF & LaTeX\nOptical Sheets · Watermarks · Booklets"]
        Mail["✉️ Resend (Enforced TLS)\nZero-Tracking Transactional Mail"]
    end

    Web --> Caddy
    Mobile --> Caddy
    Caddy --> Core
    Core --> DB
    Core --> Realtime
    Core --> AI
    Core --> PDF
    Core --> Mail
```

---

## 🔐 Privacy, Security & Zero-Ad Commitment

QSCOSMO puts academic integrity and learner privacy first:

- **100% Ad-Free & Tracker-Free:** Zero third-party advertising networks (no AdSense) and zero behavioral analytics trackers (no GA4, no ad pixels).
- **Strictly Essential First-Party Cookies Only:** Only session integrity, CSRF protection, and locale/theme preferences are stored.
- **Zero Device GPS Permissions:** Neither Web nor Mobile requests device GPS location permissions.
- **Enforced TLS Transactional Email:** Verification and system emails are sent over enforced TLS with open/click tracking disabled.
- **One-Click Full Erasure (KVKK Art. 7 / GDPR Art. 17):** Deleting an account permanently anonymizes associated personal and guardian/student records.

See [SECURITY.md](./SECURITY.md) and [qscosmo.com/privacy](https://qscosmo.com/privacy) for complete details.

---

## 🛠️ Technology Stack Overview

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | PHP 8.2+, Laravel 12, Inertia.js, Laravel Sanctum, Laravel Socialite |
| **Web Frontend & PWA** | React 18, Vite, TailwindCSS (Lumina Design System), WebGL GLSL Shaders, `@dnd-kit`, KaTeX, Apache ECharts, Leaflet |
| **Mobile App** | React Native, Expo, Expo Router, NativeWind, TanStack Query, Zustand, Hardware Biometrics, Camera OMR |
| **Database & Runtime** | PostgreSQL (Supabase), Linux, Caddy v2, PHP-FPM, OPcache, Zstd/Gzip |
| **AI & Document Engine** | Google Gemini, Groq, DeepSeek (Multi-Provider Failover), DomPDF, LaTeX, QR Codes |
| **Realtime & Mail** | WebSockets / Realtime Channels, Resend (Enforced TLS, Zero Tracking) |

---

## 📚 Related Docs & Links

| Resource | Description |
| :--- | :--- |
| 🌐 **[qscosmo.com](https://qscosmo.com)** | Live Web & PWA platform |
| ✨ **[Showcase Page (GitHub Pages)](https://halilibrahimfidan.github.io/qscosmo/)** | Interactive Lumina product showcase & press kit |
| 📖 **[qscosmo.com/guides](https://qscosmo.com/guides)** | 9 academic guides covering CTT, Cronbach's Alpha, Bloom's Taxonomy & OMR |
| 🗺️ **[ROADMAP.md](./ROADMAP.md)** | Completed milestones and upcoming product roadmap |
| 📜 **[CHANGELOG.md](./CHANGELOG.md)** | Public release highlights across Web & Mobile |
| 🛡️ **[SECURITY.md](./SECURITY.md)** | Security principles, KVKK/GDPR/COPPA compliance & vulnerability reporting |
| 🤝 **[CONTRIBUTING.md](./CONTRIBUTING.md)** | Bug report, feature request, and community feedback guidelines |

---

## 👨‍💻 Creator & Contact

**Halil İbrahim Fidan** — *Founder & Lead Architect (Istanbul, Türkiye)*

<p>
  <a href="https://qscosmo.com"><img src="https://img.shields.io/badge/Website-qscosmo.com-6366F1?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.linkedin.com/company/qscosmo"><img src="https://img.shields.io/badge/LinkedIn-QSCOSMO-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.instagram.com/qscosmo/"><img src="https://img.shields.io/badge/Instagram-@qscosmo-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <a href="mailto:destek@qscosmo.com"><img src="https://img.shields.io/badge/Email-destek%40qscosmo.com-14B8A6?style=flat-square&logo=maildotru&logoColor=white" alt="Email" /></a>
</p>

---

<div align="center">
  <sub>© 2026 QSCOSMO — All rights reserved. Source code is proprietary; this repository serves as the public showcase and community feedback hub.</sub>
</div>
