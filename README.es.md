<div align="center">

[English](README.md) · **Español**

# George Alexandher Rodríguez Benitez

### Ingeniero de Software Full Stack · Android y Backend · IoT / Sistemas Embebidos

📍 Ciudad de Guatemala, Guatemala · Disponibilidad inmediata · Presencial o híbrido · Disponible para viajar (pasaporte vigente)

[![Email](https://img.shields.io/badge/Email-alexrodriguezbenitez%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:alexrodriguezbenitez@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-alexrodben-0077B5?logo=linkedin&logoColor=white)](https://linkedin.com/in/alexrodben)
[![Portafolio](https://img.shields.io/badge/Portafolio-alexrodben.github.io-222222?logo=githubpages&logoColor=white)](https://alexrodben.github.io)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-Perfil-FE7A16?logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/19855832)
[![Discord](https://img.shields.io/badge/Discord-alexrodben-5865F2?logo=discord&logoColor=white)](https://discord.gg/alexrodben)

</div>

---

## Perfil profesional

Ingeniero de software con **más de 9 años en tecnología**. Empecé en administración de sistemas y soporte de software a nivel nacional, y hoy construyo productos de punta a punta: microservicios en **Spring Boot**, **Laravel** y **Node.js** desplegados en **AWS** con Docker y CI/CD, interfaces web en **Vue.js** y **React**, y aplicaciones **Android (Kotlin)** integradas con hardware a medida (**ESP32 / Arduino**, MDB/DEX).

Sistemas que tengo funcionando en producción:

- Control remoto en tiempo real de una **flota de 45 máquinas vending operando 24/7**.
- Un **sistema de facturación electrónica integrado con el FEL de la SAT**, con **más de 2 años** en producción, que hoy evoluciona a un ERP SaaS multiempresa.

Lideré un **equipo de 4 personas** en la instalación de kioscos médicos en Digital MD.

---

## Experiencia profesional

### Global Software Factory · *Julio 2021 – Octubre 2026*
*Trayectoria continua con el mismo equipo y jefatura; la planilla cambió según el proyecto.*

#### Ingeniero Desarrollador de Aplicaciones (Full Stack) — **Global Software Factory** (Guatemala)
*Noviembre 2024 – Octubre 2026*

- Desarrollé y evolucioné las **aplicaciones Android** que operan una **flota de 45 máquinas vending**: **v1** en Java Android con un servidor Ubuntu que controlaba la máquina; **v2** en Java con servicios seriales nativos; **v3** en Kotlin, con una app de servicio (driver) conectada por AIDL a apps de vista, para tener distintas interfaces con un mismo controlador. Comunicación serial/BLE con ESP32/Arduino, protocolos MDB/DEX y placas de control diseñadas a medida.
- Implementé y evolucioné el **control remoto en tiempo real** (despacho, apertura de puertas, reinicios y configuración) en tres versiones: **v1** Node.js (Express + WebSockets) en un VPS Ubuntu; **v2** serverless con AWS Lambda y API Gateway; **v3** con **MQTT**, para reducir el consumo de red, evitar desconexiones en redes inestables y escalar de unas pocas conexiones a la flota completa, en operación 24/7.
- Construí **microservicios en Java / Spring Boot** (autenticación, ventas, estadísticas, facturación y pasarelas de pago).
- Analicé requerimientos funcionales y diseñé los modelos de datos y la arquitectura de los microservicios y plataformas web de la flota vending.
- Desarrollé en **React** la aplicación web de control y monitoreo de la flota, con **Laravel + React** la plataforma de soporte para el área técnica, y en **Vue.js** el frontend de sistemas de facturación, todos sobre esos backends.
- Administré infraestructura en **AWS** (EC2, Route 53, S3, Lambda, API Gateway) y VPS con servicios y puentes externos.
- **Logro:** escalé la plataforma de gestión de dispositivos IoT a nivel multicliente, optimizando la sincronización entre hardware, backend y aplicaciones.

<details>
<summary><b>Detalle de la arquitectura Android</b></summary>

- **Driver** — controladores y servicios AIDL que operan la máquina: pasarelas de pago, impresión física y comunicación a nivel de bytes con los dispositivos.
- **Core** — librería compartida con los controladores principales, heredada por los módulos de UI para acelerar la salida de nuevos clientes.
- **UI** — apps específicas por cliente sobre una misma capa de API, con marca y flujos propios.
- **Hardware** — control de motores y accesorios en equipos sin soporte nativo MDB/DEX mediante matrices de relés y circuitos con transistores/MOSFET, con placas diseñadas a medida para cada equipo.

</details>

#### Ingeniero y Desarrollador de Aplicaciones Móviles — **Digital MD** (El Salvador)
*Junio 2026 – Octubre 2026* · Asignación en paralelo a Digital MD, empresa del grupo — proyecto de kioscos médicos y continuidad de la flota vending

- Lideré un equipo de 4 personas durante la instalación y puesta en marcha de kioscos médicos.
- Continué el desarrollo de las aplicaciones y servicios de la flota vending, y desarrollé en **React** el frontend del expediente médico de los kioscos, con los datos del backend conectado al kiosco.

#### Técnico en Informática de Software Local — outsourcing de GSF para **Muhlbauer ID Services** (proyecto RENAP)
*Julio 2021 – Diciembre 2024* · Ingresé a GSF como Desarrollador Java Junior y pasé a soporte de software de nivel 2 y 3; desde octubre 2021, en planilla de Muhlbauer.

- Diagnostiqué fallas a partir de logs en una red de **más de 700 equipos a nivel nacional** (incluidas las sedes de RENAP) y documenté hallazgos para el equipo de desarrollo (Java, microservicios).
- Identifiqué que la mayoría de las fallas se resolvía reiniciando los servicios en el orden correcto y **lo automaticé en un script de autoservicio** para usuarios finales, **reduciendo las visitas de campo en un 90%**; también creé scripts de actualización masiva para el equipo técnico.
- Durante el despliegue de un proyecto, **coordiné junto a otro compañero a un equipo de 22 personas**, como enlace entre el personal en campo y la jefatura.
- **Logro:** aceleré los ciclos de actualización y reduje la dependencia de soporte presencial, contribuyendo al cumplimiento de los SLA.

### Encargado de IT / Administrador de Sistemas — **Distribuidora de Viniles, S.A.**
*Enero 2017 – Junio 2021*

- Responsable de la operación completa de TI de **3 empresas de ventas al por mayor**: sistemas, servidores Windows Server (Active Directory) y Linux —incluidos servidores físicos en el data center de Tigo, administrados de forma remota—, redes y cableado estructurado, impresoras y CCTV.
- Desarrollé software interno web y Android (Java, PHP, Laravel, JavaScript, SQL Server, MySQL, servicios web SOAP) para conciliación bancaria y control de inventarios.
- Tuve a cargo a un colaborador de TI y coordiné a practicantes.

---

## Proyectos destacados

### 🧾 Factura Max — Facturación electrónica FEL
*Proyecto de graduación · más de 2 años en producción con un cliente real*

`Laravel 12` `React (Vite/Redux)` `Flutter` `JWT` `MySQL` `GitHub Actions` `FEL/SAT`

Monorepo de tres aplicaciones sobre una única API REST: panel administrativo web y app móvil para vendedores y cobradores. Gestiona clientes, inventario, cotizaciones, pedidos, compras, ventas, cuentas por cobrar y bancos, y certifica facturas ante la SAT mediante un certificador FEL. Pruebas de dominio en CI y builds automatizados para producción y sandbox.

### 📊 LedgerFlow — ERP SaaS multiempresa
*Reconstrucción desde cero de Factura Max · en desarrollo*

`Laravel` `Inertia` `Vue 3` `Tailwind` `Filament` `Laravel Reverb` `Pest` `Docker`

Plataforma multi-tenant donde un usuario administra varias empresas con roles distintos: contabilidad de partida doble con asientos automáticos, inventario, compras, ventas, nómina, conciliación bancaria y actualizaciones en tiempo real. Integración FEL (Digifact V2) con facturas, notas de crédito/débito, factura especial y exportación, con emisión idempotente. **Más de 270 pruebas automatizadas** y entorno completo en Docker.

### 🤖 Robot de combate, categoría libre — 🥇 1er lugar
*Competencia universitaria, UMG Guastatoya · Octubre 2026*

`Arduino` `FlySky RC` `Drivers IBT-2 (PWM)` `Electrónica de potencia` `Soldadura`

Robot de casi 50 lb que diseñé y construí desde cero para mi equipo: chasis y armadura soldados, tracción con motores de taladro (45 N·m por rueda) y baterías AGM de 12 V, y arma giratoria por cadena con disco de freno. Control con Arduino, radio FlySky y drivers IBT-2 (PWM).

---

## Educación

**Universidad Mariano Gálvez de Guatemala** — Ingeniería en Sistemas
*2017 – 2026* · Pensum cerrado en noviembre 2026 (250 de 250 créditos); proceso de graduación en 2027. Proyecto de graduación: Factura Max.

**Instituto Guatemalteco Español** — Perito Contador con Orientación en Computación
*2014 – 2016*

---

## Habilidades técnicas

| Área | Tecnologías |
|---|---|
| **Backend** | Java, Spring Boot, Node.js (Express), PHP, Laravel (Inertia, Filament, Reverb), C# / .NET (formación), APIs REST, microservicios, JWT, multi-tenancy, MQTT, WebSockets, Pest, Git |
| **Frontend** | Vue 3, React, Angular y AngularJS, Tailwind CSS, JavaScript, TypeScript |
| **Móvil** | Kotlin, Android SDK, AIDL, arquitectura multi-módulo, Flutter, React Native |
| **IoT y embebidos** | ESP32, Arduino, protocolos MDB/DEX, serial/BLE, diseño de placas, electrónica de potencia, control de motores PWM, soldadura |
| **Cloud y DevOps** | AWS (EC2, Route 53, S3, Lambda, API Gateway), Microsoft Azure (conocimientos básicos), Docker, CI/CD (GitHub Actions), VPS Linux (Ubuntu) y servidores físicos, Firebase, HomeLab propio |
| **Bases de datos** | MySQL, MariaDB, SQL Server, SQLite, procedimientos almacenados (formación académica y curso de Oracle) |
| **Análisis y diseño** | UML (casos de uso, actividades, estados y clases), modelos entidad-relación, modelado de datos, documentación técnica |
| **Formación complementaria** | C# / .NET en consola y Windows Forms (minijuegos y punto de venta como proyecto de curso), compilador académico para un lenguaje propio (análisis léxico y sintáctico con detección de errores), proyectos de aprendizaje en C y Go |
| **Redes y sistemas** | CCNA, Linux, Unix, administración de sistemas, cableado estructurado, CCTV, soporte de hardware |
| **Liderazgo** | Coordinación de equipos técnicos, despliegues en campo, cumplimiento de SLA, documentación técnica |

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

## Certificaciones y cursos

| Curso | Institución | Fecha |
|---|---|---|
| AWS Cloud Architecting (60 h) | INTECAP | Jul–Nov 2026 |
| Administrador de Equipos de Red y Telecomunicaciones CISCO (certificado ocupacional nivel medio) | INTECAP | Ene 2020 |
| CCNA Routing and Switching: Introducción a redes | Cisco Networking Academy / INTECAP | Abr 2019 |
| CCNA Routing and Switching: Principios básicos de routing y switching | Cisco Networking Academy / INTECAP | Jul 2019 |
| Networking Essentials (70 h) | Cisco Networking Academy / INTECAP | Dic 2018 |
| Fundamentos y Programación Básica C# y .NET Core | Udemy | 2019 |
| Sistema de Ventas Profesional en C#, SQL Server y .NET Framework | Udemy | 2019 |
| Desarrollador de Aplicaciones para Java y Android | INTECAP | 2020 |
| Programación con Java, nivel intermedio (20 h) | INTECAP | Jul 2018 |
| Programación con JavaScript, básico y complementario (40 h) | INTECAP | Nov–Dic 2018 |
| Programación Web con PHP Avanzado (20 h) | INTECAP | Sep 2017 |
| Programming Essentials in Python (40 h) | Cisco / INTECAP | Mar 2019 |
| C++ Essentials, Linux Essentials, Cybersecurity Essentials | Cisco / INTECAP | 2019 |
| Inglés técnico (comprensión oral y escrita) | INTECAP | Ago 2019 |

---

## Idiomas

- **Español** — Nativo
- **Inglés** — Intermedio (lectura técnica y documentación); cursado hasta Avanzado 4 en la Escuela de Idiomas de la UMG (2025–2026)

---

## Actividad en GitHub

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=alexrodben&theme=react&include_all_commits=true&count_private=true&locale=es"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=alexrodben&theme=react&layout=compact&locale=es"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=alexrodben&theme=react&locale=es"/>

<img src="https://github-profile-trophy.vercel.app/?username=alexrodben&theme=radical&margin-w=4"/>

</div>

---

<div align="center">

📄 CV completo en PDF disponible a solicitud — escríbeme por [correo](mailto:alexrodriguezbenitez@gmail.com) o [LinkedIn](https://linkedin.com/in/alexrodben).

</div>
