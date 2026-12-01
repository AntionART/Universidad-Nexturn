# Arquitectura del Sistema — NexTurn v3.1.0

> © 2026 Daniel David Arteaga Pérez. Documentación de arquitectura de referencia.

## 1. Visión General

**NexTurn** es una plataforma web hospitalaria monolítica modular construida sobre **Node.js (≥ 18)** sin frameworks HTTP externos, con persistencia en **Microsoft SQL Server** y comunicación reactiva en tiempo real mediante **Server-Sent Events (SSE)**.

```mermaid
flowchart LR
    subgraph Clientes["Clientes (Navegador / Red Local)"]
        SPA["SPA Personal (index.html)"]
        Kiosco["Kiosco Táctil (kiosco.html)"]
        TV["Pantalla TV (pantalla-tv.html)"]
        Anuncios["Anuncios (pantalla-anuncios.html)"]
    end

    subgraph Servidor["Servidor NexTurn (server.js + lib/)"]
        HTTP["Enrutador REST + Auth JWT"]
        SSE["Gestor SSE Tiempo Real"]
        Core["34 Módulos de Dominio (lib/)"]
        Lic["Validador Ed25519"]
    end

    subgraph Datos["Persistencia e Integraciones"]
        SQL[("SQL Server (NexTurn DB)")]
        ERP[("ERP / Sistema Clínico (Solo Lectura)")]
        IMAP["Buzones IMAP / SMTP"]
    end

    SPA <--> HTTP
    Kiosco <--> HTTP
    TV <-- SSE --> SSE
    Anuncios <-- SSE --> SSE
    HTTP --> Core
    Core <--> SQL
    Core -. solo lectura .-> ERP
    Core <--> IMAP
    Lic --> HTTP
```

---

## 2. Capas del Sistema

| Capa | Responsabilidad | Tecnología |
|------|-----------------|------------|
| **Presentación** | SPA asistencial, kiosco táctil de autoservicio, pantallas TV con síntesis de voz (Web Speech API) | HTML5, CSS3, JavaScript Vanilla |
| **Transporte y Tiempo Real** | Servidor HTTP nativo, API REST y difusión de eventos de turnos en vivo | Node.js `http`, Server-Sent Events (`sse.js`) |
| **Seguridad y Licenciamiento** | Autenticación JWT, hashing de contraseñas, control de roles/permisos y validación criptográfica por hardware | `jsonwebtoken`, `bcrypt`, Ed25519 (`licencia.js`) |
| **Lógica de Dominio** | Turnos, cruce EPS vs RIPS/agenda, vacaciones CST Art. 186, fusión PDF de soportes, PQRS, informes | 34 módulos en `lib/` (`14,066` líneas totales) |
| **Persistencia** | Pool transaccional, migraciones idempotentes, respaldos automáticos y replicación | Microsoft SQL Server (`mssql`) |
| **Despliegue y Operación** | Contenedores, servicio Windows, panel supervisor y app de escritorio | Docker, PM2, Electron |

---

## 3. Inventario de Módulos (`lib/` y `server.js`)

- **Núcleo e Infraestructura:** `server.js`, `config.js`, `constants.js`, `db.js`, `http.js`, `sse.js`, `auth.js`, `roles.js`, `permisos.js`, `usuarios.js`, `licencia.js`, `branding.js`
- **Atención al Paciente y Turnos:** `turnos.js`, `inicio.js`, `media.js`, `agendamiento.js`, `agendaweb.js`, `ordenes.js`, `externo.js`
- **Cruce Clínico y Auditoría:** `panacea.js` (solo lectura ERP), `nuevaeps.js`, `auditoria.js`, `auditoriapgp.js`, `soportes.js` (`pdf-lib`), `csv.js`
- **Talento Humano y Comunicaciones:** `vacaciones.js` (CST Art. 186), `pqr.js`, `correosweb.js`, `recordatorios.js` (`nodemailer`, `imap`)
- **Analítica y Respaldos:** `stats.js`, `informesede.js`, `backups.js`, `respaldo.js`, `respaldobd.js`, `respaldogithub.js`

---

## 4. Seguridad y Protección de Datos

- **Solo lectura sobre sistemas externos:** La conexión al ERP hospitalario (`panacea.js`) y a los buzones IMAP opera estrictamente en modo de solo lectura.
- **Control de acceso:** Sesiones firmadas con JWT y permisos granulares por sede y rol (`roles.js`, `permisos.js`).
- **Cumplimiento:** Diseñado para operar en red local institucional bajo lineamientos de protección de datos personales (Ley 1581 de 2012 en Colombia).
