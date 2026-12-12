<p align="right"><b>Español</b> · <a href="README.en.md">English</a></p>

<h1 align="center">Hola, soy Franco Calmette 👋</h1>

<p align="center">
  <b>Desarrollador web full-stack · Angular · .NET · TypeScript</b><br>
  Lima, Perú 🇵🇪 · Disponible para trabajo presencial, híbrido o remoto
</p>

<p align="center">
  <a href="https://francocalmette.netlify.app/"><img src="https://img.shields.io/badge/Portafolio-0F6E62?style=for-the-badge&logo=astro&logoColor=white" alt="Portafolio"/></a>
  <a href="https://www.linkedin.com/in/franco-andré-cm/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:francoandre.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## 🧑‍💻 Sobre mí

Construyo y opero software en producción de punta a punta: arquitectura, backend, frontend, despliegue y la observabilidad para saber cuándo algo falla. Me importan los resultados medibles, las decisiones documentadas y las pruebas que evitan regresiones.

- 🏫 **Único desarrollador** de una intranet escolar en producción (~240 estudiantes, 22 profesores, ~160 familias).
- ⛏️ Desarrollador full-stack en el equipo de un **ERP para operaciones mineras**.
- 🖥️ Asistente de sistemas: soporte técnico e infraestructura, incluida una migración de servidor a **Azure**.
- 📚 Estudio sistemas distribuidos, confiabilidad y diseño de sistemas ([knowledge](https://github.com/francoandreDev/knowledge)).

## 💼 Experiencia

### Asistente de Sistemas · Armattura S.A.C. — *nov. 2025 – actualidad*

**Intranet escolar** (Angular, .NET 10, EF Core, Azure SQL, SignalR, PWA, Capacitor)
- Asistencia biométrica: **más de 20.000 registros** desde abril; solo el 0,5 % cargado a mano.
- Correos a familias: **más de 15.500 enviados** (98 % entregados), detección de rebotes, lista negra y cero duplicados exactos gracias a un índice único.
- Observabilidad propia: errores agrupados por causa, correlación de punta a punta y latencia mediana de servidor ≈ **155 ms**.
- Escritura offline con cola local (WAL) en el navegador y generador de pruebas de carga k6 integrado.
- Diagnostiqué un bug de concurrencia de cinco meses (`DbContext` compartido en un `Task.WhenAll`), lo rastreé hasta el commit y lo corregí con una prueba de regresión.
- Lista para traspaso: **148 invariantes, 12 ADRs, 27 fitness functions y 3.896 tests de backend**.
- Arquitectura y decisiones propias; implementación asistida por IA con reglas de proceso y verificación.

**ERP minero** (Angular, .NET, SQL Server, Python)
- Pantallas estandarizadas: tablas responsive, filtros dinámicos, reportes PDF y exportaciones a Excel con marca de agua (más de 380 commits en el frontend).
- Rendimiento: paginación en servidor, Web Workers, carga diferida y caché de assets con Service Worker.
- App Android con Capacitor; permisos por rol y por usuario con expiración.
- Servicio de consulta vehicular y de transportistas con **FastAPI + Playwright**: 12 fuentes, límite de frecuencia, circuit breaker, reintentos con backoff y despliegue en contenedor.

**Infraestructura y soporte**
- Migración de un servidor físico a una **VM con Windows Server en Azure**: scripts de migración, copias de seguridad, separación por discos (carpeta SMB, SQL Server y datos de aplicaciones) y acceso por **WireGuard** sin exponer puertos.

### Desarrollador web · Agencia Online Consigue Ventas — *feb. 2025 – jun. 2025*
- Sitios con WordPress, Elementor y WooCommerce en un equipo remoto con Scrum.

## 🚀 Proyectos destacados

| Proyecto | Stack | Qué es |
| --- | --- | --- |
| **[Treevassion](https://treevassion.netlify.app/)** | Angular 21 · Three.js · Rust/WASM | Juego de navegador 3D de vóxeles: terreno procedural con biomas y cuevas, combate y crafting. PWA offline-first con SSR; la generación de terreno corre en Rust compilado a WASM. Repo privado. |
| **[mi cerebro](https://mibro.netlify.app/)** · [repo](https://github.com/francoandreDev/mi-cerebro) | Angular 21 · Capacitor · Tauri | Segundo cerebro local: notas, tareas, objetivos, calendario, recordatorios, libros y música. Los datos viven en una carpeta del usuario, sin nube. Web, Android, iOS y escritorio. |
| **[systems-mastery](https://kledge.netlify.app/)** · [repo](https://github.com/francoandreDev/knowledge) | Astro · MDX | Plataforma de autoestudio: 18 mundos y 246 unidades con ejercicios y demos en vivo, de la web a sistemas distribuidos y liderazgo técnico. |
| **[Escribir](https://remote-wrr.netlify.app/)** | JavaScript · GitHub API | Editor de notas tipo VS Code que guarda cada nota como Markdown en un repo de GitHub y sincroniza con commit, pull y push. Repo privado. |

**Otros proyectos:** [monitoreo](https://github.com/francoandreDev/monitoreo) (librería de captura de excepciones, TypeScript/Bun) · [Reservas-Cine](https://github.com/francoandreDev/Reservas-Cine) y [repo-tickets](https://github.com/francoandreDev/repo-tickets) (Angular + Spring Boot) · [tienda-virtual](https://github.com/francoandreDev/tienda-virtual) (e-commerce con Angular SSR y Spring Boot)

## 🧰 Stack

**Uso diario**

![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)

**También en proyectos**

![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)

**Herramientas y operaciones**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## 🎓 Formación y certificaciones

- **Universidad Privada del Norte**
- **Cisco CCNA** — Introduction to Networks · Switching, Routing and Wireless Essentials (2025)
- **EF SET English** — B2 Upper Intermediate (2024)
- **Academlo** — Desarrollo Web Full-Stack y Ciencias de la Computación; Estructuras de Datos y Algoritmos; Back-End Node; Back-End Django; React (2022)
