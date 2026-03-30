# DMITRII LEBEDEV

**Client-Server Technical Lead | Game Backend Architect | Senior Backend Engineer**
**.NET · Microsoft Orleans · Unity · Distributed Systems · GameDev**

andreevich.dmitry@gmail.com | [t.me/di_mi_no](https://t.me/di_mi_no) | [linkedin.com/in/dmitry-dev](https://www.linkedin.com/in/dmitry-dev) | [github.com/CoreGameIO/SharedMeta](https://github.com/CoreGameIO/SharedMeta) | Klaipeda, Lithuania

---

## SUMMARY

Client-server architect and technical lead with 20+ years in the game industry. Transitioned from client-side and gameplay engineering to distributed backend architecture, focusing on bridging the gap between client and server execution environments. Contributed to 10+ shipped titles across mobile, PC, and console platforms. Core specialty: scalable high-load backends (Microsoft Orleans), shared client-server logic, and LiveOps. 

Creator of **SharedMeta**, an open-source framework unifying C# domain logic execution across Unity clients and distributed Orleans backends.

**Core strengths:** distributed systems · LiveOps · cloud-native infrastructure · shared client-server logic · DSL & VM design · cross-team technical leadership · anti-cheat

---

## TECHNICAL SKILLS

- **Languages:** C#, C++, Python, Java, Scala
- **Frameworks & Platforms:** .NET 6/8, .NET Core, Microsoft Orleans, Unity3D, Blazor, Photon Quantum (prototype-level)
- **Cloud & Infrastructure:** AWS (Lambda, S3, CloudWatch, ECR, DynamoDB), Docker, Docker Swarm; familiar with Kubernetes migration patterns
- **Databases:** PostgreSQL, MongoDB, DynamoDB
- **Communication & Protocols:** REST, SignalR, UDP, NATS, custom binary protocols
- **CI/CD & DevOps:** Bitbucket Pipelines, GitLab Ci/Cd, Docker Swarm, AWS ECR, feature-branch environment deployment
- **Mobile Platforms:** Android, iOS (Unity3D)
- **Tools:** Cursor, Claude Code, Git, Subversion, Roslyn, YACC, LR1 grammar parsers
- **Concepts:** Virtual Actor Model, distributed state management, GaaS / LiveOps, anti-cheat & bot detection, security auditing, DSL & VM design, multithreading, ML (CUDA/GPU)

---

## EXPERIENCE

### Senior Backend Engineer
**Perfect Play** — Remote | Sep 2025 – Mar 2026

**Tech stack:** .NET, Microsoft Orleans, AWS (S3, EC2), Unity3D

- **Orleans Orchestration Rearchitecture:** Proposed and designed a rearchitecting of Microsoft Orleans orchestration: eliminating the Orleans Client layer to co-locate player grains within the same silo process as the player connection. This would reduce inter-process hops, enable full use of `[Immutable]` to eliminate redundant serialization/deserialization cycles, and was estimated to reduce EC2 hosting costs by **30–40%**.
- **State Persistence Optimization:** Migrated S3 state persistence from a read-then-write pattern to a single ETAG-based conditional write, eliminating race conditions between silos.
- **Desync Diagnostics:** Built tooling to diagnose state desyncs in shared C# code by replaying command batches and pinpointing exact execution divergence between client and server.
- **Service Refactoring:** Converted a profanity filter service from a sequential pipeline to a parallelized word-tree model, eliminating a single-threaded bottleneck.
- **Serialization Benchmarking:** Researched a migration to a new binary serialization library achieving **x2-x3 throughput improvement** in serialization and deserialization benchmarks.
- **Data Migration:** Implemented a low-impact background migration process to incrementally migrate stale user profiles whose data structure impeded codebase evolution - targeting a historical dataset of ~hundreds of thousands of pre-launch users without impacting live service load.

---

### Senior Backend Engineer
**Artstorm** — Remote | Feb 2025 – Aug 2025

Backend development and LiveOps for *Modern Warships* — a high-load PvP title with **500K+ DAU**.

**Tech stack:** C#, .NET 8, AWS (Lambda, S3, CloudWatch), PostgreSQL, Unity

- **GDPR & Analytics:** Designed an end-to-end GDPR data deletion workflow. Restructured analytics pipelines to decouple PII from abstracted telemetry data.
- **Bug Resolution:** Fixed a legacy batch-processing bug in the analytics event delivery system that caused silent data drops.
- **Infrastructure:** Automated deployment of isolated test servers for feature branches.
- **Anti-Cheat & Security:** Resolved critical network protocol vulnerabilities and added server-side data signature protection. Implemented a server-side heuristic behavior analysis system to detect bot farms and cheating patterns in real-time.
- **Game features:** Battle history functionality, new event types, GDPR user data deletion

---

### Senior Backend Engineer
**ShapesXR** — Remote | Mar 2022 – Jan 2025

Creation and collaboration platform for XR/metaverse content. Lead server-side engineer across the full product lifecycle.

**Tech stack:** C#, .NET 6–8, Microsoft Orleans, AWS, Docker Swarm, Bitbucket Pipelines, REST, SignalR, UDP, Unity

- Architected cloud-native infrastructure on AWS and Docker Swarm with automated CI/CD (Bitbucket Pipelines, AWS ECR).
- Deployed multi-environment topologies (Single-Tenancy/Multi-Tenancy) and isolated production from development clusters.
- Built a self-service payment integration (Stripe) and multi-provider authentication (Google OAuth, SSO).
- Developed internal admin panels using Blazor.
- Integrated new client-server communication protocols and conducted regular vulnerability scanning.

---

### Technical Lead
**Playkot** — Saint Petersburg, Russia (Remote from 2020) | May 2016 – Mar 2022

Technical lead on *Age of Magic* — a top-grossing mobile RPG.

**Tech stack:** Unity, C#, .NET Core, Microsoft Orleans, MongoDB, DynamoDB, NATS, Python, LR1 grammar parser

- **Mentorship & Leadership:** Mentored a team of 4 engineers through the global launch, conducting architectural code reviews.
- **Shared MetaLogic:** Built a unified C# codebase running on both Unity client and .NET server (authoritative), resolving state desyncs. Solo engineered the initial client architecture and meta-logic system for the first 8 months.
- **High-Load Architecture:** Delivered new game modes (Clan War, events) on Microsoft Orleans, supporting **20K+ CCU** and **100K DAU** via the Virtual Actor model.
- **Custom Battle Engine:** Developed a battle mechanics engine (DSL, LR1 parser, VM, visual authoring tools), allowing game designers to tweak balance without recompiling.
- Collaborated with game designers, artists, and QA to translate product requirements into engineered systems, delivering significant runtime performance improvements across releases.

---

## EARLY CAREER (2001 – 2016)

**Lead Game Engineer — JoyCraft Games** | Sep 2013 – May 2016
Led full engineering cycle and mentored developers on mobile games (Android, iOS): infrastructure, AI, physics, game logic. Stack: Unity3D, C#, C++, Java, Python.

**Lead Programmer / Programmer — Creat Studios** | Oct 2005 – Apr 2012
Shipped 7 games for PS2, PS3, PSP, PC. Led PSN titles (*Cuboid*, *Digger HD*) and PSN-to-mobile porting. Stack: C++, proprietary engine, Python, Java.

**R&D Engineer — Kavanga** | Jun 2012 – Aug 2013
Built a high-load DSP for ad networks and a user classification system using ML (GPU/CUDA). Stack: Scala, Java, C++, Python.

**Intern — Intel Labs** | Jan 2005 – Jul 2005
Compiler tooling for Flexible Communication Core. Stack: C++.

**Junior Programmer — Driver-Inter Ltd.** | Jan 2003 – Feb 2004
Visual effects development on the Alchemy game engine. Stack: C++.

**Junior Software Engineer — AstroSoft** | Oct 2001 – Dec 2002
Compiler toolset development. Redesigned visualization tools from O(n²) to **O(n) complexity**. Stack: C++, YACC, MFC.

---

## OPEN SOURCE

**SharedMeta Framework** | [github.com/CoreGameIO/SharedMeta](https://github.com/CoreGameIO/SharedMeta) | NuGet: CoreGame.SharedMeta
C#, Unity, Microsoft Orleans, Roslyn | 2022 – Present

An open-source framework solving state duplication in multiplayer game development: write domain logic once in C#, run it on the client (Unity), and scale it on distributed Orleans servers.

- Eliminates code duplication and sync drift between Unity client and .NET server.
- Enables game developers to iterate on meta-logic without touching server infrastructure.

---

## EDUCATION

**Bachelor of Science — Computer Science & Mathematics**
Peter the Great St. Petersburg Polytechnic University
*(Completed all coursework and examinations of the Master's program; degree awarded at Bachelor's level)*

---

## CERTIFICATIONS

- Product Management Based on Analytics