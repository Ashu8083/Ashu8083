<div align="center">
  <a href="https://github.com/Ashu8083">
    <img src="assets/github-cover.svg" width="100%" alt="Asutosh Gouda — Animated Sunset Valley GitHub Cover" />
  </a>

  <br /><br />

  <h1 align="center">Asutosh Gouda</h1>

  <p align="center">
    <strong>Backend Engineer &nbsp;·&nbsp; Python (FastAPI) &nbsp;·&nbsp; Java 17 (Spring Boot 3) &nbsp;·&nbsp; Distributed Systems</strong>
    <br />
    <sub>Bengaluru, India &nbsp;·&nbsp; 1+ Yr Production Systems &nbsp;·&nbsp; 45+ Live REST APIs</sub>
  </p>

  <p align="center">
    <a href="https://www.linkedin.com/in/asutosh-gouda">
      <img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" height="30" alt="LinkedIn" />
    </a>
    &nbsp;
    <a href="https://leetcode.com/u/asutosh_83/">
      <img src="https://img.shields.io/badge/LeetCode-0D1117?style=for-the-badge&logo=leetcode&logoColor=FFA116" height="30" alt="LeetCode" />
    </a>
    &nbsp;
    <a href="mailto:asutosh.gouda22@gmail.com">
      <img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=EA4335" height="30" alt="Email" />
    </a>
  </p>
</div>

---

### Summary

Backend Developer focused on hardened RESTful APIs, zero-trust authentication (`JWT rotation`, `OTP`, `RBAC`), and event-driven architectures across **Python (FastAPI)** and **Java 17 (Spring Boot 3)**. Proven track record migrating legacy monoliths with zero downtime and owning full-stack backend delivery, caching, database migrations, and containerized CI/CD pipelines.

---

### Work Experience

**Runamarga Private Limited** · *Bengaluru, India* · *June 2025 – Present*

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>Backend Developer — HRMS Core Platform</h4>
      <p><em>May 2026 – Present (Promoted)</em></p>
      <ul>
        <li>Own end-to-end backend delivery of <strong>45+ production REST APIs</strong> spanning workforce records, biometric attendance, leave pipelines, auth, and RBAC.</li>
        <li>Engineered <strong>JWT access/refresh token rotation</strong>, <strong>OTP verification</strong>, and granular <strong>RBAC</strong> across Admin, HR, Manager, and Employee roles.</li>
        <li>Automated rule-driven approval workflows (multi-hop chains, half-day &amp; conflict checks, auto-escalations), removing manual HR triage.</li>
        <li>Added <strong>Redis caching</strong> on heavy reads, zero-downtime <strong>Alembic</strong> migrations, structured logging, and Ubuntu deployments with <strong>Docker, Nginx &amp; GitHub Actions</strong>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Backend Developer — CRM Core Migration</h4>
      <p><em>June 2025 – Mar 2026</em></p>
      <ul>
        <li>Led backend re-architecture of the live CRM system from legacy <strong>Laravel (PHP)</strong> to <strong>FastAPI (Python)</strong> with zero downtime and zero data loss.</li>
        <li>Replaced stateful server sessions with stateless token authentication, rotating refresh keys, and OTP verification.</li>
        <li>Handled production cutover stabilization alongside client and product teams, resolving live API and business-rule edge cases.</li>
      </ul>
    </td>
  </tr>
</table>

---

### Featured Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>DashMate — Delivery Management Platform</h4>
      <p>
        <img src="https://img.shields.io/badge/Java_17-0D1117?style=flat-square&logo=openjdk&logoColor=F89820" alt="Java 17" />
        <img src="https://img.shields.io/badge/Spring_Boot_3.3-0D1117?style=flat-square&logo=springboot&logoColor=6DB33F" alt="Spring Boot" />
        <img src="https://img.shields.io/badge/Kafka-0D1117?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
        <img src="https://img.shields.io/badge/Redis_GEO-0D1117?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis GEO" />
        <img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
      </p>
      <ul>
        <li>Modular <strong>Spring Modulith</strong> backend decoupling order ingestion from courier dispatch over <strong>Apache Kafka</strong>.</li>
        <li>In-memory live rider triangulation with <strong>Redis GEO</strong> paired with real-time <strong>WebSocket</strong> tracking streams.</li>
        <li>Secured via <strong>Spring Security, JWT &amp; RBAC</strong>; schema versioned with <strong>Flyway</strong> and tested with <strong>JUnit 5 &amp; Mockito</strong>.</li>
        <li>Instrumented with <strong>Spring Actuator, Micrometer, Prometheus, Grafana &amp; Loki</strong> in Docker Compose.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>SmartBite — AI Bio-Label Food Scanner</h4>
      <p><em>Oct 2025 – Apr 2026</em></p>
      <p>
        <img src="https://img.shields.io/badge/Spring_Boot-0D1117?style=flat-square&logo=springboot&logoColor=6DB33F" alt="Spring Boot" />
        <img src="https://img.shields.io/badge/Mistral_LLM-0D1117?style=flat-square&logoColor=white" alt="Mistral LLM" />
        <img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/Redis-0D1117?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
        <img src="https://img.shields.io/badge/Firebase_FCM-0D1117?style=flat-square&logo=firebase&logoColor=FFCA28" alt="Firebase" />
      </p>
      <ul>
        <li>Backend lead for an Android + Spring Boot scanner decoding packaged food labels via <strong>OCR &amp; barcode telemetry</strong>.</li>
        <li>Integrated <strong>Mistral LLM</strong> to evaluate raw chemical/ingredient lists against user dietary profiles.</li>
        <li>Indexed SKU records in <strong>PostgreSQL (JPA/Hibernate)</strong> with <strong>Redis</strong> caching for sub-second repeat lookups.</li>
        <li>Protected endpoints with <strong>JWT auth</strong> and delivered real-time safety push alerts via <strong>Firebase FCM</strong>.</li>
      </ul>
    </td>
  </tr>
</table>

**AI Avatar Teacher** · *2nd Place — University-Level AI Hackathon, GIET University*
Built an interactive AI tutor in Python grounding LLM explanations directly in active course syllabi with low-latency student Q&A resolution.

---

### Technical Skills

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <p>
        <strong>Languages &amp; Frameworks</strong><br />
        <img src="https://skillicons.dev/icons?i=java,spring,kotlin,python,fastapi" height="34" alt="Java, Spring Boot, Kotlin, Python, FastAPI" /><br />
        <sub>Python · Java 17 · SQL · FastAPI · Spring Boot 3 · Spring MVC · Spring Modulith · Pydantic · OpenAPI</sub>
      </p>
      <p>
        <strong>Data &amp; Event Streaming</strong><br />
        <img src="https://skillicons.dev/icons?i=postgres,redis,kafka" height="34" alt="PostgreSQL, Redis, Kafka" /><br />
        <sub>PostgreSQL · MySQL · MongoDB · Redis (Cache &amp; GEO) · Apache Kafka · WebSockets · SQLAlchemy · Hibernate · Alembic · Flyway</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <p>
        <strong>Infra, CI/CD &amp; Observability</strong><br />
        <img src="https://skillicons.dev/icons?i=docker,firebase,prometheus,grafana,loki" height="34" alt="Docker, Firebase, Prometheus, Grafana, Loki" /><br />
        <sub>Docker &amp; Compose · GitHub Actions · Nginx · Ubuntu/Linux · Prometheus · Grafana · Loki · Micrometer · JUnit 5 · Mockito</sub>
      </p>
      <p>
        <strong>Security &amp; Architecture</strong><br />
        <sub>Spring Security · JWT Access/Refresh Rotation · OTP Verification · Permission-Based RBAC · Event-Driven &amp; Modular Design</sub>
      </p>
    </td>
  </tr>
</table>

---

### Education & Honors

- **B.Tech in Computer Science & Engineering** — GIET University, Gunupur, Odisha (*2026*)
- **2nd Place** — GIET University AI Hackathon (AI Avatar Teacher)

---

<div align="center">
  <sub><a href="mailto:asutosh.gouda22@gmail.com">asutosh.gouda22@gmail.com</a> · <a href="https://www.linkedin.com/in/asutosh-gouda">LinkedIn</a> · <a href="https://github.com/Ashu8083">GitHub</a> · Bengaluru, India</sub>
</div>
