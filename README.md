# Eduardo Jurado

**Software Engineer · .NET, C#, Rust & SQL Server · Application Security · Open Source**

I develop enterprise software, automate processes and integrate systems, treating security as part of development. I also contribute to production open source projects: **17 pull requests merged into [Elsa Workflows](https://github.com/elsa-workflows/elsa-core)**, a workflow engine for .NET.

<p>
  <a href="https://eduardo-felipe-jurado.amplify.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-FF9900?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/eduardo-felipe-jurado-ramos-a3b143251/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:eduardoj2056@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

📍 Panama (GMT-5), available for remote work · 🗣️ Spanish (native), English (technical)
💼 Open to backend, full-stack and security-focused roles

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,rust,tauri,ts,react,nextjs,py,java,spring&perline=10" alt="C#, .NET, Rust, Tauri, TypeScript, React, Next.js, Python, Java, Spring" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,azure,aws,docker,githubactions,linux,windows,git,github&perline=10" alt="PostgreSQL, MySQL, Azure, AWS, Docker, GitHub Actions, Linux, Windows, Git, GitHub" />
</p>

---

## About

- **3+ years** building enterprise software in the agro-industrial sector: a sugar harvest weighing application (Rust, Tauri, SQL Server), a sugarcane data recording system and a hauliers' payroll system (Microsoft Fabric).
- **Final-year B.Sc. in Cybersecurity** student at Universidad Tecnológica de Panamá.
- **One year developing with AI agents** (Claude Code, OpenCode, Orca). I define the architecture, review the code before it is integrated and validate it with tests.

---

## Featured Projects

### [Marcalia](https://github.com/edu-lvc/marcalia)
`Rust` `Tauri 2` `TypeScript` `SQL Server`

<a href="https://github.com/edu-lvc/marcalia"><img src="https://raw.githubusercontent.com/edu-lvc/marcalia/main/docs/exito.png" alt="Marcalia showing a recorded entry" width="560" /></a>

Attendance kiosk for Windows. Employees scan their badge, the app shows their photo and saves the entry to SQL Server. It reports success only once the database confirms the record, and protects its settings with an Argon2id-hashed PIN.

### [SecureFlow](https://github.com/edu-lvc/SecureFlow)
`Python` `ASP.NET Core` `GitHub Actions`

Security tool for AI coding agents. It checks the repository for the controls an agent claims to have applied, with mappings to CWE and OWASP, and never reports an unproven control as secure. It also audits pfSense configurations.

### [Portfolio](https://github.com/edu-lvc/portafolio)
`Next.js` `React` `TypeScript` `Tailwind CSS` `AWS Amplify`

My bilingual (English / Spanish) site: [eduardo-felipe-jurado.amplify.app](https://eduardo-felipe-jurado.amplify.app/).

### Panama Fuel Prices API *(in development)*
Structured public API for Panama's official fuel prices, which are currently spread across sources that are hard to consume.

---

## Open Source Contributions

### Elsa Workflows · 17 merged

| Area | Highlights |
|---|---|
| **Security** | Production servers fail fast at startup instead of booting with the placeholder Identity signing key ([#9204](https://github.com/elsa-workflows/elsa-core/pull/9204)) |
| **Multi-tenancy** | EF Core rejects tenant IDs that would cross tenant boundaries ([#9210](https://github.com/elsa-workflows/elsa-core/pull/9210))<br/>One tenant's HTTP cache eviction no longer invalidates the others ([#9545](https://github.com/elsa-workflows/elsa-core/pull/9545))<br/>Tenants can be looked up by ID while initial activation is still running ([#9546](https://github.com/elsa-workflows/elsa-core/pull/9546))<br/>Consistent tenant IDs across MassTransit, Hangfire and Quartz ([#9205](https://github.com/elsa-workflows/elsa-core/pull/9205)) |
| **Architecture** | Decision record for tenant-agnostic triggers, timers, cron and recovery ([#9239](https://github.com/elsa-workflows/elsa-core/pull/9239)) |
| **Data** | Retry-safe MySQL migrations ([#9177](https://github.com/elsa-workflows/elsa-core/pull/9177))<br/>Correct totals in paginated in-memory label queries ([#9549](https://github.com/elsa-workflows/elsa-core/pull/9549)) |
| **Studio & accessibility** | Visible focus indicator on the React designer canvas ([#9551](https://github.com/elsa-workflows/elsa-core/pull/9551)) |
| **CI & tooling** | Enforced publish order for Studio packages ([#9248](https://github.com/elsa-workflows/elsa-core/pull/9248))<br/>Platform-independent package validation ([#9272](https://github.com/elsa-workflows/elsa-core/pull/9272)) |

[See all my Elsa pull requests →](https://github.com/elsa-workflows/elsa-core/pulls?q=is%3Apr+author%3Aedu-lvc)

### Claupet · 3 merged

Contributor with write access to [Claupet](https://github.com/darrenarauz21/claupet), a desktop app by Darren Araúz for working with several coding agents. I added safe saving from concurrent sessions ([#259](https://github.com/darrenarauz21/claupet/pull/259)), offline diagrams in exported files ([#260](https://github.com/darrenarauz21/claupet/pull/260)) and more readable placeholder text ([#261](https://github.com/darrenarauz21/claupet/pull/261)).

### Under review

- **ASP.NET Core** [#70109](https://github.com/dotnet/aspnetcore/pull/70109): owner-only permissions for `user-jwts` signing key files on Unix.
- **GLPI** [#26151](https://github.com/glpi-project/glpi/pull/26151): planning iCal export links use the authenticated user's token instead of `token=null`.
- **Elsa Workflows** [#9209](https://github.com/elsa-workflows/elsa-core/pull/9209): HTTP 401 instead of 200 for invalid credentials.

---

## Tech Stack

| Area | Technologies |
|---|---|
| **Development** | C#, .NET, ASP.NET Core, Entity Framework Core, VB.NET, Rust, Tauri, TypeScript, JavaScript, React, Next.js, Python, Java / Spring |
| **Mobile** | .NET MAUI, Xamarin, Android SDK, NFC |
| **Architecture** | REST APIs, MVC / MVVM, SOLID, multi-tenancy, ADRs |
| **Data** | SQL Server, Azure SQL, PostgreSQL, MySQL / MariaDB, SQLite, Power BI, Microsoft Fabric |
| **Cloud & DevOps** | Azure, Azure DevOps, AWS Amplify, Docker, GitHub Actions, CI/CD |
| **Security** | Secure development, threat modeling, OWASP / CWE, hardening, auditd, Fortinet, Wireshark |
| **Infrastructure** | Windows Server, Linux, Active Directory, VMware, pfSense, Zabbix, GLPI |
| **Automation** | Power Automate, Power Apps, AppSheet, n8n |
| **AI-assisted development** | Claude Code, OpenCode, Orca |

---

## Education & Certifications

**B.Sc. in Cybersecurity**, Universidad Tecnológica de Panamá (final year)

**Certifications**
- Fortinet NSE 3, NSE 2 and Certified Fundamentals in Cybersecurity
- Oracle Cloud Infrastructure 2025 Certified Foundations Associate
- Oracle Cloud Data Management 2023 Certified Foundations Associate

<details>
<summary><b>Courses</b></summary>

- SOC Analyst Level 1 Bootcamp (v6), ComunidadDOJO
- LFD121: Developing Secure Software, The Linux Foundation
- Ethical Hacker and Junior Cybersecurity Analyst Career Path, Cisco Networking Academy
- Back End Development (Java / Spring), Oracle Next Education
- Google IT Support Professional Certificate, Coursera

</details>
