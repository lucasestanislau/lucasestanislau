<div align="center">

# 👋 Hi, I'm Lucas Vidoto Estanislau

### Java & Full Stack Software Engineer

*Building warehouse systems with Java & Kafka · 6+ years shipping enterprise software · Microservices · Data Pipelines · Cloud*

[💼 LinkedIn](https://www.linkedin.com/in/vidoto/) · [📧 Email](mailto:lucasvidoto17x@gmail.com) · [▶️ YouTube](https://www.youtube.com/channel/UCR7F3tsH4vBtmO2NQtPvEog)

</div>

---

## 👨‍💻 About Me

I'm a software engineer with **6+ years** of experience building commercial software for **logistics, finance, agribusiness and data management**. I like clean architecture, systems that handle real volume, and working closely with the people who use what I build.

| | |
|---|---|
| 🔭 **Now** | Building warehouse management software at **Lean Tech** (for TopHat Engineering) |
| 🧰 **Core stack** | Java · Spring Boot · React · Apache Kafka · PostgreSQL · GCP |
| 🌱 **Learning** | Advanced React, event-driven architecture, software architecture |
| 🌎 **Languages** | English (full professional) · Portuguese (native) |
| 💬 **Ask me about** | Full stack development, REST APIs, microservices, data pipelines |

---

## 🧰 Tech Stack

| Area | Technologies |
|---|---|
| ☕ **Backend** | `Java` `Spring Boot` `Quarkus` `Python` `PHP (Laravel, Yii 2)` |
| 🎨 **Frontend & Mobile** | `React` `Next.js` `Angular` `React Native` `Flutter` `Android` `TypeScript` `JavaScript` `Tailwind CSS` `HTML` `CSS` |
| 📡 **Messaging & Data** | `Apache Kafka` `Batch & streaming pipelines` `GCP Dataflow` |
| 🗄️ **Databases** | `PostgreSQL` `MySQL` `MariaDB` `Oracle (PL/SQL)` `MongoDB` |
| ☁️ **Cloud & DevOps** | `GCP (Cloud Run, Cloud SQL, Dataflow, Vertex AI)` `AWS` `Docker` `Jenkins` `Git` `CI/CD` |
| 🧪 **Quality & Practices** | `JUnit` `PHPUnit` `Microservices` `Event-driven architecture` `Clean architecture` `Design patterns` `Scrum / Agile` |

---

## 🗺️ Career Journey

```mermaid
timeline
    title From Junior Developer to Backend & Data Engineering
    2017 - 2021 : Technologist degree in Internet Systems (UTFPR)
    2020 : Jhob Sistemas : First job, PHP / Laravel / React ERPs
    2022 : Biopark : Easymbark from scratch (Java, React, React Native)
         : Postgrad in Agile Project Management
         : Freelance Web ERP
    2022 - 2024 : Maxicon Sistemas : Agribusiness, finance and insurance platforms
    2024 - 2025 : KIS Solutions : First international role, GCP data pipelines and AI chatbot
    2025 - Now : Lean Tech : Warehouse management for TopHat Engineering
```

---

## 🚀 Professional Projects

> 🔒 These are commercial projects built for companies and clients, so the code is not public. Here is what I built and how.

### 📦 Clarity WOS · *Lean Tech × TopHat Engineering* · 2025 → Present

Warehouse operating system for high-volume operations. I work on two modules: **[Clear Gear](https://clarity-wos.com/clear-gear)** and **[Clear Flow](https://clarity-wos.com/clear-flow)**.

**Stack:** `Java` `Spring Boot` `React` `Apache Kafka`

- REST APIs and **event-driven services** for real-time warehouse operations
- Daily collaboration with U.S.-based stakeholders in an Agile team
- Code reviews and architectural improvements to keep the codebase maintainable

<details>
<summary><b>🏗️ Architecture style (click to expand)</b></summary>

```mermaid
flowchart LR
    UI[React Web App] --> API[Spring Boot REST APIs]
    API --> K[(Apache Kafka)]
    K --> S1[Event-driven services]
    S1 --> DB[(Database)]
    S1 --> K
```

</details>

### 🧠 Account Management Data Layer + AI Chatbot · *KIS Solutions* · 2024 → 2025

A **data layer that centralizes data from 5+ enterprise systems** and generates **KPIs** for account managers, plus an **AI chatbot** where they can ask market questions about their sales network.

**Stack:** `Java` `Spring Boot` `Python` `GCP` `PostgreSQL` `React`

- Daily batch pipelines (GCP Dataflow, Python) processing **50M+ rows per run**
- Backend services and REST APIs in Java and Spring Boot
- Python API connecting to multiple models through **Vertex AI**, grounded on the data layer
- React frontend for the chatbot platform
- Heavy use of GCP: Cloud Run, Cloud SQL, Functions, Build, Compute Engine, Storage

<details>
<summary><b>🏗️ Architecture overview (click to expand)</b></summary>

```mermaid
flowchart LR
    A[5+ enterprise source systems] --> B[Dataflow pipelines<br/>Python, 50M+ rows/run]
    B --> C[(PostgreSQL)]
    C --> D[Data Layer API<br/>Java + Spring Boot]
    D --> E[KPIs]
    D --> F[Python AI API<br/>Vertex AI models]
    F --> G[React Chatbot]
```

</details>

### 🌾 Easymbark · *Biopark → Maxicon* · 2022 → 2024

Web and mobile platform for **grain classification**. Cooperatives that buy and sell grain use the portal to request classifications for their orders. I built it from scratch and kept evolving it at Maxicon.

**Stack:** `Java` `React` `React Native`

- **Web portal:** register orders, define the samples to collect and assign a classifier
- **Mobile app:** the classifier sees their orders with invoice details and everything needed on site
- **Offline-first:** classifiers often work in remote areas, so they download orders beforehand and sync later
- Published on the **Google Play Store and Apple App Store** 📱

<details>
<summary><b>🏗️ How it works (click to expand)</b></summary>

```mermaid
flowchart LR
    P[Cooperative<br/>React web portal] -->|creates order + samples + classifier| API[Java API]
    API -->|download before the trip| M[Classifier app<br/>React Native, offline]
    M -->|classification results| API
    API --> P
```

</details>

### 🏢 More work at Maxicon Sistemas · 2022 → 2024

- 🌱 **Maxys:** ERP focused on agribusiness
- 🚗 **Transdesk:** platform for automotive insurance
- **Stack:** `Java` `Spring Boot` `Quarkus` `Angular` `React` `React Native` `Flutter` `Android` `Oracle` `PostgreSQL` `PL/SQL`
- Worked directly with clients to gather requirements, handling monetary volume, regulatory compliance and user-friendly UIs for mobile and desktop

### 🧾 ERPs and Legacy Systems · *Jhob Sistemas + Freelance* · 2020 → 2023

- **Online ERP from scratch** for an iron distributor (head office + 3 branches): inventory, operations, finance and tax control
- **Web ERP serving 4 branches** (freelance): inventory, finance, production, sales, purchasing and tax
- Maintenance of a **legacy PHP system** managing member benefits and dependents
- **Stack:** `PHP (Laravel, Yii 2)` `React + Material UI` `PostgreSQL` `MySQL` `PHPUnit`

---

## 🎓 Education

<table>
<tr>
<td width="50%" valign="top">

**🎓 Technologist Degree in Internet Systems**<br/>
*UTFPR · 2017 – 2021*

- Java, C, PHP, JavaScript, Python
- Data structures and algorithms
- Web and mobile apps
- Linux and Windows servers, networks, information security
- Laravel, React, Spring Boot, UX design

</td>
<td width="50%" valign="top">

**📋 Postgraduate in Agile Project Management**<br/>
*Biopark Educação · 2022*

- Managing technical teams
- Planning and control
- Teamwork strategies
- Agile methodologies in practice

</td>
</tr>
</table>

---

## 🤝 Let's Connect

<div align="center">

I'm always happy to talk about backend, architecture and full stack engineering.

**[💼 Connect on LinkedIn](https://www.linkedin.com/in/vidoto/)** · **[📧 lucasvidoto17x@gmail.com](mailto:lucasvidoto17x@gmail.com)**

</div>
