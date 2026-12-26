<img src="./assets/ashrith.svg" width="100%" alt="Ashrith Balaji Gudla — Java Backend Developer working with Spring Boot, GitHub and PostgreSQL" />

<p align="center">
  <a href="https://portfolio-coral-beta-d549q6au8t.vercel.app/"><strong>Portfolio ↗</strong></a>　·　
  <a href="https://www.linkedin.com/in/ashrith-balaji-gudla-5768302a8/"><strong>LinkedIn ↗</strong></a>　·　
  <a href="mailto:ashrithbalajigudla@gmail.com"><strong>Email me ↗</strong></a>
</p>

## Hi, I’m Ashrith Balaji Gudla

I build Java applications with Spring Boot. I like working on problems where a small database decision changes what users can do. Can two guests reserve the same bed? How long should a train’s last known position stay in the cache? My projects below show how I handle both cases.

I’m currently studying Java concurrency, Spring Security and database design. I use GitHub to share my work and track what I’m learning.

## How I build a Spring Boot API

```mermaid
flowchart LR
    A[Request] --> B[Spring Security]
    B --> C[Spring MVC]
    C --> D[Java business rules]
    D --> E[Spring Data JPA]
    E --> F[(PostgreSQL)]
    E --> G[(MySQL)]
    D --> H[Spring Data MongoDB]
    H --> I[(MongoDB)]
    D --> J[(Redis cache)]
```

I choose storage based on the project. I use relational databases for linked records, MongoDB for documents and Redis for short-lived data.

## Technical toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,mysql,mongodb,redis,github" alt="Java, Spring, PostgreSQL, MySQL, MongoDB, Redis and GitHub" />
</p>

| Area | What I work with |
| --- | --- |
| Java | Java 17 and 21, object-oriented design, collections, streams, multithreading, data structures and algorithms |
| Spring Boot | Spring MVC, REST APIs, validation, exception handling, Actuator |
| Spring Security | JWT, OAuth 2.0, PKCE, role-based access control |
| Persistence | Spring Data JPA, Hibernate, entity relationships, transactions and schema migrations |
| Databases | PostgreSQL, MySQL, MongoDB, Redis, indexing, constraints and locking |
| GitHub | Branches, commits, pull requests, releases and GitHub Actions |

## Featured projects

### [Ashrith Labs App Store ↗](https://github.com/ashrithBalaji456/App_Store_Backend)

I built a catalog that syncs release information from GitHub. The Spring Boot API keeps publishing separate from public update checks, so an installed app can check for a newer published build.

`Java 21`  `Spring Boot`  `GitHub Releases`  `PostgreSQL`

```mermaid
flowchart LR
    A[GitHub releases] --> B[Spring Boot sync]
    B --> C[(Release catalog)]
    C --> D[Compare versions]
    E[Installed version] --> D
    D --> F[Update result]
```

### [Railway Tracking ↗](https://github.com/ashrithBalaji456/Railway_Tracking_Backend)

Live train positions change more often than route schedules. I use a two-minute cache for live status and an hour for routes. If Redis is unavailable, the application can keep those expiry times in memory.

`Java 17`  `Spring Boot`  `Redis`  `PostgreSQL`

```mermaid
flowchart LR
    A[Train lookup] --> B{Fresh cache entry?}
    B -->|Yes| C[Return result]
    B -->|No| D[Fetch train data]
    D --> E[Refresh cache]
    E --> C
```

### [Tour Expense Tracker ↗](https://github.com/ashrithBalaji456/Tour_Expence_Tracker_Backend)

The application tracks plans before a trip and shared spending during it. The settlement calculation uses deposits, expenses and each member’s share to work out who owes whom.

`Java 17`  `Spring Boot`  `PostgreSQL`

```mermaid
flowchart LR
    A[Group deposits] --> C[(Trip ledger)]
    B[Shared expenses] --> C
    C --> D[Calculate balances]
    D --> E[Match members]
    E --> F[Settlement transfers]
```

### [Hostel & PG Booking ↗](https://github.com/ashrithBalaji456/Hostel_Booking_Backend)

Two guests can request the same bed at the same time. The booking transaction locks the bed row, and a PostgreSQL exclusion constraint prevents overlapping pending or confirmed stays. A new guest can still check in when the previous booking ends.

`Java 21`  `Spring Boot`  `Spring Data JPA`  `PostgreSQL`

```mermaid
flowchart LR
    A[Bed and dates] --> B[Lock bed row]
    B --> C{Dates overlap?}
    C -->|Yes| D[Reject booking]
    C -->|No| E[(Save booking)]
    E --> F[Commit]
```

### [Money Lending ↗](https://github.com/ashrithBalaji456/Money_Ledging_Backend)

I modeled borrowers, loans and repayments as related records. A ledger report brings those records together so a borrower’s payment history can be reviewed alongside the original loan.

`Java 17`  `Spring Security`  `Spring Data JPA`  `PostgreSQL`

```mermaid
flowchart LR
    A[Borrower] --> B[Loan]
    B --> C[Repayments]
    B --> D[(PostgreSQL)]
    C --> D
    D --> E[Ledger report]
```

### Java versions across the five featured repositories

```mermaid
pie showData
    title Featured projects by Java version
    "Java 17" : 3
    "Java 21" : 2
```

## More Java projects

### [Order Processing System ↗](https://github.com/ashrithBalaji456/Order_Service_System_Backend)

Each order item stores the unit price at checkout. When a product price changes, earlier orders keep their original totals. Spring validates the order and saves the order and its items in one transaction.

`Java 17`  `Spring Boot`  `Spring Data JPA`  `PostgreSQL`

```mermaid
flowchart LR
    A[Order request] --> B[Validate items]
    C[(Product prices)] --> D[Copy unit prices]
    B --> D
    D --> E[Calculate total]
    E --> F[(Order and items)]
```

| Repository | Focus |
| --- | --- |
| [Referral Hub](https://github.com/ashrithBalaji456/Referal_Hub_Backend) | Scheduled outreach, contact records and message templates |
| [Hospital Management](https://github.com/ashrithBalaji456/Hospital-Backend) | Patient and doctor records, appointments and billing |
| [Nexus Subscription Center](https://github.com/ashrithBalaji456/Nexus_Subscription_Center_Backend) | Recurring subscriptions and lifecycle updates |
| [Hostel Management](https://github.com/ashrithBalaji456/Hostel_Management_System_Backend) | Hostel administration with Spring Data JPA |
| [Bank Management](https://github.com/ashrithBalaji456/BankManagement_System) | Banking workflows in Java |

## GitHub activity

<p align="center">
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=ashrithBalaji456&amp;show_icons=true&amp;include_all_commits=true&amp;hide_border=true&amp;theme=tokyonight" alt="GitHub contributions and repository statistics" />
  <img width="42%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ashrithBalaji456&amp;layout=compact&amp;hide_border=true&amp;theme=tokyonight&amp;hide=javascript,typescript,html,css,scss,python,jupyter%20notebook,dart,kotlin,c%2B%2B,shell,dockerfile,vue,php,c,swift,ruby,go,makefile&amp;langs_count=1" alt="Top language in the filtered repository view" />
</p>

<p align="center">
  <img width="67%" src="https://streak-stats.demolab.com?user=ashrithBalaji456&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub contribution streak" />
</p>

[View my contribution history on GitHub](https://github.com/ashrithBalaji456?tab=overview#js-contribution-activity)

The cards use third-party services and may be unavailable during rate limits or outages.

## What I’m learning next

```mermaid
flowchart LR
    A[Java concurrency] --> B[Spring Boot transactions]
    B --> C[Spring Security]
    C --> D[Database locking]
    D --> E[Query tuning]
    E --> F[GitHub Actions]
```

## Backend concepts

```mermaid
mindmap
  root((Java backend))
    Java
      OOP
      Collections
      Streams
      Multithreading
    Spring Boot
      Spring MVC
      Spring Data JPA
      Spring Security
        JWT
        OAuth 2.0
        RBAC
    Databases
      PostgreSQL
        Transactions
        Constraints
      MySQL
      MongoDB
      Redis
    GitHub
      Pull requests
      Releases
      Actions
```

## 🌐 Explore My Portfolio

<div align="center">

<a href="https://portfolio-coral-beta-d549q6au8t.vercel.app/">
  <img src="https://img.shields.io/badge/Explore_My_Complete_Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</a>

</div>

My portfolio covers the following areas.

`Projects` • `Spring Boot Architecture` • `Experience` • `Education` • `Certifications` • `Research` • `Coding Profiles` • `Achievements`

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

### ☕ Java Backend Developer building Spring Boot applications with PostgreSQL.

<img src="https://komarev.com/ghpvc/?username=ashrithBalaji456&label=Profile%20Views&style=for-the-badge" />

<br/><br/>

**Code. Design. Build. Learn. Repeat.**

⭐ Explore my repositories and feel free to connect.

</div>
