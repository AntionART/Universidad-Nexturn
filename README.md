<div align="center">

<img src="Logo/LOGO.png" alt="NexTurn" width="96">

# NexTurn

**La plataforma integral que organiza la operación hospitalaria, atención al paciente, cruce de autorizaciones, talento humano y facturación médica en instituciones de salud.**

![Versión](https://img.shields.io/badge/versión-3.1.0-2563eb)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Express%20o%20superior-CC2927?logo=microsoftsqlserver&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-sin%20frameworks-F7DF1E?logo=javascript&logoColor=black)
![Tiempo real](https://img.shields.io/badge/tiempo%20real-Server--Sent%20Events-0ea5e9)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%20%7C%20Linux%20%7C%20Docker-64748b)

</div>

---

> ⚠️ **Proyecto propietario — código fuente reservado**
>
> Este repositorio corresponde a la **presentación académica** del proyecto NexTurn.
> El código fuente completo es software propietario y se encuentra bajo licencia privada.
> © 2026 Daniel David Arteaga Pérez. Todos los derechos reservados.

---

## ¿Qué es NexTurn?

NexTurn reúne en un solo sistema:

- 🏥 **Turnos presenciales y kiosco táctil** de autoservicio para pacientes
- 📋 **Solicitudes multicanal** de cita (formulario web, QR, correo institucional, órdenes médicas)
- 🔀 **Cruce algorítmico de autorizaciones** con el sistema clínico (EPS / RIPS / Agenda)
- 🌴 **Gestión laboral de vacaciones** (CST Art. 186) con semáforo y kárdex
- 📄 **Escaneo y unión de soportes** de facturación (pdf-lib, ensamble automático)
- 📬 **Bandeja institucional de PQRS** multibuzón con trazabilidad
- 📊 **Indicadores en tiempo real** del equipo y la operación por sede

Corre en un servidor de la red local, se usa desde el navegador y se conecta en solo lectura al sistema clínico/ERP de la institución.

---

## Tecnologías utilizadas

| Capa | Tecnología |
|------|------------|
| Backend | Node.js ≥ 18, HTTP nativo (sin Express) |
| Base de datos | Microsoft SQL Server (Express o superior) |
| Tiempo real | Server-Sent Events (SSE) |
| Frontend | JavaScript sin frameworks, HTML5/CSS3 |
| Autenticación | JWT + licencia criptográfica Ed25519 |
| PDF | pdf-lib (fusión y ensamble de documentos) |
| Escritorio | Electron (app supervisor) |
| Despliegue | Docker / Docker Compose / Windows Service |

---

## Módulos del sistema

| Módulo | Descripción |
|--------|-------------|
| Atención presencial | Cola de turnos, panel médico, pantalla TV, kiosco táctil |
| Cruce de autorizaciones | Algoritmo doble cruce EPS vs RIPS vs agenda activa |
| Solicitudes multicanal | Formulario web, QR, correo IMAP, órdenes médicas |
| Soportes y facturación | Radicación, fusión automática y auditoría PGP de documentos |
| Vacaciones | Liquidación CST Art. 186, semáforo, cartas oficiales |
| PQRS | Gestión multibuzón con estados y trazabilidad |
| Informes por sede | Reportes comparativos de productividad |
| Recordatorios | Motor de envío de correos a pacientes (doble confirmación) |
| Licencias | Validación criptográfica por hardware |

---

## Capturas de pantalla

> Todas las capturas son de una instalación de demostración con datos ficticios.

| Inicio del día | Panel de Atención |
|---|---|
| ![Inicio](docs/screenshots/inicio.png) | ![Panel de Atención](docs/screenshots/panel-atencion.png) |
| **Formulario / QR** | **Correo Electrónico** |
| ![Formulario / QR](docs/screenshots/formulario-qr.png) | ![Correo Electrónico](docs/screenshots/correo-electronico.png) |
| **Órdenes médicas** | **Soportes** |
| ![Órdenes médicas](docs/screenshots/ordenes-medicas.png) | ![Soportes](docs/screenshots/soportes.png) |
| **Estadísticas de solicitudes** | **Estadísticas de soportes** |
| ![Estadísticas Formulario / QR](docs/screenshots/estadisticas-formulario.png) | ![Estadísticas Soportes](docs/screenshots/estadisticas-soportes.png) |

---

## Estado del proyecto

✅ En producción activa en instituciones de salud  
✅ Versión 3.1.0 estable  
✅ Múltiples sedes operando simultáneamente  
✅ Integración con sistemas clínicos hospitalarios reales  

---

## Autor y contribuidores

**Daniel David Arteaga Pérez** — [Antion](https://github.com/AntionART)

**Diego Andrés Villamizar Flores** — Programador

---

*Este repositorio es de uso exclusivamente académico/referencial. Para información sobre licenciamiento comercial, contactar al autor.*
