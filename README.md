# George Alexandher Rodríguez Benitez
### Full-Stack Software Engineer · Android & Backend · IoT/Embedded Systems

Guatemala Ciudad, Guatemala

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/alexrodben) [![Stack Overflow](https://img.shields.io/badge/-Stackoverflow-FE7A16?logo=stack-overflow&logoColor=white)](https://stackoverflow.com/users/19855832) [![Discord](https://img.shields.io/badge/Discord-%237289DA.svg?logo=discord&logoColor=white)](https://discord.gg/alexrodben)

---

## About Me

Full-stack software engineer with **7+ years of experience** in application development, backend systems, and infrastructure. I specialize in building **Android applications (Kotlin)** integrated with **embedded hardware (ESP32, Arduino)** for IoT devices, backed by **Spring Boot** and **Laravel** microservices deployed on **AWS**.

Currently building and scaling a multi-tenant Android platform for vending machines — from custom PCB/hardware control (motors, sensors, MDB/DEX protocols) to backend microservices (auth, sales, billing, payment gateways) and real-time remote control via WebSockets/MQTT.

Open to collaborating on backend, mobile, or IoT/embedded projects.

---

## Featured Project — Multi-Technology Vending Platform

A full end-to-end platform spanning mobile, embedded hardware, and backend:

**Android (multi-module architecture)**
- `Driver`: AIDL-based controllers and services to operate the machine — payment gateways, physical printing, and byte-level communication with physical devices.
- `UI`: client-specific apps built on a single shared API layer, allowing custom branding and flows per client.
- `Core`: shared library with the main controllers, inherited by UI modules to speed up new client rollouts.

**Hardware / IoT (ESP32, Arduino)**
- Custom control logic for motors and accessories on devices without native MDB/DEX support, via relay matrices and transistor/MOSFET circuits.
- Custom PCB design tailored to each device.
- Ongoing personal project: DEX integration so screenless vending machines can report operational metrics.

**Backend**
- Spring Boot + microservices: fleet management, authentication, sales, statistics, billing, and payment gateways.
- Laravel: remote device management for the technical team, update delivery, and remote connections.

**Infrastructure**
- AWS (EC2, Route 53, S3, Lambda, API Gateway) and VPS, including custom service bridges and network configuration.

---

## Personal Project — Factura Max (Guatemala e-Invoicing / FEL)

A full e-invoicing suite for Guatemala's **FEL** (Facturación Electrónica en Línea) tax system, made up of a **Laravel API** (JWT auth), a **React** admin panel (CoreUI), and a **Flutter** mobile POS app running in kiosk mode on tablets. Direct integration with Guatemala's tax authority for electronic invoice issuance (auth, NIT validation, digital certificate handling). Currently running in production with a real client with zero reported failures.

Now being rebuilt from the ground up — not a code migration, a full architectural rework — to support **multi-tenancy** and be offered as a SaaS product to multiple clients.

---

## Tech Stack

**Mobile & Embedded**

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/android-%2320232a.svg?style=for-the-badge&logo=android&logoColor=%23a4c639) ![Arduino](https://img.shields.io/badge/-Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/-RaspberryPi-C51A4A?style=for-the-badge&logo=Raspberry-Pi)

**Backend**

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=java&logoColor=white) ![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white) ![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=for-the-badge&logo=laravel&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)

**Web & Frontend**

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white) ![Bootstrap](https://img.shields.io/badge/bootstrap-%23563D7C.svg?style=for-the-badge&logo=bootstrap&logoColor=white) ![Chart.js](https://img.shields.io/badge/chart.js-F5788D.svg?style=for-the-badge&logo=chart.js&logoColor=white)

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=for-the-badge&logo=firebase&logoColor=white) ![Heroku](https://img.shields.io/badge/heroku-%23430098.svg?style=for-the-badge&logo=heroku&logoColor=white) ![Apache](https://img.shields.io/badge/apache-%23D42029.svg?style=for-the-badge&logo=apache&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A.svg?style=for-the-badge&logo=Gradle&logoColor=white) ![NPM](https://img.shields.io/badge/NPM-%23000000.svg?style=for-the-badge&logo=npm&logoColor=white)

**Databases**

![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white) ![MicrosoftSQLServer](https://img.shields.io/badge/Microsoft%20SQL%20Sever-CC2927?style=for-the-badge&logo=microsoft%20sql%20server&logoColor=white) ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)

**Also worked with**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

---

## Experience Highlights

**Global Software Factory** — Full-Stack Software Engineer *(Nov 2024 – Present)*
Android + IoT + backend engineer for a 45-device vending fleet, from embedded hardware control to Spring Boot microservices and AWS infrastructure.

**Muhlbauer Id Services** — Software Support Engineer *(Jul 2021 – Oct 2024)*
L2/L3 support across 700+ nationwide devices (including RENAP sites); built self-service scripts and mass-update tooling that cut field visits and update times.

**Distribuidora de Viniles, S.A.** — Systems Administrator *(Jan 2017 – Jun 2021)*
Full-stack internal development (banking control, inventory) plus network/infrastructure support across 3 businesses.

---

## GitHub Stats

![](https://github-readme-stats.vercel.app/api?username=alexrodben&theme=react&hide_border=false&include_all_commits=true&count_private=true)
![](https://github-readme-streak-stats.herokuapp.com/?user=alexrodben&theme=react&hide_border=false)
![](https://github-readme-stats.vercel.app/api/top-langs/?username=alexrodben&theme=react&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

## Trophies

![](https://github-profile-trophy.vercel.app/?username=alexrodben&theme=radical&no-frame=false&no-bg=false&margin-w=4)

## Top Contributed Repo

![](https://github-contributor-stats.vercel.app/api?username=alexrodben&limit=5&theme=dark&combine_all_yearly_contributions=true)
