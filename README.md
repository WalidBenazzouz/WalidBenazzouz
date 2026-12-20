![Walid Benazzouz — Data Engineer in Casablanca, Morocco. Full-stack development and applied AI.](wb-cover-ivory.svg)

<p align="center">
<a href="https://www.linkedin.com/in/walid-ben-azzouz/"><strong>LinkedIn ↗</strong></a>　 · 　<a href="#experience">Experience</a>　 · 　<a href="#projects">Projects</a>　 · 　<a href="#toolkit">Toolkit</a>　 · 　<a href="#education">Education</a>　 · 　<a href="#after-hours">After hours</a>
</p>

I’m **Walid**, a Data Engineer at **Crédit du Maroc**. I started by building software to catch accounting errors before they entered the processing chain. Today I run that chain end to end.

One question connects my work in banking and applied AI. **Can someone trace the result back to its source?** For an accountant, that might mean finding the file behind a rejected entry. For a traveller, it means knowing which airline information supports an answer.

## Experience

![Crédit du Maroc · Data Engineer · September 2026 to present. End-to-end accounting, ETL and reporting.](wb-data-ivory.svg)

<details>
<summary><strong>Inside the role</strong>　 /　 From scheduled jobs to business reports</summary>

I coordinate several data projects and supervise scheduled ETL jobs. When two totals disagree, I need to distinguish a file delivery issue from a transformation error or a mismatch in the underlying records.

| Area | My work |
|---|---|
| Accounting operations | Oversee the processing chain and follow the data through to accounting outputs. |
| Integration | Monitor ETL jobs and work with SAP Data Services and Oracle Data Integrator. |
| Reconciliation | Tune SQL queries and improve the reliability of contract-level matching. |
| Reporting | Improve the quality of the data used by business teams. |

**Environment**　 Temenos T24 · Oracle GL · DBeaver · SQL · SAP BusinessObjects

</details>

![Crédit du Maroc · Full-stack engineering internship · March to August 2026. Accounting entry validation and duplicate detection.](wb-cre-ivory.svg)

<details>
<summary><strong>Final-year project</strong>　 /　 What happens to a rejected accounting entry?</summary>

I designed and developed a full-stack platform for **comptes rendus d’écriture (CRE)**, the files that carry accounting entries upstream of the accounting chain.

1. **Recognise the file.** A configurable catalogue describes the layout, fields and business keys of each format.
2. **Check the records.** Batch processing separates valid entries from anomalies and compares suspected duplicates with their reference records.
3. **Explain the exception.** Operators can review rejected entries, supporting documents, comments and decisions.
4. **Trace the run.** The interface shows processing progress, volumes and history. Original files remain associated with their results.

**Implementation**　 Java · Spring Boot · Spring Batch · Oracle · React 18 · REST APIs

</details>

![Royal Air Maroc · Generative AI and backend internship · June to August 2025. Travel assistance in four languages.](wb-air-ivory.svg)

<details>
<summary><strong>Behind the assistant</strong>　 /　 One knowledge base, four languages</summary>

I built a retrieval-augmented assistant for questions about flights, bookings and airline services in **Arabic, French, English and Spanish**.

![Retrieval pipeline from document chunks to a grounded answer](wb-rag-ivory.svg)

The backend retrieved relevant passages before generating a response. I also built the administration interface for managing content and added authentication, role-based permissions and audit logs.

**Implementation**　 Python · FastAPI · LangChain · Groq · React · Vite

</details>

![T-MAN Holding · Cybersecurity internship · July 2024. Infrastructure audit, firewall and backup automation.](wb-audit-ivory.svg)

<details>
<summary><strong>Infrastructure work</strong>　 /　 From assessment to recovery</summary>

I reviewed existing systems, assessed infrastructure risks and documented the changes needed to address them. I also helped deploy a next-generation firewall and automate backups.

</details>

## Projects

![WeSelia, TeachMe, pneumonia detection and a cinema management platform](wb-projects-ivory.svg)

<details>
<summary><strong>WeSelia</strong>　 /　 Why did this candidate match?</summary>

A matching score is only useful if a recruiter or candidate can understand it. WeSelia compares the language of a résumé with the requirements of a job description and explains the resulting compatibility score.

</details>

<details>
<summary><strong>TeachMe</strong>　 /　 A shared space for students and tutors</summary>

A tutoring platform connecting learners and teachers. I worked across a React interface, a Spring Boot backend and Firebase services.

</details>

<details>
<summary><strong>Computer vision &amp; cinema</strong>　 /　 Two different ways to work with data</summary>

**Chest X-ray classification** explores how a convolutional neural network classifies radiographs using Python, TensorFlow and Keras. This was a learning project, with no clinical use implied.

**Cinema management** combines booking workflows, administration and a sales dashboard in an ASP.NET MVC application written in C#.

</details>

## Toolkit

![Java, Spring, Python, FastAPI, PostgreSQL, Oracle, MySQL, Kafka, React, Angular, TypeScript, TensorFlow, Docker, Kubernetes, Git and GitHub Actions](wb-tools.svg)

<details>
<summary><strong>Engineering notes</strong>　 /　 Batch processing, event streams and retrieval</summary>

| What I’m building | Tools I reach for |
|---|---|
| File validation and reconciliation | Spring Batch, SQL, Oracle, SAP Data Services |
| Event-driven services | Kafka Streams, Spring Cloud Stream |
| Document assistants | Spring AI, LangChain, FastAPI, Telegram |
| Web applications | React, Angular, TypeScript, Spring Boot |
| Build and delivery | Git, Docker, Kubernetes, GitHub Actions |

I also maintain a small version tracker that checks Maven Central, distinguishes patch updates from major upgrades and updates its report only when something changes.

</details>

## Education

![Université Côte d’Azur, EMSI Casablanca and Lycée Yassamine](wb-school-ivory.svg)

<details>
<summary><strong>Degrees, certifications &amp; languages</strong>　 /　 English · Français · العربية · Deutsch</summary>

**Université Côte d’Azur** · Master 2 MIAGE IA² — Applied Artificial Intelligence, 2025–2026  
**EMSI Casablanca** · Computer Science and Networks, MIAGE engineering programme, 2025–2026 · Integrated preparatory studies, 2021–2024  
**Lycée Yassamine** · Scientific Baccalaureate, French option, 2021

| Certifications and coursework | Institution |
|---|---|
| Oracle APEX Cloud Developer | Oracle |
| Docker and Kubernetes | IBM |
| Python | University of Michigan |
| Java and object-oriented programming | University of Pennsylvania |
| SQL | University of Colorado Boulder |
| Software engineering | Hong Kong University |

**Languages**　 Arabic · Native　 /　 French · C2　 /　 English · C1　 /　 German · A1

</details>

## After hours

![Animated SQL debugging sketch. A join doubles the row count and a pixel robot chases a bug.](wb-shell-ivory.svg)

**A tiny SQL puzzle**　 One contract has three payments and two adjustments. You join both tables to the contract on its ID. How many rows do you get?

<details>
<summary><strong>Run the query ↵</strong></summary>

**Six.** Each payment pairs with both adjustments. Summing payments now counts each one twice. Summing adjustments counts each one three times.

Aggregate each table by contract first, then join the two results. A final DISTINCT can hide symptoms and still leave the totals wrong.

</details>

![Animated data streams](wb-end.svg)

<p align="center"><strong>Working on data quality, backend systems or retrieval?</strong>　<a href="https://www.linkedin.com/in/walid-ben-azzouz/">Connect on LinkedIn ↗</a></p>
<p align="center"><sub>Technology icons by <a href="https://devicon.dev/">Devicon</a> · Diagrams are illustrative.</sub></p>
