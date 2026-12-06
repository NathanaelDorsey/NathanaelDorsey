# Nathanael M. Dorsey

**MS Cyber & Information Security** (3.54 GPA) • St. John's University — *Expected May 2026*  
**BS Computer Science, Cyber Security Systems** (2.97 GPA) • St. John's University — *May 2024*  
📍 New York, NY | 📧 nathanaeldorsey@gmail.com | [LinkedIn](https://www.linkedin.com/in/nathanael-d-379779212/) | [GitHub](https://github.com/NathanaelDorsey)

---

## 🎯 Target Roles
Software Engineer (Java) • AI Security Engineer • Web Application Security Engineer • Cloud Security Engineer

---

## 🚀 Featured Projects

### [StormMarket](https://github.com/NathanaelDorsey/stormmarket) — Production-Grade Spring Boot E-Commerce Platform
**Java 25 • Spring Boot 4.1 • React 18 + Vite + TypeScript • MySQL • Flyway • Testcontainers**
- JWT access tokens (1hr, Bearer) + httpOnly refresh cookies (30d) with auto-refresh interceptor
- Spring Security + OAuth2 Resource Server, role-based auth (ADMIN/USER), public GET for catalog
- Environment profiles: local/demo/prod/test with profile-specific Flyway seeds (prod blocks V99 seed)
- 188 tests: JUnit 5, Spring Test, Testcontainers MySQL, jqwik property-based; JaCoCo 56%/40%/58%
- Static analysis: SpotBugs (0), FindSecBugs (0), Spotless (Palantir Format), CodeRabbit AI PR review
- CI/CD: GitHub Actions — Maven verify, Postman (21 req/48 assertions), Docker multi-stage, Nginx, smoke tests
- Observability: 112 Micrometer metrics (14 custom), Prometheus, 9 Actuator endpoints
- React 18 + Vite + TypeScript frontend with TanStack Query, openapi-fetch, CSS variables design system

### [Mobile Browser Security Capstone](https://github.com/NathanaelDorsey/stormmarket) — CYB 790 Fall 2025
**PRISMA Systematic Review • 20 Android Browsers • MobSF/JADX-GUI/Burp Suite/ADB • OWASP MASVS**
- **Team Captain (Methodology ×4 weeks) + M8 Security Misconfigurations Lead** (95% browsers affected)
- Built MobSF static analysis pipeline for 20 APKs; eliminated 22 false-positive SQLi findings via JADX-GUI manual review
- PRISMA search: 215 apps → 160 deduped → 50 screened → 20 final (Google Play + APKPure)
- Key findings: Janus vuln (35%), debuggable builds, unsafe WebView, 126 M9 storage issues, weak crypto (SHA-1/MD5)
- Co-authored 34-page IEEE paper (40 refs) mapped to OWASP Mobile Top 10 (M4,M5,M6,M8,M9,M10) + CWE

### [custom_ai.nvim](https://github.com/NathanaelDorsey/custom_ai.nvim) — Local LLM Integration for Neovim
**Lua • llama.cpp • blink.cmp**
- Auto-detects running model via `/v1/models`; model switching (kill old, start new, verify health)
- Vision support (LLaVA); message queue; read-only chat buffer; file-aware asking; code editing
- Inline AI completion via blink.cmp with project context (LSP + Treesitter)
- Container-aware: auto-starts podman/docker `llama-server`; local-only inference (no data leaves machine)

### [St. John's E-Commerce App](https://github.com/NathanaelDorsey/St.-Johns-E-Commerce-App)
**JavaFX • Java • MySQL** — Full-stack e-commerce: product listings, cart, transactions (3-person team)

### [BankingApplication](https://github.com/NathanaelDorsey/BankingApplication)
**Java** — Checking/savings accounts, custom exception handling, SecureAccountManager for sensitive data

---

## 🛠 Technical Skills

| Category | Tools & Technologies |
|----------|---------------------|
| **Languages** | Java (25/21), Python, JavaScript, TypeScript, SQL, Lua, HTML/CSS |
| **Java Ecosystem** | Spring Boot 4/3, Spring Security, Spring Data JPA, Flyway, Testcontainers, JUnit 5, jqwik, Lombok, Maven, Gradle |
| **Security** | Burp Suite, MobSF, JADX-GUI, Metasploit, Nmap, OpenVAS, Wireshark, Autopsy, Volatility, Recon-ng, OWASP MASVS/Top 10, CWE mapping |
| **Frontend** | React 18, Vite, TypeScript, TanStack Query, React Router v6, openapi-fetch, CSS Variables |
| **DevOps/Cloud** | Docker, Podman, docker-compose, GitHub Actions, Nginx, MySQL, H2, Flyway, Micrometer/Prometheus/Grafana |
| **AI/ML** | llama.cpp, local LLM inference, model switching, vision models (LLaVA), blink.cmp integration |
| **Methodologies** | PRISMA systematic review, OWASP MASVS/Mobile Top 10, false-positive reduction, secure SDLC, CI/CD |

---

## 🏆 Achievements

- **Capstone Leadership:** Team Captain for Methodology (4/14 weeks); led M8 analysis for 20 Android browsers
- **Published Research:** Co-authored 34-page IEEE-style paper (40 refs) via PRISMA + MobSF/JADX-GUI/Burp Suite
- **Static Analysis Pipeline:** Eliminated 22 spurious SQLi findings via manual JADX-GUI Java/Smali code review
- **Team Coordination:** Rotated team lead (Weeks 1,5,9,13); managed 6-person workload, LaTeX/Overleaf, COIL/VE international partners
- **Forensics & Pentesting:** Hands-on malware analysis (Autopsy, Volatility, VirusTotal); team penetration test with Recon-ng
- **Academic Trajectory:** 2.97 BS → 3.54 MS (ABET/NSA accredited); demonstrated mastery in graduate cybersecurity coursework

---

## 📚 Education

**St. John's University** — *ABET/NSA Accredited*
- **MS Cyber & Information Security** — Expected May 2026 | **GPA: 3.54**
- **BS Computer Science, Cyber Security Systems** — May 2024 | **GPA: 2.97**

**Relevant Coursework:** Digital Forensics, Network Security, Cryptography, Cyber Threat Detection, Secure Software Development, Data Structures, Software Engineering, Computer Networks, Database Management, Web Application Development

---

## 📫 Connect

- **GitHub:** [github.com/NathanaelDorsey](https://github.com/NathanaelDorsey)
- **LinkedIn:** [linkedin.com/in/nathanael-d-379779212](https://www.linkedin.com/in/nathanael-d-379779212/)
- **Email:** nathanaeldorsey@gmail.com

---

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=NathanaelDorsey&show_icons=true&theme=default&hide_border=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=NathanaelDorsey&layout=compact&theme=default&hide_border=true)