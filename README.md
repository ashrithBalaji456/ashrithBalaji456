<div align="center">

# Hi 👋, I'm Ashrith Balaji Gudla

### Java Backend Developer | Spring Boot | Microservices | Event-Driven Systems

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&center=true&vCenter=true&width=900&lines=Java+Backend+Developer;Spring+Boot+%7C+REST+APIs+%7C+Spring+Security;Microservices+%7C+Kafka+%7C+API+Gateway;PostgreSQL+%7C+MongoDB+%7C+Redis;Docker+%7C+Keycloak+%7C+OAuth2+%7C+JWT;Building+Scalable+and+Secure+Backend+Systems" alt="Typing SVG" />

<br/>

<a href="https://portfolio-coral-beta-d549q6au8t.vercel.app/">
  <img src="https://img.shields.io/badge/Portfolio-Visit-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/ashrith-balaji-gudla-5768302a8/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="mailto:ashrithbalajigudla@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

</div>

---

## 👨‍💻 About Me

I'm a **Java Backend Developer** focused on building secure, scalable, and maintainable backend systems.

- 🔭 Building backend applications with **Java, Spring Boot, Spring Security, JPA, and REST APIs**
- 🧩 Exploring production-oriented **Microservices Architecture**
- 📨 Building event-driven workflows using **Apache Kafka**
- 🔐 Working with **JWT, OAuth2, Keycloak, and API Gateway security**
- 🗄️ Using **PostgreSQL, MongoDB, and Redis** across different backend use cases
- 🐳 Containerizing services with **Docker**
- 🤖 Interested in combining reliable backend engineering with **AI and LLM integrations**
- 🌱 Continuously improving system design, distributed systems, DSA, and cloud deployment skills

---

## 🧭 My Engineering Focus

```mermaid
flowchart LR
    CLIENT[Client Applications] --> GATEWAY[API Gateway]
    GATEWAY --> AUTH[JWT / OAuth2 / Keycloak]
    AUTH --> SERVICES[Spring Boot Microservices]

    SERVICES --> POSTGRES[(PostgreSQL)]
    SERVICES --> MONGO[(MongoDB)]
    SERVICES --> REDIS[(Redis Cache)]
    SERVICES --> KAFKA[Apache Kafka]
    SERVICES --> AI[AI / LLM APIs]

    KAFKA --> CONSUMERS[Event Consumers]
    SERVICES --> DOCKER[Dockerized Deployment]
```

---

## 🛠️ Tech Stack

### ☕ Backend Development

<p>
<img src="https://skillicons.dev/icons?i=java,spring,maven" />
</p>

`Java` • `Spring Boot` • `Spring MVC` • `Spring Data JPA` • `Hibernate` • `Spring Security` • `Maven` • `REST APIs`

### 🧩 Microservices & Messaging

<p>
<img src="https://skillicons.dev/icons?i=kafka,docker" />
</p>

`Microservices` • `Spring Cloud Gateway` • `Eureka Service Discovery` • `Apache Kafka` • `Event-Driven Architecture` • `Docker`

### 🔐 Authentication & Security

`JWT` • `OAuth2` • `Keycloak` • `PKCE` • `Role-Based Access Control` • `Spring Security`

### 🗄️ Databases & Caching

<p>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis" />
</p>

`PostgreSQL` • `MySQL` • `MongoDB` • `Redis` • `JPA` • `Hibernate`

### 🌐 Frontend & Tools

<p>
<img src="https://skillicons.dev/icons?i=react,js,html,css,git,github,postman,vscode" />
</p>

---

# 🚀 Featured Engineering Projects

## 🏋️ PulseFit — Microservices-Based Fitness Tracking Platform

A distributed fitness platform designed around independently deployable services and event-driven communication.

**Engineering Highlights**

- Spring Boot microservices architecture
- Spring Cloud Gateway for centralized routing
- Service discovery
- Keycloak authentication with OAuth2 and PKCE
- JWT-based API protection
- Apache Kafka for asynchronous event communication
- PostgreSQL and MongoDB persistence
- Dockerized infrastructure

**Core Flow**

```mermaid
flowchart LR
    REACT[React Client] --> KEYCLOAK[Keycloak]
    KEYCLOAK -->|JWT| GATEWAY[API Gateway]
    GATEWAY --> USERS[User Service]
    GATEWAY --> ACTIVITY[Activity Service]
    GATEWAY --> AI[AI Recommendation Service]
    ACTIVITY --> KAFKA[Kafka]
    KAFKA --> AI
```

<a href="https://github.com/ashrithBalaji456/FitNess_Tracker_Microservices">
<img src="https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github" />
</a>

---

## 🧠 Quiz Microservices Platform

A microservices-based quiz application that separates question management, quiz orchestration, service discovery, and gateway responsibilities.

**Engineering Highlights**

- Independent Spring Boot services
- API Gateway routing
- Eureka service discovery
- Inter-service communication
- PostgreSQL persistence
- Clear service boundaries

```mermaid
flowchart LR
    USER[Client] --> GATEWAY[API Gateway]
    GATEWAY --> QUIZ[Quiz Service]
    GATEWAY --> QUESTION[Question Service]
    QUIZ --> QUESTION
    QUIZ --> DB1[(Quiz Data)]
    QUESTION --> DB2[(Question Data)]
    QUIZ --> EUREKA[Eureka]
    QUESTION --> EUREKA
    GATEWAY --> EUREKA
```

<a href="https://github.com/ashrithBalaji456/Quiz-MicroServices">
<img src="https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github" />
</a>

---

## 📬 Referral Hub — Automated Recruiter Outreach Platform

A personal productivity platform designed to organize recruiter contacts and automate scheduled referral outreach.

**Engineering Highlights**

- Spring Boot backend
- PostgreSQL persistence
- Scheduled email workflows
- SMTP mail integration
- Dynamic subject and email body templates
- Resume attachment support
- Recruiter contact management
- Frontend dashboard for outreach operations

```mermaid
flowchart LR
    UI[Referral Hub UI] --> API[Spring Boot REST API]
    API --> DB[(PostgreSQL)]
    SCHEDULER[Weekly Scheduler] --> API
    API --> TEMPLATE[Mail Template Engine]
    TEMPLATE --> ATTACH[Resume Attachment]
    ATTACH --> SMTP[SMTP Provider]
    SMTP --> RECRUITERS[Recruiters]
```

<a href="https://github.com/ashrithBalaji456/Referal_Hub_Backend">
<img src="https://img.shields.io/badge/Backend-181717?style=for-the-badge&logo=github" />
</a>
<a href="https://github.com/ashrithBalaji456/Referal_Hub_Frontend">
<img src="https://img.shields.io/badge/Frontend-181717?style=for-the-badge&logo=github" />
</a>

---

## 🏥 Hospital Management System

A full-stack hospital operations platform for managing core healthcare workflows.

**Engineering Highlights**

- Spring Boot REST backend
- Patient management
- Doctor management
- Appointment workflows
- Billing operations
- PostgreSQL persistence
- Full-stack frontend integration

```mermaid
flowchart TD
    UI[Frontend] --> API[Spring Boot REST API]
    API --> PATIENT[Patient Module]
    API --> DOCTOR[Doctor Module]
    API --> APPOINTMENT[Appointment Module]
    API --> BILLING[Billing Module]

    PATIENT --> DB[(PostgreSQL)]
    DOCTOR --> DB
    APPOINTMENT --> DB
    BILLING --> DB
```

<a href="https://github.com/ashrithBalaji456/Hospital-Backend">
<img src="https://img.shields.io/badge/Backend-181717?style=for-the-badge&logo=github" />
</a>
<a href="https://github.com/ashrithBalaji456/Hospital-Frontend">
<img src="https://img.shields.io/badge/Frontend-181717?style=for-the-badge&logo=github" />
</a>

---

## ✉️ AI Email Reply Generator + Browser Extension

An AI-assisted email reply workflow combining backend API integration, frontend experience, and a browser extension.

**Engineering Highlights**

- Backend API for AI reply generation
- Prompt-based email response generation
- Frontend application
- Browser extension integration
- Context-aware reply workflow

```mermaid
flowchart LR
    EMAIL[Email Content] --> EXT[Browser Extension]
    EXT --> API[Backend API]
    API --> AI[AI Model]
    AI --> REPLY[Generated Reply]
    REPLY --> EXT
    EXT --> COMPOSE[Email Compose Box]
```

<a href="https://github.com/ashrithBalaji456/email-reply-backend">
<img src="https://img.shields.io/badge/Backend-181717?style=for-the-badge&logo=github" />
</a>
<a href="https://github.com/ashrithBalaji456/Email-Google-Extention">
<img src="https://img.shields.io/badge/Extension-181717?style=for-the-badge&logo=googlechrome" />
</a>

---

## 💳 Nexus Subscription Center

A subscription-management platform designed to centralize recurring service information and management workflows.

**Engineering Focus**

- Spring Boot backend architecture
- REST API design
- Persistence workflows
- Subscription lifecycle management
- Full-stack integration

<a href="https://github.com/ashrithBalaji456/Nexus_Subscription_Center_Backend">
<img src="https://img.shields.io/badge/Backend-181717?style=for-the-badge&logo=github" />
</a>
<a href="https://github.com/ashrithBalaji456/Nexus_Subscription_Center_frontend">
<img src="https://img.shields.io/badge/Frontend-181717?style=for-the-badge&logo=github" />
</a>

---

## 🧪 Other Work

| Project | Focus |
|---|---|
| 🎬 Movie Recommendation System | Recommendation experience and full-stack integration |
| 🛡️ FASTag Fraud Detection | Machine learning-based fraud classification |
| 🎙️ AI Speech Transcriber | AI-assisted speech transcription |
| 🏦 Bank Management System | Core Java and banking workflow modeling |
| 🌐 Personal Portfolio | Engineering profile, projects, research, and professional journey |

---

## 📈 GitHub Statistics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=ashrithBalaji456&show_icons=true&hide_border=true&include_all_commits=true&count_private=true" />

<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ashrithBalaji456&layout=compact&hide_border=true&langs_count=8" />

<br/>

<img src="https://streak-stats.demolab.com?user=ashrithBalaji456&hide_border=true" />

</div>

> GitHub statistics are generated by third-party profile-card services and may occasionally be unavailable because of rate limits or service outages.

---

## 🎯 Current Focus

```text
Deepening Java & Spring Boot
        ↓
Advanced Spring Security
        ↓
Microservices Design Patterns
        ↓
Kafka & Event-Driven Architecture
        ↓
Docker & Deployment
        ↓
System Design
        ↓
Cloud-Native Backend Engineering
```

---

## 🧠 Backend Concepts I Work With

```mermaid
mindmap
  root((Backend Engineering))
    Java
      OOP
      Collections
      Streams
      Multithreading
    Spring
      Spring Boot
      Spring MVC
      Spring Data JPA
      Spring Security
    Architecture
      REST APIs
      Microservices
      API Gateway
      Service Discovery
      Event Driven
    Security
      JWT
      OAuth2
      Keycloak
      RBAC
    Data
      PostgreSQL
      MySQL
      MongoDB
      Redis
    Infrastructure
      Docker
      Kafka
      GitHub
      CI/CD Learning
```

---

## 🌐 Explore My Portfolio

<div align="center">

<a href="https://portfolio-coral-beta-d549q6au8t.vercel.app/">
  <img src="https://img.shields.io/badge/Explore_My_Complete_Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</a>

</div>

My portfolio includes:

`Projects` • `Backend Architecture` • `Microservices` • `Startup Idea` • `Experience` • `Education` • `Certifications` • `Research` • `Coding Profiles` • `Achievements`

---

## 🤝 Connect With Me

<div align="center">

<a href="https://www.linkedin.com/in/ashrith-balaji-gudla-5768302a8/">
  <img src="https://img.shields.io/badge/LinkedIn-Ashrith_Balaji_Gudla-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

<a href="mailto:ashrithbalajigudla@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-ashrithbalajigudla-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<a href="https://portfolio-coral-beta-d549q6au8t.vercel.app/">
  <img src="https://img.shields.io/badge/Portfolio-Visit-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</a>

</div>

---

<div align="center">

### ☕ Java Backend Developer building secure APIs, distributed services, and event-driven systems.

<img src="https://komarev.com/ghpvc/?username=ashrithBalaji456&label=Profile%20Views&style=for-the-badge" />

<br/><br/>

**Code. Design. Build. Learn. Repeat.**

⭐ Explore my repositories and feel free to connect.

</div>
