# Eduardo Jurado

**Software Engineer · .NET, C#, Rust & SQL Server · Application Security · Open Source**

I develop enterprise software, automate processes and integrate systems, treating security as part of development. I also contribute to production open source projects: **52 merged pull requests**, 37 of them in [Elsa Workflows](https://github.com/elsa-workflows/elsa-core), a workflow engine for .NET.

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

**52 pull requests merged and 5 open**, as of December 29, 2026.

| Project | What it is | Merged | Open |
|---|---|:---:|:---:|
| [Elsa Workflows](https://github.com/elsa-workflows/elsa-core) | Workflow engine for .NET | **37** | 3 |
| [Claupet](https://github.com/darrenarauz21/claupet) | Desktop app for working with several coding agents | **8** | – |
| [D-NvrVisorHD](https://github.com/007UnknownUsername77/D-NvrVisorHD) | Camera and NVR viewer | **2** | – |
| [Esclusas](https://github.com/enderyun/esclusas) | Civic registry of data breaches affecting people in Panama | **5** | – |
| [ASP.NET Core](https://github.com/dotnet/aspnetcore) | Microsoft's web framework for .NET | – | 1 |
| [GLPI](https://github.com/glpi-project/glpi) | IT service management platform | – | 1 |

### Elsa Workflows

| Area | Highlights |
|---|---|
| **Security** | Production servers fail fast at startup instead of booting with the placeholder Identity signing key ([#9204](https://github.com/elsa-workflows/elsa-core/pull/9204)) |
| **Multi-tenancy** | EF Core rejects tenant IDs that would cross tenant boundaries ([#9210](https://github.com/elsa-workflows/elsa-core/pull/9210))<br/>One tenant's HTTP cache eviction no longer invalidates the others ([#9545](https://github.com/elsa-workflows/elsa-core/pull/9545))<br/>Consistent tenant IDs across MassTransit, Hangfire and Quartz ([#9205](https://github.com/elsa-workflows/elsa-core/pull/9205)) |
| **Architecture** | Decision record for tenant-agnostic triggers, timers, cron and recovery ([#9239](https://github.com/elsa-workflows/elsa-core/pull/9239)) |
| **Backend & data** | Retry-safe MySQL migrations ([#9177](https://github.com/elsa-workflows/elsa-core/pull/9177))<br/>Missing endpoints mapped on shell hosts ([#9578](https://github.com/elsa-workflows/elsa-core/pull/9578)) |
| **React Studio** | HTTP status codes shown as ports and branches ([#9581](https://github.com/elsa-workflows/elsa-core/pull/9581))<br/>Activities can be added with the keyboard ([#9556](https://github.com/elsa-workflows/elsa-core/pull/9556)) |
| **CI & tooling** | Enforced publish order for Studio packages ([#9248](https://github.com/elsa-workflows/elsa-core/pull/9248))<br/>Failed test runs upload their results ([#9563](https://github.com/elsa-workflows/elsa-core/pull/9563)) |

<details>
<summary><b>All 37 merged pull requests</b></summary>

**Security, secrets & multi-tenancy** (8)

- [#9204](https://github.com/elsa-workflows/elsa-core/pull/9204) Production servers fail fast at startup instead of booting with the placeholder Identity signing key
- [#9562](https://github.com/elsa-workflows/elsa-core/pull/9562) The missing encryption key error explains how to configure it
- [#9571](https://github.com/elsa-workflows/elsa-core/pull/9571) Studio shows the server's reason when a secrets request fails
- [#9210](https://github.com/elsa-workflows/elsa-core/pull/9210) EF Core stamps the ambient tenant and rejects IDs that would cross tenant boundaries
- [#9545](https://github.com/elsa-workflows/elsa-core/pull/9545) Evicting one tenant's HTTP workflow cache no longer invalidates the others
- [#9546](https://github.com/elsa-workflows/elsa-core/pull/9546) Tenants can be looked up by ID while initial activation is still running
- [#9205](https://github.com/elsa-workflows/elsa-core/pull/9205) Consistent tenant ID access across MassTransit, Hangfire and Quartz
- [#9239](https://github.com/elsa-workflows/elsa-core/pull/9239) Architecture Decision Record for tenant-agnostic triggers, timers, cron and recovery

**Backend & data** (6)

- [#9177](https://github.com/elsa-workflows/elsa-core/pull/9177) Retry-safe MySQL migrations without unsupported `SIGNAL` statements
- [#9549](https://github.com/elsa-workflows/elsa-core/pull/9549) Correct totals in paginated in-memory label queries
- [#9578](https://github.com/elsa-workflows/elsa-core/pull/9578) Labels, tenant management and JavaScript endpoints mapped on shell hosts
- [#9579](https://github.com/elsa-workflows/elsa-core/pull/9579) Only the features a shell enabled are reported as installed
- [#9157](https://github.com/elsa-workflows/elsa-core/pull/9157) Nested generic activity types are described without throwing
- [#9580](https://github.com/elsa-workflows/elsa-core/pull/9580) Unused ElsaScript and expression types marked obsolete

**React Studio: designer** (8)

- [#9581](https://github.com/elsa-workflows/elsa-core/pull/9581) HTTP activities' status codes shown as ports and branches
- [#9576](https://github.com/elsa-workflows/elsa-core/pull/9576) Data-usage hints respect variable scopes
- [#9533](https://github.com/elsa-workflows/elsa-core/pull/9533) Unique names when pasting several activities at once
- [#9559](https://github.com/elsa-workflows/elsa-core/pull/9559) Expression switcher names the current syntax
- [#9552](https://github.com/elsa-workflows/elsa-core/pull/9552) Toolbox opens with the Primitives category expanded
- [#9558](https://github.com/elsa-workflows/elsa-core/pull/9558) Workflow runtime strategies moved under an advanced section
- [#9573](https://github.com/elsa-workflows/elsa-core/pull/9573) Save button separated from the save status
- [#9547](https://github.com/elsa-workflows/elsa-core/pull/9547) Save-as action labeled as a copy

**React Studio: accessibility & usability** (6)

- [#9556](https://github.com/elsa-workflows/elsa-core/pull/9556) Keyboard users can add activities from the toolbox
- [#9551](https://github.com/elsa-workflows/elsa-core/pull/9551) Visible focus indicator on the designer canvas
- [#9561](https://github.com/elsa-workflows/elsa-core/pull/9561) Larger port add buttons, shown on focus and touch
- [#9557](https://github.com/elsa-workflows/elsa-core/pull/9557) Shortcut labels show the current platform's keys
- [#9560](https://github.com/elsa-workflows/elsa-core/pull/9560) Empty workflow lists and searches offer a next step
- [#9553](https://github.com/elsa-workflows/elsa-core/pull/9553) Connected server URL shown on small sign-in screens

**CI, testing & documentation** (9)

- [#9248](https://github.com/elsa-workflows/elsa-core/pull/9248) Studio WASM package published and verified before the React package
- [#9563](https://github.com/elsa-workflows/elsa-core/pull/9563) One trx file per test project, so failed runs upload results
- [#9272](https://github.com/elsa-workflows/elsa-core/pull/9272) Platform-independent package ordering
- [#9555](https://github.com/elsa-workflows/elsa-core/pull/9555) Local sources bundled when building on Windows
- [#9568](https://github.com/elsa-workflows/elsa-core/pull/9568) Removed a racy assertion from the drain test
- [#9569](https://github.com/elsa-workflows/elsa-core/pull/9569) SQLite file released before it is deleted in tests
- [#9570](https://github.com/elsa-workflows/elsa-core/pull/9570) Redundant ElsaScript and JavaScript tests consolidated
- [#9554](https://github.com/elsa-workflows/elsa-core/pull/9554) ElsaScript README rewritten to match the Parlot-based parser
- [#9572](https://github.com/elsa-workflows/elsa-core/pull/9572) Stale README claims and links fixed after the repository relocation

</details>

### Claupet

Contributor with write access to this project by Darren Araúz.

- [#259](https://github.com/darrenarauz21/claupet/pull/259) Several sessions can save at once without losing changes: cross-process lock and atomic file replacement
- [#288](https://github.com/darrenarauz21/claupet/pull/288) Keeps Claude Code up to date and shows new models in the menus
- [#287](https://github.com/darrenarauz21/claupet/pull/287) Tests wait for the expected result instead of a fixed time, so they stop failing on busy machines
- [#260](https://github.com/darrenarauz21/claupet/pull/260) Exported HTML and PDF files render their diagrams offline
- [#284](https://github.com/darrenarauz21/claupet/pull/284) Resizable file view in the Terminal that remembers its size
- [#285](https://github.com/darrenarauz21/claupet/pull/285) One shared search field across all views
- [#261](https://github.com/darrenarauz21/claupet/pull/261) Better contrast for placeholder text
- [#289](https://github.com/darrenarauz21/claupet/pull/289) Removed unused members and translations

### Esclusas

- [#12](https://github.com/enderyun/esclusas/pull/12) Guide for people affected by a breach, case tracking, sectors and annual report
- [#15](https://github.com/enderyun/esclusas/pull/15) Explains what a breach notice must say under Panamanian regulation
- [#16](https://github.com/enderyun/esclusas/pull/16) Letter template to ask an entity about an incident
- [#17](https://github.com/enderyun/esclusas/pull/17) Guide for entities that suffer a breach
- [#18](https://github.com/enderyun/esclusas/pull/18) Personal list of entities to follow

### D-NvrVisorHD

- [#2](https://github.com/007UnknownUsername77/D-NvrVisorHD/pull/2) Interface redesign: five themes, responsive sidebar and a reworked live view
- [#3](https://github.com/007UnknownUsername77/D-NvrVisorHD/pull/3) Camera labels, recording panels and a wide-screen layout

### Under review

- **ASP.NET Core** [#70109](https://github.com/dotnet/aspnetcore/pull/70109): owner-only permissions for `user-jwts` signing key files on Unix.
- **GLPI** [#26151](https://github.com/glpi-project/glpi/pull/26151): planning iCal export links use the authenticated user's token instead of `token=null`.
- **Elsa Workflows** [#9209](https://github.com/elsa-workflows/elsa-core/pull/9209): HTTP 401 instead of 200 for invalid credentials.
- **Elsa Workflows** [#9575](https://github.com/elsa-workflows/elsa-core/pull/9575): remaining GitHub Actions pinned to full commit SHAs.
- **Elsa Workflows** [#9577](https://github.com/elsa-workflows/elsa-core/pull/9577): Object and Json expressions use the host's serializer options.

[See all my pull requests on GitHub →](https://github.com/search?q=author%3Aedu-lvc+type%3Apr+is%3Apublic&type=pullrequests)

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
