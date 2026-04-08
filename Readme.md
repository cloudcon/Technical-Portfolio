# 👨‍💻 Delphi & Full-Stack Developer — Portfolio

> These are **private repositories** — this README showcases the technologies, architecture, and scope of the projects I work on.

---

## 🖥️ SGCME — Sterilization Management System (Delphi Desktop)

**SGCME** is a full-featured **Win32 desktop application** built with **Delphi (Object Pascal)** for managing **Central Sterile Supply Departments (CSSD)** and hospital material processing. It has been running in **production for years** across multiple hospitals and sterilization facilities in Brazil.

### Tech Stack

| Technology | Purpose |
|---|---|
| **Delphi (Object Pascal)** | Core language — Win32 native application |
| **Microsoft SQL Server** | Relational database |
| **FastReport / Rave Reports** | Report generation (sterilization certificates, invoices, analytics) |
| **ACBr** | Brazilian fiscal components (NF-e, NFS-e, Sintegra, CNPJ lookup) |
| **Chromium Embedded Framework (CEF)** | Embedded browser for web-based views |
| **Indy / OpenSSL** | HTTP/HTTPS communication and cryptography |
| **XML / SOAP Web Services** | Integration with city halls (NFS-e) and SEFAZ (NF-e) |
| **Threads / Multithreading** | Background processing and async operations |

### Application Modules (~300+ screens)

| Module | Description |
|---|---|
| **CSSD Operations** | Batch processing, initial qualification, kit checking, expedition/dispatch, collection, re-entry of sterilized items, non-conformity management |
| **Products & Tracked Items** | Article catalog, surgical kits (composition/template), 2D barcode tracked items, packaging, expiration management, ANVISA registry |
| **Clients & Contracts** | Hospital/client registration, sectors, price tables (per client), monthly contracts, price exceptions, billing rules |
| **Financial** | Product & service invoices, accounts payable/receivable, payment orders, bank remittance files (CNAB), installment management |
| **Fiscal / Tax** | NFS-e (multi-municipality), NF-e, CFOP, tax calculation (IBPT), digital certificates A1/A3, XML import/download |
| **Reports** | Sterilization certificates (analytical/synthetic), productivity, consumption, delinquency, inventory, delivery/billing reports |
| **Security** | Access groups, per-screen permissions, machine license control, user management |
| **Integrations** | REST API Web Services (input/output), data sync with Krystalis platform |

### Key Technical Highlights

- **300+ VCL forms** with complex business logic
- **Multithreaded operations** for batch processing and background tasks
- **Complete fiscal stack** — NF-e/NFS-e emission integrated with ACBr (handles multiple Brazilian municipalities)
- **2D barcode tracking** — individual instrument traceability with unique codes
- **FEFO (First Expired, First Out)** — automated stock rotation for sterile items
- **Bank integration** — CNAB remittance file generation for automated billing
- **Report engine** — 50+ report templates for certificates, analytics, and audits
- **DB schema migrations** — managed SQL Server schema evolution scripts

---

## 📦 Additional Delphi Projects

### Cloudcon Financeiro
- **Purpose**: Financial management module — accounts payable/receivable, bank reconciliation, cash flow
- **Stack**: Delphi + SQL Server + DevExpress VCL + FastReport

### CloudTools
- **Purpose**: Internal tooling and utilities for operations management
- **Stack**: Delphi + SQL Server

### Financeiro (ERP Financial Core)
- **Purpose**: Core financial ERP system with custom VCL components library
- **Stack**: Delphi + SQL Server + Custom component suite + ACBr fiscal integration

### GeradorVO (Value Object Generator)
- **Purpose**: Code generation tool — auto-generates Value Object classes from database schema
- **Stack**: Delphi — developer productivity tool

### LicitaLive
- **Purpose**: Government bidding/procurement platform — manages tenders, proposals, and auction workflows
- **Stack**: Delphi + SQL Server + Web integration

### LiveCME
- **Purpose**: Real-time CSSD monitoring dashboard — live tracking of sterilization batches and equipment status
- **Stack**: Delphi + SQL Server + Real-time data

### SGCME_WEB
- **Purpose**: Web companion for SGCME — browser-based access to key CSSD features for field users
- **Stack**: Delphi (ISAPI/Web) + SQL Server + HTML/CSS/JS

### Custom VCL Component Library
- **Purpose**: Proprietary VCL component library used across all Delphi projects
- **Stack**: Delphi — reusable component development

---

## 📦 MiniWMS — Warehouse Management System (Full-Stack + Data Collectors)

**MiniWMS** is a complete **Warehouse Management System** built for a **beverage distribution company**. It integrates **handheld barcode data collectors** (coletores de dados) with a modern microservices backend and web admin panel, covering the full warehouse cycle: receiving, storage (addressing), picking, expedition, and auditing.

### Architecture

```
┌───────────────────────────────────────────────────────────────┐
│              Data Collectors (Handheld Devices)                │
│       LowJump (Delphi Console) · CloudImpress (Delphi)        │
│          DataMan300SyncApp (C# WinForms + Cognex SDK)         │
├───────────────────────────────────────────────────────────────┤
│                    Web Admin Panel                             │
│                 Angular 8 · Bootstrap 4                        │
│          ng-bootstrap · ngx-datatable · ngx-charts            │
├───────────────────────────────────────────────────────────────┤
│                  REST API (Microservices)                      │
│        Spring Boot 2.x · Spring Cloud Netflix                 │
│         Eureka (Service Discovery) · Zuul (API Gateway)       │
├───────────────────────────────────────────────────────────────┤
│                     Oracle Database                            │
│                   JPA / Hibernate                              │
├───────────────────────────────────────────────────────────────┤
│              Print & Label Services                            │
│      ImpressaoLowJump (Delphi) · FastReport / Rave Reports   │
└───────────────────────────────────────────────────────────────┘
```

### Subprojects

#### LowJump — Data Collector Console App
- **Purpose**: Handheld barcode scanner application for warehouse floor operations — receiving, storage addressing, picking, picking audit, stock adjustments, and address movements
- **Stack**: Delphi (Object Pascal) — **console application** (`{$APPTYPE CONSOLE}`) communicating via REST/JSON with the backend microservices
- **Modules**: Receiving (Recebimento), Storage (Armazenagem), Picking, Picking Audit (Auditoria), Address Movement (Movimentação Endereço), Stock Adjustment (Ajusta Estoque)
- **Architecture**: DTO/Model/Helper pattern with HTTP/JSON serialization layer, barcode label printing (Rave Reports)

#### MiniWMS Backend — Microservices
- **Purpose**: Backend API layer for all WMS operations, built as a microservices ecosystem
- **Stack**: Java 11 + Spring Boot 2.1.x, Spring Data JPA, Lombok, Oracle Database
- **Services**:
  - `lowjump-eureka-server-service` — Netflix Eureka service discovery
  - `lowjump-zuul` / `retaguarda-zuul` — Zuul API Gateway (routing & load balancing)
  - `lowjump-recebimento-service` — Receiving operations
  - `lowjump-nota-entrada-service` — Inbound invoice processing
  - `lowjump-enderecamento-service` — Warehouse addressing/slotting
  - `lowjump-geral-service` — General/shared operations
  - `lowjump-common-service` — Shared libraries across services

#### MiniWMS Frontend — Web Admin Panel
- **Purpose**: Web-based backoffice dashboard for warehouse management, monitoring, and configuration
- **Stack**: Angular 8, TypeScript 3.5, Bootstrap 4, ng-bootstrap, ngx-datatable, ngx-charts, SweetAlert2, ng-select

#### ImpressaoLowJump — Label Printer Service
- **Purpose**: Dedicated label printing application for WMS operations — shipping labels, DANFE (simplified fiscal document), expedition labels
- **Stack**: Delphi (Win32 GUI) + FireDAC + FastReport/Rave Reports

#### DataMan300SyncApp — Barcode Scanner Integration
- **Purpose**: Synchronization app for **Cognex DataMan 300** industrial barcode readers — auto-discovers scanners on the network, connects via Ethernet/Serial, and syncs scan data with the WMS
- **Stack**: C# (.NET Framework 4.5.2) + WinForms + Cognex DataMan SDK — system tray app with auto-reconnection

#### CloudImpress — Data Collector Operations (Legacy v1.3)
- **Purpose**: Console-based data collector app for warehouse operations including WMS (LPN — License Plate Number), expedition, receiving, and DANFE printing
- **Stack**: Delphi (Object Pascal) console application + DevExpress + REST/JSON

#### Checkout Retaguarda — Backoffice for Data Collectors
- **Purpose**: Desktop admin panel for managing data collector operations — product catalog, user permissions, supplier management, order series, vehicle management, and error category tracking
- **Stack**: Delphi (Win32 GUI, 35+ forms) + SQL Server + DevExpress VCL

### Key Technical Highlights

- **Multi-device support** — handheld barcode scanners (Delphi console), industrial fixed scanners (Cognex DataMan 300 via C#), and web browser
- **Microservices architecture** — Spring Cloud Netflix stack (Eureka + Zuul) for service discovery and API gateway
- **Full warehouse cycle** — receiving with NF-e invoice validation → address slotting → picking → audit → expedition
- **Barcode-driven operations** — all warehouse floor operations triggered by barcode scanning (1D/2D)
- **Label printing pipeline** — dedicated print service with multiple report templates (shipping, DANFE, expedition)
- **Divergence management** — automatic detection and resolution workflow for receiving and picking discrepancies

---

## 🤝 Distribution Platform — Additional Projects

### Partner Portal
- **Purpose**: Web portal for business partners (suppliers, distributors) — sales tracking, reports, and operational dashboards
- **Stack**: React 16 (Frontend) + Laravel 5.5 / PHP 7 (Backend API) + Oracle Database (via yajra/laravel-oci8) + Redis

### Web Backoffice v2.0
- **Purpose**: Web-based backoffice for distribution operations — reports, administration, and operational management
- **Stack**: Java (VRaptor 4 MVC framework) + JasperReports 6.3 + Oracle Database + WAR deployment

### Multi-Brand Chat System
- **Purpose**: Embeddable real-time chat widgets customized per brand/client — deployed across 6+ brand variants
- **Stack**: ASP.NET (C#) + SignalR + IIS + JavaScript/HTML/CSS

### Database Migration Tool
- **Purpose**: Automated database schema update/migration tool for the distribution platform ecosystem
- **Stack**: Delphi (Win32 GUI) + FireDAC + SQL Server

---

## 🏥 Krystalis — Hospital Logistics & CSSD Platform (Full-Stack SaaS)

**Krystalis** is the modern **SaaS evolution** of SGCME — a complete rewrite from Win32 desktop to a cloud-native web platform. It manages the entire operational cycle of CSSD and hospital material processing with **full traceability**, fiscal compliance, and bidirectional integration with the legacy Delphi system.

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend                             │
│              Angular 21 (Standalone Components)             │
│          Bootstrap 5 · ng-bootstrap · Angular Material      │
├─────────────────────────────────────────────────────────────┤
│                     REST API (v1/)                          │
│           Spring Boot 4.x · Spring Security                 │
│          OAuth2 Resource Server · JWT (jjwt)                │
├──────────────────────┬──────────────────────────────────────┤
│   PostgreSQL         │          Redis                       │
│   Multi-tenant       │          Cache                       │
│   (schema-based)     │          Session                     │
├──────────────────────┴──────────────────────────────────────┤
│                    Infrastructure                           │
│         Docker Compose · Cloudflare R2 (S3)                 │
│              Flyway Migrations · Firebase                   │
└─────────────────────────────────────────────────────────────┘
```

### Backend Stack

| Technology | Version | Purpose |
|---|---|---|
| **Java** | 24 | Core language |
| **Spring Boot** | 4.0.5 | Framework |
| **Spring Data JPA / Hibernate** | (managed) | ORM & data access |
| **Spring Security + OAuth2** | (managed) | Authentication & authorization |
| **Spring Cache + Redis** | (managed) | Distributed cache |
| **PostgreSQL** | latest | Database (schema-based multi-tenancy) |
| **Flyway** | (managed) | Schema versioning (110+ migrations) |
| **Lombok** | (managed) | Boilerplate reduction |
| **SpringDoc OpenAPI** | 2.8.12 | Interactive API docs (Swagger UI) |
| **JJWT** | 0.12.6 | JWT token generation & validation |
| **Firebase Admin SDK** | 9.5.0 | Push notifications |
| **JasperReports** | 7.0.3 | PDF report generation |
| **AWS SDK v2** | 2.36.2 | Asset storage (Cloudflare R2/S3) |
| **HAPI HL7 v2** | 2.5.1 | Hospital integration HL7 v2.5 |
| **HAPI FHIR R4** | 7.6.0 | Hospital integration FHIR R4 |

### Frontend Stack

| Technology | Version | Purpose |
|---|---|---|
| **Angular** | 21 | SPA framework (standalone components) |
| **TypeScript** | latest | Static typing |
| **Bootstrap 5** | 5.x | Layout & responsiveness |
| **ng-bootstrap** | latest | Native Bootstrap components for Angular |
| **Angular Material + CDK** | latest | Advanced UI components |
| **ngx-translate** | latest | Internationalization (i18n) |
| **ngx-datatable** | latest | Paginated tables with virtual scroll |
| **ng-select** | latest | Searchable selects with virtual scroll |
| **SweetAlert2** | latest | Confirmation modals |
| **ApexCharts / ECharts** | latest | Charts & dashboards |
| **FullCalendar** | latest | Calendar & scheduling |

### Key Features

- 🔄 **Full sterilization cycle** — reception, washing, inspection, kit assembly, sterilization, storage, and dispatch
- 📦 **Unit-level traceability** — each tracked instrument has a unique 2D barcode with full processing history
- 🏢 **Multi-tenancy** — each hospital/facility runs in an isolated PostgreSQL schema
- 👥 **Granular RBAC** — atomic permissions configurable per role group (100+ actions)
- 🔗 **Healthcare integrations** — HL7 v2.5, FHIR R4, bidirectional sync with legacy Delphi
- 🏭 **Equipment management** — autoclaves, washers, thermo-disinfectors with parametric monitoring
- 📊 **OPME tracking** — traceability for Orthoses, Prostheses & Special Materials

### Architectural Patterns

- **Clean Architecture** — clear separation between domain, service, and controller
- **SOLID** — Single Responsibility per service/controller (1 class = 1 operation)
- **Soft-delete** — records are never physically deleted
- **SnowflakeId** — distributed IDs (no auto-increment)
- **FEFO** — First Expired, First Out for sterile inventory
- **Standalone Components** — no NgModules in Angular
- **Wizard Pattern** — guided creation flows with steps

---

## 📊 Project Metrics

| Metric | Value |
|---|---|
| **Flyway migrations** | 110+ (and growing) |
| **Legacy screens (Delphi)** | ~300+ forms (.dfm) |
| **Delphi projects maintained** | 12+ (SGCME, Financeiro, CloudTools, LicitaLive, LiveCME, SGCME_WEB, GeradorVO, Custom VCL Library, LowJump, CloudImpress, ImpressaoLowJump, Checkout Retaguarda, DB Migration Tool) |
| **MiniWMS microservices** | 7 Spring Boot services (Eureka, Zuul, Recebimento, Nota Entrada, Endereçamento, Geral, Common) |
| **Data collector apps** | 3 (LowJump/Delphi Console, DataMan300SyncApp/C#, CloudImpress/Delphi Console) |
| **Business modules** | Master Data, CSSD Operations, OPME, Financial, Fiscal, Integrations, Security, WMS (Receiving, Storage, Picking, Expedition) |
| **JPA Entities** | 50+ (and growing) |
| **External integrations** | HL7 v2.5, FHIR R4, NFS-e, Legacy Delphi API, IoT equipment, Cognex DataMan 300 barcode scanners |

---

## 🧑‍💻 My Role & Contributions

### Delphi (Legacy Systems)
- **Full ownership** of the SGCME desktop system — features, bug fixes, fiscal compliance
- **Multiple Delphi projects** — financial ERP, procurement, real-time monitoring, web companion
- **Custom VCL components** — proprietary component library shared across projects
- **Fiscal compliance** — NF-e/NFS-e integration with ACBr for Brazilian tax requirements
- **Database management** — SQL Server schema design, optimization, and migration scripts
- **Code generation tooling** — built GeradorVO to automate repetitive coding tasks
- **Data collector apps** — console-based applications (LowJump, CloudImpress) for handheld barcode scanners used in warehouse floor operations

### WMS & Logistics (MiniWMS)
- **Microservices architecture** — designed and built 7 Spring Boot services with Netflix Eureka + Zuul
- **Multi-device integration** — Delphi console apps for handheld scanners, C# app for Cognex industrial scanners, Angular web panel
- **Full warehouse cycle** — receiving, invoice validation, address slotting, picking, audit, expedition, label printing
- **Partner portal** — React + Laravel platform for external business partners
- **Multi-brand chat system** — ASP.NET/SignalR chat widgets deployed across 6+ brand variants

### Full-Stack (Modern Platform — Krystalis)
- **Complete architecture** of the new system (backend + frontend + database)
- **Database modeling** — multi-tenant schema with 110+ versioned migrations
- **Full-stack implementation** — from JPA entities to Angular components
- **REST API design** — versioned API with OpenAPI documentation
- **Healthcare integrations** — HL7 v2.5 and FHIR R4 standards
- **Gradual migration** — bidirectional sync between legacy Delphi and modern platform
- **RBAC system** — granular permissions with 100+ atomic actions

---

## 📫 Contact

> These are private projects. Source code is not publicly available, but I'm happy to provide demos and discuss the architecture, design decisions, and technical challenges involved.

---

<p align="center">
  <img src="https://img.shields.io/badge/Delphi-Object_Pascal-EE1F35?style=for-the-badge&logo=delphi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-24-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.0.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-Multi--tenant-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-Latest-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-Cache-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/HL7_FHIR-R4-FF6B35?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/DevExpress-VCL-FF7200?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ACBr-Fiscal-009639?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Spring_Cloud-Netflix-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/React-16-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Laravel-5.5-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-.NET_4.5-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/Oracle-Database-F80000?style=for-the-badge&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/Cognex-DataMan_SDK-003DA5?style=for-the-badge" />
</p>

