<div align="center">

**English** · [Español](README.es.md)

# George Alexandher Rodríguez Benitez

### Full-Stack Software Engineer · Android & Backend · IoT / Embedded Systems

📍 Guatemala City, Guatemala · Available immediately · Open to on-site / hybrid roles · Available to travel (valid passport)

[![Email](https://img.shields.io/badge/Email-alexrodriguezbenitez%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:alexrodriguezbenitez@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-alexrodben-0077B5?logo=linkedin&logoColor=white)](https://linkedin.com/in/alexrodben)
[![Portfolio](https://img.shields.io/badge/Portfolio-alexrodben.github.io-222222?logo=githubpages&logoColor=white)](https://alexrodben.github.io)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-Profile-FE7A16?logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/19855832)
[![Discord](https://img.shields.io/badge/Discord-alexrodben-5865F2?logo=discord&logoColor=white)](https://discord.gg/alexrodben)

</div>

---

## Professional Summary

Software engineer with **9+ years in technology**. I started in systems administration and nationwide software support, and today I build products end to end: **Spring Boot**, **Laravel** and **Node.js** microservices deployed on **AWS** with Docker and CI/CD, web frontends in **Vue.js** and **React**, and **Android (Kotlin)** apps integrated with custom hardware (**ESP32 / Arduino**, MDB/DEX).

Systems I have running in production:

- Real-time remote control of a **45-device vending fleet operating 24/7**.
- An **electronic invoicing system integrated with Guatemala's FEL/SAT**, in production for **2+ years**, now evolving into a multi-tenant SaaS ERP.

Led a **4-person team** during a medical kiosk installation at Digital MD.

---

## Professional Experience

### Global Software Factory · *July 2021 – October 2026*
*Continuous career with the same team and management; payroll changed by project.*

#### Applications Developer Engineer (Full Stack) — **Global Software Factory** (Guatemala)
*November 2024 – October 2026*

- Built and evolved the **Android apps** that operate a **45-device vending fleet**: **v1** Java Android with an Ubuntu server controlling the machine; **v2** Java with native serial services; **v3** Kotlin, with a service app (driver) connected via AIDL to view apps — different UIs on a single controller. Serial/BLE communication to ESP32/Arduino, MDB/DEX protocols and custom-designed control boards.
- Built and evolved **real-time remote control** (dispensing, door opening, reboots, configuration) across three versions: **v1** Node.js (Express + WebSockets) on an Ubuntu VPS; **v2** serverless with AWS Lambda and API Gateway; **v3** **MQTT**, cutting network usage, avoiding disconnects on unstable networks and scaling from a handful of connections to the full fleet, running 24/7.
- Built **Java / Spring Boot microservices** (authentication, sales, statistics, billing, payment gateways).
- Analyzed functional requirements and designed the data models and architecture of the vending fleet microservices and web platforms.
- Built the **React** web app for vending fleet control and monitoring, the **Laravel + React** web support platform for the technical team, and the **Vue.js** frontend for billing systems, all on top of those backends.
- Managed **AWS** infrastructure (EC2, Route 53, S3, Lambda, API Gateway) and VPS with external services and bridges.
- **Achievement:** scaled the IoT device-management platform to multi-client, improving synchronization across hardware, backend and apps.

<details>
<summary><b>Android architecture details</b></summary>

- **Driver** — AIDL-based controllers and services that operate the machine: payment gateways, physical printing and byte-level communication with devices.
- **Core** — shared library with the main controllers, inherited by UI modules to speed up new client rollouts.
- **UI** — client-specific apps on a single shared API layer, enabling per-client branding and flows.
- **Hardware** — motor and accessory control on devices without native MDB/DEX support via relay matrices and transistor/MOSFET circuits, with custom PCBs per device.

</details>

#### Mobile Applications Engineer & Developer — **Digital MD** (El Salvador)
*June 2026 – October 2026* · Parallel assignment to Digital MD, a company in the same group — medical kiosk project and continued vending fleet work

- Led a 4-person team during the installation and commissioning of medical kiosks.
- Continued development of the vending fleet apps and services, and built the **React** frontend for the kiosks' medical records, presenting data from the backend connected to the medical kiosk.

#### Local Software IT Technician — GSF outsourcing for **Muhlbauer ID Services** (RENAP project)
*July 2021 – December 2024* · Joined GSF as a Junior Java Developer and moved to level 2–3 software support; on Muhlbauer's payroll from October 2021.

- Diagnosed failures from logs across a network of **700+ devices nationwide** (including RENAP sites) and documented findings for the development team (Java, microservices).
- Found that most failures were solved by restarting services in the right order and **automated it into a self-service script** for end users — **reducing field visits by 90%**; also built mass-update scripts for the technical team.
- During a project rollout, **co-coordinated a 22-person team** with a colleague, acting as the link between field staff and management.
- **Achievement:** shortened update cycles and reduced dependence on on-site support, contributing to SLA compliance.

### IT Manager / Systems Administrator — **Distribuidora de Viniles, S.A.**
*January 2017 – June 2021*

- Owned full IT operations for **3 wholesale companies**: systems, Windows Server (Active Directory) and Linux servers — including physical servers in Tigo's data center, managed remotely —, networks and structured cabling, printers and CCTV.
- Developed internal web and Android software (Java, PHP, Laravel, JavaScript, SQL Server, MySQL, SOAP web services) for bank reconciliation and inventory control.
- Supervised one IT staff member and coordinated interns.

---

## Featured Projects

### 🧾 Factura Max — FEL Electronic Invoicing
*Graduation project · 2+ years in production with a real client*

`Laravel 12` `React (Vite/Redux)` `Flutter` `JWT` `MySQL` `GitHub Actions` `FEL/SAT`

Monorepo of three apps on a single REST API: a web admin panel and a mobile app for sales and collection staff. Manages customers, inventory, quotes, orders, purchases, sales, accounts receivable and banks, and certifies invoices with SAT through an FEL certifier. Domain tests in CI and automated builds for production and sandbox.

### 📊 LedgerFlow — Multi-Tenant SaaS ERP
*Ground-up rebuild of Factura Max · in development*

`Laravel` `Inertia` `Vue 3` `Tailwind` `Filament` `Laravel Reverb` `Pest` `Docker`

Multi-tenant platform where one user manages several companies with different roles: double-entry accounting with automatic journal entries, inventory, purchasing, sales, payroll, bank reconciliation and real-time updates. FEL integration (Digifact V2) for invoices, credit/debit notes, special and export invoices, with idempotent issuance. **270+ automated tests** and a fully Dockerized environment.

### 🤖 Combat Robot, Open Category — 🥇 1st Place
*University competition, UMG Guastatoya · October 2026*

`Arduino` `FlySky RC` `IBT-2 drivers (PWM)` `Power electronics` `Welding`

A ~50 lb robot I designed and built from scratch for my team: welded chassis and armor, drive from drill motors (45 N·m per wheel) on 12 V AGM batteries, and a chain-driven spinning weapon with a brake disc. Controlled with Arduino, FlySky radio and IBT-2 PWM drivers.

---

## Education

**Universidad Mariano Gálvez de Guatemala** — B.S. Systems Engineering (Ingeniería en Sistemas)
*2017 – 2026* · Coursework completed November 2026 (250 of 250 credits); graduation process in 2027. Graduation project: Factura Max.

**Instituto Guatemalteco Español** — *Perito Contador con Orientación en Computación* (High School Diploma in Accounting with a Computing concentration)
*2014 – 2016*

---

## Technical Skills

| Area | Technologies |
|---|---|
| **Backend** | Java, Spring Boot, Node.js (Express), PHP, Laravel (Inertia, Filament, Reverb), C# / .NET (training), REST APIs, microservices, JWT, multi-tenancy, MQTT, WebSockets, Pest, Git |
| **Frontend** | Vue 3, React, Angular & AngularJS, Tailwind CSS, JavaScript, TypeScript |
| **Mobile** | Kotlin, Android SDK, AIDL, multi-module architecture, Flutter, React Native |
| **IoT & Embedded** | ESP32, Arduino, MDB/DEX protocols, serial/BLE, PCB design, power electronics, PWM motor control, soldering/welding |
| **Cloud & DevOps** | AWS (EC2, Route 53, S3, Lambda, API Gateway), Microsoft Azure (basics), Docker, CI/CD (GitHub Actions), Linux VPS (Ubuntu) and physical servers, Firebase, home lab |
| **Databases** | MySQL, MariaDB, SQL Server, SQLite, stored procedures (academic and Oracle course) |
| **Analysis & Design** | UML (use case, activity, state and class diagrams), entity-relationship models, data modeling, technical documentation |
| **Additional Training** | C# / .NET console and Windows Forms apps (mini-games, point-of-sale course project), academic compiler for a custom language (lexical and syntax analysis with error detection), C and Go learning projects |
| **Networks & Systems** | CCNA, Linux, Unix, systems administration, structured cabling, CCTV, hardware support |
| **Leadership** | Technical team coordination, field deployments, SLA compliance, technical documentation |

<p>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white"/>
<img src="https://img.shields.io/badge/Android-34A853?style=for-the-badge&logo=android&logoColor=white"/>
<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white"/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white"/>
<img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white"/>
<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white"/>
<img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white"/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
</p>

---

## Certifications & Courses

| Course | Institution | Date |
|---|---|---|
| AWS Cloud Architecting (60 h) | INTECAP | Jul–Nov 2026 |
| IT Network & Telecommunications Equipment Administrator — CISCO (mid-level occupational certificate) | INTECAP | Jan 2020 |
| CCNA Routing and Switching: Introduction to Networks | Cisco Networking Academy / INTECAP | Apr 2019 |
| CCNA Routing and Switching: Routing and Switching Essentials | Cisco Networking Academy / INTECAP | Jul 2019 |
| Networking Essentials (70 h) | Cisco Networking Academy / INTECAP | Dec 2018 |
| C# and .NET Core Fundamentals | Udemy | 2019 |
| Professional Sales System in C#, SQL Server and .NET Framework | Udemy | 2019 |
| Java and Android Application Developer | INTECAP | 2020 |
| Java Programming — Intermediate (20 h) | INTECAP | Jul 2018 |
| JavaScript Programming — Basic & Complementary (40 h) | INTECAP | Nov–Dec 2018 |
| Advanced PHP Web Programming (20 h) | INTECAP | Sep 2017 |
| Programming Essentials in Python (40 h) | Cisco / INTECAP | Mar 2019 |
| C++ Essentials, Linux Essentials, Cybersecurity Essentials | Cisco / INTECAP | 2019 |
| Technical English (oral and written comprehension) | INTECAP | Aug 2019 |

---

## Languages

- **Spanish** — Native
- **English** — Intermediate (technical reading and documentation); studied through Advanced 4 at the UMG Language School (2025–2026)

---

## GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=alexrodben&theme=react&include_all_commits=true&count_private=true"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=alexrodben&theme=react&layout=compact"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=alexrodben&theme=react"/>

<img src="https://github-profile-trophy.vercel.app/?username=alexrodben&theme=radical&margin-w=4"/>

</div>

---

<div align="center">

📄 A full PDF résumé is available on request — feel free to reach out by [email](mailto:alexrodriguezbenitez@gmail.com) or [LinkedIn](https://linkedin.com/in/alexrodben).

</div>
