# LTI - Applicant Tracking System

## Documento de Diseño del Sistema

---

## Indice

1. [Análisis del Producto](#1-análisis-del-producto)
2. [Lean Canvas](#2-lean-canvas)
3. [Casos de Uso](#3-casos-de-uso)
4. [Modelo de Datos](#4-modelo-de-datos)
5. [Diseño del Sistema](#5-diseño-del-sistema)
6. [Diagrama C4](#6-diagrama-c4)
7. [Especificación de API](#7-especificación-de-api)
8. [Pruebas y QA](#8-pruebas-y-qa)
9. [Roadmap y Sprints](#9-roadmap-y-sprints)

---

## 1. Análisis del Producto

### 1.1 ¿Qué es un ATS?

Un ATS (Applicant Tracking System) es un software que centraliza y automatiza el proceso de reclutamiento desde la publicación de vacantes hasta la contratación.

**Funcionalidades core:**

1. **Gestión de vacantes y publicación multi-canal**: Creación y distribución automática en job boards
2. **Recepción y parsing automático de CVs**: Extracción estructurada de datos de candidatos
3. **Filtrado y ranking de candidatos**: Scoring y clasificación según criterios definidos
4. **Workflow de entrevistas y evaluaciones**: Gestión del proceso de selección colaborativo
5. **Reporting y analíticas del pipeline**: Métricas de rendimiento del proceso de contratación

### 1.2 Beneficios de Implementar un ATS Moderno

1. **Reducción de tiempo de contratación**: 40-50% menos tiempo al automatizar tareas repetitivas
2. **Mejora en calidad de contratación**: Procesos estandarizados reducen sesgos y mejoran fit cultural
3. **ROI medible**: Reducción de costos operativos de HR en 30% y mejor tracking de métricas

### 1.3 ATS Populares en el Mercado

| ATS            | Fortaleza                                | Debilidad                                |
| -------------- | ---------------------------------------- | ---------------------------------------- |
| **Greenhouse** | UX intuitiva y workflows personalizables | Precio elevado para PYMEs                |
| **Lever**      | CRM integrado para nurturing de talento  | Curva de aprendizaje pronunciada         |
| **BambooHR**   | Suite completa de HRIS + ATS             | Funcionalidades de reclutamiento básicas |

### 1.4 Características Diferenciadoras de LTI

#### Smart Screening AI

Filtrado inteligente que aprende de decisiones previas de hiring managers. Reduce screening manual en 70% manteniendo transparencia en criterios de selección.

**Ventaja competitiva**: Precisión adaptativa vs. reglas estáticas de competidores.

#### Collaborative Hiring Hub

Panel unificado donde hiring managers, recruiters y entrevistadores comentan, puntían y deciden en tiempo real sobre candidatos. Elimina emails y silos de información.

**Ventaja competitiva**: Decisiones 3x más rápidas vs. workflows tradicionales por email.

#### Interview Autopilot

Agendamiento automático bi-direccional que sincroniza calendarios, envía recordatorios y genera guías de entrevista personalizadas por rol. Libera 5+ horas semanales de coordinación por recruiter.

**Ventaja competitiva**: Experiencia candidato superior con cero fricción administrativa.

---

## 2. Lean Canvas

### 2.1 Problema

1. **Screening manual consume 60% del tiempo de recruiters**: Revisión repetitiva de CVs sin valor añadido
2. **Coordinación fragmentada en emails/chats**: Información dispersa ralentiza decisiones de hiring
3. **Falta de trazabilidad y métricas**: Imposibilidad de optimizar el proceso sin datos consistentes

### 2.2 Segmentos de Clientes

-   **Principal**: PYMEs tech (50-200 empleados) con equipos de HR de 2-5 personas y alta rotación de contrataciones
-   **Secundario**: Startups en crecimiento (20-50 empleados) sin proceso estructurado de hiring

### 2.3 Propuesta de Valor Única

"Reduce el tiempo de contratación en 50% mediante IA adaptativa y colaboración en tiempo real, sin complejidad enterprise"

### 2.4 Solución

1. **Smart Screening AI**: Filtrado inteligente que aprende de decisiones previas
2. **Collaborative Hiring Hub**: Workspace unificado para decisiones en tiempo real
3. **Interview Autopilot**: Agendamiento automático bi-direccional con guías personalizadas

### 2.5 Canales

1. **Inbound**: Marketing de contenido SEO (guías de hiring, templates) + freemium con límite de vacantes
2. **Partnerships**: Integraciones con LinkedIn, Indeed y plataformas de HRIS existentes
3. **Sales directo**: Outbound a PYMEs tech identificadas en LinkedIn

### 2.6 Flujos de Ingresos

**Modelo SaaS por suscripción mensual**:

-   Tier Starter: $199/mes (hasta 10 vacantes activas, 2 usuarios)
-   Tier Growth: $499/mes (vacantes ilimitadas, hasta 10 usuarios, API access)
-   Tier Enterprise: Custom (SSO, soporte dedicado, onboarding personalizado)

### 2.7 Estructura de Costes

1. **Desarrollo y producto** (40%): Equipo de ingeniería y ML, infraestructura cloud (AWS/GCP)
2. **Sales y marketing** (35%): CAC de adquisición, content marketing, partnerships
3. **Operaciones** (25%): Customer success, soporte, legal/compliance

### 2.8 Métricas Clave

1. **Time-to-hire promedio**: Objetivo < 21 días (vs. 35-40 industria)
2. **Adoption rate**: % usuarios activos semanalmente > 80%
3. **Net Revenue Retention**: > 110% anual (upsell + expansión)

### 2.9 Ventaja Diferencial

1. **IA adaptativa transparente**: Machine learning que aprende de cada empresa sin caja negra
2. **UX colaborativa mobile-first**: Diseñada para decisiones rápidas vs. interfaces enterprise legacy

### 2.10 Diagrama Lean Canvas

```mermaid
graph TB
    subgraph "LEAN CANVAS - LTI ATS"
        P[PROBLEMA<br/>- Screening manual 60% tiempo<br/>- Coordinación fragmentada<br/>- Sin métricas]
        S[SOLUCIÓN<br/>- Smart Screening AI<br/>- Collaborative Hub<br/>- Interview Autopilot]

        UV[PROPUESTA ÚNICA<br/>Reduce tiempo 50% con IA<br/>y colaboración real-time]

        VD[VENTAJA DIFERENCIAL<br/>- IA adaptativa transparente<br/>- UX mobile-first]

        SC[CLIENTES<br/>PYMEs tech 50-200<br/>Startups 20-50]

        C[CANALES<br/>- Inbound SEO<br/>- Partnerships<br/>- Sales directo]

        M[MÉTRICAS<br/>- Time-to-hire 21d<br/>- Adoption 80%<br/>- NRR 110%]

        CO[COSTES<br/>Dev 40%<br/>Sales 35%<br/>Ops 25%]

        I[INGRESOS<br/>SaaS mensual<br/>$199-$499-Custom]
    end

    P --> S
    S --> UV
    UV --> VD
    SC --> C
    C --> I
    I --> CO
    CO --> M
    M --> VD
```

---

## 3. Casos de Uso

### 3.1 Casos de Uso Críticos

| Caso de Uso                           | Actor Principal             | Prioridad |
| ------------------------------------- | --------------------------- | --------- |
| Publicar y distribuir vacante         | Reclutador                  | Crítica   |
| Evaluar candidatos con IA             | Reclutador                  | Crítica   |
| Coordinar entrevistas automáticamente | Reclutador / Hiring Manager | Crítica   |

### 3.2 Detalle de Casos de Uso

#### CU-01: Publicar y Distribuir Vacante

**Actores**: Reclutador, Sistema IA

**Descripción**: El reclutador crea una nueva vacante definiendo requisitos, responsabilidades y competencias. El sistema genera automáticamente la descripción optimizada y la publica en múltiples canales (LinkedIn, Indeed, sitio de carreras). Centraliza todas las aplicaciones recibidas en el sistema.

**Flujo Principal**:

1. Reclutador crea vacante con título, departamento y requisitos básicos
2. Sistema IA sugiere descripción completa basada en vacantes similares exitosas
3. Reclutador revisa y ajusta descripción generada
4. Reclutador selecciona canales de publicación (job boards integrados)
5. Sistema publica automáticamente en todos los canales seleccionados
6. Candidatos aplican desde diferentes fuentes
7. Sistema centraliza todas las aplicaciones en un único pipeline

**Asistencia IA**: Generación automática de job description optimizada para SEO y engagement basada en histórico de vacantes con mejor tasa de respuesta.

---

#### CU-02: Evaluar Candidatos con IA

**Actores**: Reclutador, Sistema IA

**Descripción**: El sistema recibe CVs de candidatos, extrae información estructurada automáticamente y genera un scoring de match con los requisitos de la vacante. El reclutador revisa candidatos pre-filtrados y clasificados por relevancia, reduciendo tiempo de screening manual.

**Flujo Principal**:

1. Candidatos envían CVs en diferentes formatos (PDF, DOCX, LinkedIn)
2. Sistema IA parsea y extrae datos estructurados (experiencia, skills, educación)
3. Sistema calcula match score vs. requisitos de vacante (0-100)
4. Sistema clasifica candidatos en categorías (Strong Match, Potential, Not Fit)
5. Reclutador accede a lista ordenada por score con insights destacados
6. Reclutador revisa top candidatos y descarta no aptos con un clic
7. Sistema aprende de las decisiones del reclutador para mejorar scoring futuro

**Asistencia IA**: Scoring predictivo de candidatos que aprende de decisiones previas del equipo de hiring, identificando patrones de éxito específicos de cada empresa.

---

#### CU-03: Coordinar Entrevistas Automáticamente

**Actores**: Reclutador, Hiring Manager, Candidato, Sistema IA

**Descripción**: El reclutador selecciona candidatos y entrevistadores para agendar. El sistema sincroniza calendarios, encuentra slots disponibles, envía invitaciones automáticas y genera guías de entrevista personalizadas. Elimina coordinación manual por email/chat.

**Flujo Principal**:

1. Reclutador selecciona candidatos aprobados para entrevista
2. Reclutador asigna entrevistadores (Hiring Manager, Tech Lead, etc.)
3. Sistema identifica slots disponibles en calendarios de todos los participantes
4. Sistema envía propuestas de horario al candidato (self-scheduling link)
5. Candidato selecciona horario preferido
6. Sistema confirma automáticamente y envía invites de calendario a todos
7. Sistema genera guía de entrevista personalizada por rol para entrevistadores

**Asistencia IA**: Generación automática de guías de entrevista con preguntas relevantes basadas en el perfil del candidato, rol y competencias críticas a evaluar.

---

### 3.3 Diagrama de Casos de Uso

```plantuml
@startuml
left to right direction
skinparam actorStyle awesome

actor "Candidato" as C
actor "Reclutador" as R
actor "Hiring Manager" as HM
actor "Sistema IA" as IA

rectangle "LTI - ATS" {
  usecase "Publicar y\nDistribuir Vacante" as UC1
  usecase "Evaluar Candidatos\ncon IA" as UC2
  usecase "Coordinar Entrevistas\nAutomáticamente" as UC3
}

R --> UC1
IA --> UC1

C --> UC2
R --> UC2
IA --> UC2

R --> UC3
HM --> UC3
C --> UC3
IA --> UC3

@enduml
```

---

## 4. Modelo de Datos

### 4.1 Entidades Principales

#### Entidad 1: Job

**Descripción**: Representa una vacante o posición abierta

| Atributo     | Tipo         | Descripción                              |
| ------------ | ------------ | ---------------------------------------- |
| id           | UUID         | Clave primaria                           |
| title        | VARCHAR(200) | Título de la posición                    |
| department   | VARCHAR(100) | Departamento solicitante                 |
| status       | ENUM         | DRAFT, OPEN, CLOSED, ON_HOLD             |
| description  | TEXT         | Descripción completa generada/editada    |
| requirements | JSON         | Skills, experiencia, educación requerida |
| created_at   | TIMESTAMP    | Fecha de creación                        |

**Relaciones**:

-   1 Job → N Applications (Un job tiene muchas aplicaciones)

---

#### Entidad 2: Candidate

**Descripción**: Representa un candidato que ha aplicado al sistema

| Atributo    | Tipo         | Descripción                          |
| ----------- | ------------ | ------------------------------------ |
| id          | UUID         | Clave primaria                       |
| email       | VARCHAR(255) | Email único del candidato            |
| full_name   | VARCHAR(200) | Nombre completo                      |
| phone       | VARCHAR(50)  | Teléfono de contacto                 |
| resume_url  | VARCHAR(500) | URL del CV almacenado                |
| parsed_data | JSON         | Datos estructurados extraídos del CV |
| created_at  | TIMESTAMP    | Fecha de registro                    |

**Relaciones**:

-   1 Candidate → N Applications (Un candidato puede aplicar a múltiples jobs)

---

#### Entidad 3: Application

**Descripción**: Representa la aplicación de un candidato a una vacante específica

| Atributo       | Tipo         | Descripción                                       |
| -------------- | ------------ | ------------------------------------------------- |
| id             | UUID         | Clave primaria                                    |
| job_id         | UUID         | FK a Job                                          |
| candidate_id   | UUID         | FK a Candidate                                    |
| status         | ENUM         | NEW, SCREENING, INTERVIEW, OFFER, REJECTED, HIRED |
| ai_match_score | DECIMAL(5,2) | Score de 0-100 generado por IA                    |
| source         | VARCHAR(100) | Origen (LinkedIn, Indeed, Direct, etc.)           |
| applied_at     | TIMESTAMP    | Fecha de aplicación                               |

**Relaciones**:

-   N Applications → 1 Job (Muchas aplicaciones pertenecen a un job)
-   N Applications → 1 Candidate (Muchas aplicaciones de un candidato)
-   1 Application → N Evaluations (Una aplicación tiene múltiples evaluaciones)

---

#### Entidad 4: Interview

**Descripción**: Representa una entrevista agendada entre candidato y entrevistadores

| Atributo         | Tipo         | Descripción                              |
| ---------------- | ------------ | ---------------------------------------- |
| id               | UUID         | Clave primaria                           |
| application_id   | UUID         | FK a Application                         |
| scheduled_at     | TIMESTAMP    | Fecha/hora agendada                      |
| duration_minutes | INTEGER      | Duración en minutos                      |
| interview_type   | ENUM         | PHONE, VIDEO, ONSITE, TECHNICAL          |
| status           | ENUM         | SCHEDULED, COMPLETED, CANCELLED, NO_SHOW |
| meeting_link     | VARCHAR(500) | URL de videollamada si aplica            |

**Relaciones**:

-   N Interviews → 1 Application (Muchas entrevistas por aplicación)
-   1 Interview → N Evaluations (Una entrevista genera múltiples evaluaciones)

---

#### Entidad 5: Evaluation

**Descripción**: Representa la evaluación/feedback de un entrevistador sobre un candidato

| Atributo       | Tipo         | Descripción                                  |
| -------------- | ------------ | -------------------------------------------- |
| id             | UUID         | Clave primaria                               |
| application_id | UUID         | FK a Application                             |
| interview_id   | UUID         | FK a Interview (nullable)                    |
| evaluator_id   | UUID         | ID del usuario evaluador (Recruiter/Manager) |
| rating         | DECIMAL(3,2) | Puntuación de 1-5                            |
| feedback       | TEXT         | Comentarios del evaluador                    |
| recommendation | ENUM         | STRONG_YES, YES, MAYBE, NO, STRONG_NO        |
| created_at     | TIMESTAMP    | Fecha de evaluación                          |

**Relaciones**:

-   N Evaluations → 1 Application (Múltiples evaluaciones por aplicación)
-   N Evaluations → 1 Interview (Múltiples evaluadores por entrevista)

---

### 4.2 Diagrama Entidad-Relación

```mermaid
erDiagram
    JOB ||--o{ APPLICATION : "receives"

    CANDIDATE ||--o{ APPLICATION : "submits"

    APPLICATION ||--o{ EVALUATION : "receives"
    APPLICATION ||--o{ INTERVIEW : "schedules"

    INTERVIEW ||--o{ EVALUATION : "generates"

    JOB {
        UUID id PK
        VARCHAR title
        VARCHAR department
        ENUM status
        TEXT description
        JSON requirements
    }

    CANDIDATE {
        UUID id PK
        VARCHAR email UK
        VARCHAR full_name
        VARCHAR phone
        VARCHAR resume_url
        JSON parsed_data
    }

    APPLICATION {
        UUID id PK
        UUID job_id FK
        UUID candidate_id FK
        ENUM status
        DECIMAL ai_match_score
        VARCHAR source
    }

    INTERVIEW {
        UUID id PK
        UUID application_id FK
        TIMESTAMP scheduled_at
        INTEGER duration_minutes
        ENUM interview_type
        ENUM status
    }

    EVALUATION {
        UUID id PK
        UUID application_id FK
        UUID interview_id FK
        UUID evaluator_id FK
        DECIMAL rating
        TEXT feedback
        ENUM recommendation
    }
```

---

## 5. Diseño del Sistema

### 5.1 Patrón de Arquitectura

**Monolito Modular**

**Justificación**: Para una PYME con equipo pequeño, un monolito modular ofrece simplicidad operacional, deployment unificado y menor overhead de infraestructura vs. microservicios. Los módulos internos bien definidos (Jobs, Candidates, Interviews, AI) permiten evolucionar a microservicios si el crecimiento lo requiere, sin complejidad prematura.

### 5.2 Componentes Principales

#### Frontend

-   **Web App SPA**: Dashboard principal para recruiters y hiring managers (React/Vue)
-   **Mobile-responsive**: Acceso desde dispositivos móviles para aprobaciones rápidas

#### Backend API

-   **REST API**: Endpoints para todas las operaciones CRUD y lógica de negocio
-   **WebSocket server**: Notificaciones y colaboración en tiempo real

#### Servicios Core (módulos internos)

1. **Job Management Service**: Creación, publicación y gestión de vacantes
2. **Candidate Screening Service**: Parsing de CVs, scoring con IA, filtrado
3. **Interview Scheduling Service**: Coordinación automática de entrevistas y calendarios
4. **Collaboration Service**: Comentarios, evaluaciones y decisiones en tiempo real

#### Base de Datos

-   **PostgreSQL**: Base de datos relacional principal (jobs, candidates, applications)
-   **Redis**: Caché para queries frecuentes y sesiones de usuario

#### Servicios Auxiliares

-   **Message Queue (RabbitMQ)**: Procesamiento asíncrono de CVs y emails
-   **Object Storage (S3)**: Almacenamiento de CVs y documentos
-   **AI/ML Service**: Modelo de scoring y generación de contenido (integración con OpenAI API)

### 5.3 Stack Tecnológico

| Capa          | Tecnología         | Justificación                                                 |
| ------------- | ------------------ | ------------------------------------------------------------- |
| Frontend      | React + TypeScript | Ecosistema maduro, component libraries, developer pool amplio |
| Backend       | Node.js + Express  | Rápido desarrollo, ecosystem npm, ideal para I/O intensivo    |
| Base de datos | PostgreSQL 15+     | ACID, JSON support, extensiones para búsqueda full-text       |
| Caché         | Redis              | Performance, pub/sub para real-time, session store            |
| Queue         | RabbitMQ           | Confiable para jobs asíncronos, retry mechanisms              |
| Storage       | AWS S3             | Escalable, bajo costo, integración directa                    |
| AI/ML         | OpenAI API (GPT-4) | Time-to-market, sin infra ML propia, calidad alta             |

### 5.4 Integraciones Externas Críticas

1. **LinkedIn Talent Solutions API**: Importación de candidatos y publicación de vacantes en LinkedIn
2. **Google Calendar / Outlook API**: Sincronización bidireccional de calendarios para agendamiento automático
3. **Job Boards (Indeed, Glassdoor)**: Publicación multi-canal de vacantes via APIs o XML feeds

### 5.5 Consideraciones de Seguridad

1. **Autenticación y autorización**: OAuth 2.0 + JWT para autenticación, RBAC para permisos granulares (Recruiter, Hiring Manager, Admin). SSO opcional para tier Enterprise.

2. **Protección de datos sensibles**: Encriptación en reposo (AES-256) para CVs y datos personales, encriptación en tránsito (TLS 1.3), cumplimiento GDPR con anonimización y derecho al olvido. Rate limiting y WAF para protección contra ataques.

---

## 6. Diagrama C4

### 6.1 Diagrama de Contexto del Sistema

```mermaid
C4Context
    title Diagrama de Contexto - LTI ATS

    Person(recruiter, "Reclutador", "Usuario principal que gestiona vacantes y candidatos")
    Person(manager, "Hiring Manager", "Aprueba candidatos y participa en evaluaciones")
    Person(candidate, "Candidato", "Aplica a vacantes y asiste a entrevistas")

    System(lti, "LTI ATS", "Sistema de seguimiento de candidatos con IA")

    System_Ext(linkedin, "LinkedIn API", "Job posting y candidatos")
    System_Ext(calendar, "Google Calendar", "Sincronización de agenda")
    System_Ext(email, "Email Service", "Notificaciones y comunicación")
    System_Ext(jobboards, "Job Boards", "Indeed, Glassdoor")

    Rel(recruiter, lti, "Gestiona proceso de hiring")
    Rel(manager, lti, "Evalúa y aprueba candidatos")
    Rel(candidate, lti, "Aplica a vacantes")

    Rel(lti, linkedin, "Publica vacantes, importa perfiles")
    Rel(lti, calendar, "Agenda entrevistas")
    Rel(lti, email, "Envía notificaciones")
    Rel(lti, jobboards, "Publica vacantes")
```

### 6.2 Diagrama de Contenedores

```mermaid
C4Container
    title Diagrama de Contenedores - LTI ATS

    Person(user, "Usuario", "Reclutador/Manager")

    Container_Boundary(lti, "LTI ATS") {
        Container(webapp, "Web Application", "React + TypeScript", "SPA para gestión de hiring")
        Container(api, "API Gateway", "Node.js + Express", "REST API y WebSocket")

        Container(auth, "Auth Service", "Node.js", "Autenticación OAuth2/JWT")
        Container(candidate, "Candidate Service", "Node.js", "Gestión de candidatos y CVs")
        Container(evaluation, "Evaluation Service", "Node.js", "Scoring y evaluaciones")
        Container(ai, "AI Service", "Python", "ML scoring, NLP parsing")

        ContainerDb(db, "PostgreSQL", "PostgreSQL 15", "Base de datos principal")
        ContainerDb(cache, "Redis", "Redis 7", "Caché y sesiones")
        ContainerQueue(queue, "RabbitMQ", "RabbitMQ", "Procesamiento asíncrono")
        Container(storage, "S3", "AWS S3", "CVs y documentos")
    }

    System_Ext(external, "Servicios Externos", "Email, Calendarios, Job Boards")

    Rel(user, webapp, "Usa", "HTTPS")
    Rel(webapp, api, "Llama", "REST/WebSocket")

    Rel(api, auth, "Valida tokens")
    Rel(api, candidate, "CRUD candidatos")
    Rel(api, evaluation, "Gestiona evaluaciones")
    Rel(api, ai, "Solicita scoring/parsing")

    Rel(auth, cache, "Lee/escribe sesiones")
    Rel(candidate, db, "Lee/escribe", "SQL")
    Rel(evaluation, db, "Lee/escribe", "SQL")
    Rel(candidate, storage, "Almacena CVs")

    Rel(ai, queue, "Consume jobs")
    Rel(candidate, queue, "Publica jobs de parsing")
    Rel(evaluation, queue, "Publica notificaciones")

    Rel(api, external, "Integra", "HTTPS")

    UpdateRelStyle(user, webapp, $offsetY="-40")
    UpdateRelStyle(webapp, api, $offsetY="-20")
```

### 6.3 Flujo de Datos Simplificado

```mermaid
flowchart TB
    subgraph Cliente
        WEB[Web App React]
    end

    subgraph Backend
        API[API Gateway<br/>REST + WebSocket]
        AUTH[Auth Service<br/>OAuth2/JWT]
        CAND[Candidate Service<br/>CRUD + Parsing]
        EVAL[Evaluation Service<br/>Scoring + Feedback]
        AI[AI Service<br/>ML + NLP]
    end

    subgraph Datos
        DB[(PostgreSQL<br/>Datos principales)]
        CACHE[(Redis<br/>Caché + Sesiones)]
        QUEUE[RabbitMQ<br/>Jobs async]
        S3[S3<br/>CVs]
    end

    subgraph Externos
        EMAIL[Email Service]
        JOBS[Job Boards<br/>LinkedIn/Indeed]
    end

    WEB -->|HTTPS| API
    API --> AUTH
    API --> CAND
    API --> EVAL

    AUTH -.-> CACHE
    CAND --> DB
    EVAL --> DB
    CAND --> S3

    CAND -->|Parse CV| QUEUE
    QUEUE -->|Process| AI
    AI --> DB

    API -->|Notificaciones| EMAIL
    API -->|Publica| JOBS

    style WEB fill:#e1f5ff
    style API fill:#fff4e1
    style DB fill:#ffe1e1
    style AI fill:#e1ffe1
```

### 6.4 Diagrama C4 Contexto (PlantUML)

```plantuml
@startuml C4_Context
!include <C4/C4_Context>

title Diagrama de Contexto - Sistema LTI ATS

Person(candidate, "Candidato", "Persona que busca empleo y aplica a vacantes")
Person(recruiter, "Reclutador", "Gestiona vacantes, filtra candidatos y coordina entrevistas")
Person(manager, "Hiring Manager", "Evalúa candidatos y toma decisiones de contratación")

System(lti, "LTI ATS", "Sistema de seguimiento de candidatos con IA que automatiza el proceso de reclutamiento")

System_Ext(email, "Email Service", "Envío de notificaciones y comunicación automatizada")
System_Ext(jobboards, "Job Boards", "LinkedIn, Indeed, Glassdoor para publicación de vacantes")
System_Ext(calendar, "Calendar APIs", "Google Calendar y Outlook para sincronización de agendas")
System_Ext(ai, "OpenAI API", "Servicios de IA para scoring y generación de contenido")

Rel(candidate, lti, "Aplica a vacantes, consulta estado de aplicación")
Rel(recruiter, lti, "Crea vacantes, evalúa candidatos, agenda entrevistas")
Rel(manager, lti, "Revisa candidatos, proporciona feedback, aprueba contrataciones")

Rel(lti, email, "Envía notificaciones de estado, invitaciones a entrevistas")
Rel(lti, jobboards, "Publica vacantes, recibe aplicaciones")
Rel(lti, calendar, "Sincroniza disponibilidad, agenda entrevistas automáticamente")
Rel(lti, ai, "Solicita scoring de candidatos, parsing de CVs, generación de job descriptions")

@enduml
```

### 6.5 Diagrama C4 Contenedores (PlantUML)

```plantuml
@startuml C4_Container
!include <C4/C4_Container>

title Diagrama de Contenedores - Sistema LTI ATS

Person(user, "Usuario", "Reclutador, Hiring Manager o Candidato")

System_Boundary(lti, "LTI ATS") {
    Container(webapp, "Web Application", "React + TypeScript", "Interfaz de usuario SPA con gestión de estado")
    Container(api, "API Gateway", "Node.js + Express", "Punto de entrada REST y WebSocket para todas las operaciones")

    Container(auth, "Auth Service", "Node.js", "Maneja autenticación OAuth2, JWT y control de acceso RBAC")
    Container(candidate, "Candidate Service", "Node.js", "Gestión de candidatos, parsing de CVs y aplicaciones")
    Container(evaluation, "Evaluation Service", "Node.js", "Gestión de entrevistas, evaluaciones y feedback")
    Container(ai, "AI Service", "Python + FastAPI", "Scoring ML, parsing NLP y generación de contenido con LLMs")

    ContainerDb(db, "Database", "PostgreSQL 15", "Almacena jobs, candidatos, aplicaciones, evaluaciones")
    ContainerDb(cache, "Cache", "Redis 7", "Caché de queries, sesiones de usuario y pub/sub real-time")
    ContainerQueue(queue, "Message Queue", "RabbitMQ", "Procesamiento asíncrono de CVs, emails y notificaciones")
}

System_Ext(external, "Sistemas Externos", "Email, Job Boards, Calendar APIs, OpenAI")

Rel(user, webapp, "Usa", "HTTPS")
Rel(webapp, api, "Hace llamadas a", "JSON/HTTPS, WebSocket")

Rel(api, auth, "Valida autenticación y permisos", "gRPC/HTTP")
Rel(api, candidate, "Gestiona candidatos y CVs", "REST/HTTP")
Rel(api, evaluation, "Gestiona evaluaciones", "REST/HTTP")

Rel(auth, cache, "Lee/escribe tokens y sesiones", "Redis Protocol")
Rel(auth, db, "Consulta usuarios y permisos", "SQL")

Rel(candidate, db, "Lee/escribe candidatos y aplicaciones", "SQL")
Rel(candidate, queue, "Publica jobs de parsing CV", "AMQP")
Rel(evaluation, db, "Lee/escribe evaluaciones y feedback", "SQL")
Rel(evaluation, queue, "Publica notificaciones", "AMQP")

Rel(queue, ai, "Envía trabajos de procesamiento", "AMQP")
Rel(ai, db, "Actualiza scores y datos parseados", "SQL")
Rel(ai, external, "Llama a OpenAI API", "HTTPS")

Rel(api, external, "Integra con servicios externos", "HTTPS/REST")
Rel(api, cache, "Consulta caché de queries frecuentes", "Redis Protocol")

@enduml
```

---

## 7. Especificación de API

### 7.1 Endpoints Principales

#### Jobs API

| Método | Endpoint                    | Descripción                | Auth       |
| ------ | --------------------------- | -------------------------- | ---------- |
| POST   | `/api/v1/jobs`              | Crear nueva vacante        | Recruiter+ |
| GET    | `/api/v1/jobs`              | Listar vacantes            | All        |
| GET    | `/api/v1/jobs/{id}`         | Obtener detalle de vacante | All        |
| PUT    | `/api/v1/jobs/{id}`         | Actualizar vacante         | Recruiter+ |
| POST   | `/api/v1/jobs/{id}/publish` | Publicar en job boards     | Recruiter+ |

#### Candidates API

| Método | Endpoint                            | Descripción                  | Auth       |
| ------ | ----------------------------------- | ---------------------------- | ---------- |
| POST   | `/api/v1/candidates`                | Crear candidato (aplicación) | Public     |
| GET    | `/api/v1/candidates/{id}`           | Obtener perfil candidato     | Recruiter+ |
| GET    | `/api/v1/jobs/{jobId}/applications` | Listar aplicaciones          | Recruiter+ |
| PUT    | `/api/v1/applications/{id}/status`  | Cambiar estado aplicación    | Recruiter+ |

#### Evaluations API

| Método | Endpoint                                | Descripción         | Auth       |
| ------ | --------------------------------------- | ------------------- | ---------- |
| POST   | `/api/v1/applications/{id}/evaluations` | Crear evaluación    | Manager+   |
| GET    | `/api/v1/applications/{id}/evaluations` | Listar evaluaciones | Recruiter+ |

#### Interviews API

| Método | Endpoint                  | Descripción           | Auth       |
| ------ | ------------------------- | --------------------- | ---------- |
| POST   | `/api/v1/interviews`      | Agendar entrevista    | Recruiter+ |
| GET    | `/api/v1/interviews/{id}` | Detalle entrevista    | Recruiter+ |
| PUT    | `/api/v1/interviews/{id}` | Actualizar entrevista | Recruiter+ |

### 7.2 Ejemplo de Request/Response

#### POST /api/v1/jobs

**Request:**

```json
{
	"title": "Senior Backend Engineer",
	"department": "Engineering",
	"requirements": {
		"experience_years": 5,
		"skills": ["Node.js", "PostgreSQL", "AWS"],
		"education": "Bachelor in CS or equivalent"
	},
	"description": "We are looking for..."
}
```

**Response (201):**

```json
{
	"id": "550e8400-e29b-41d4-a716-446655440000",
	"title": "Senior Backend Engineer",
	"status": "DRAFT",
	"ai_suggested_description": "Join our team as a Senior Backend Engineer...",
	"created_at": "2025-01-15T10:30:00Z"
}
```

#### GET /api/v1/jobs/{jobId}/applications?status=SCREENING

**Response (200):**

```json
{
	"total": 45,
	"applications": [
		{
			"id": "app-001",
			"candidate": {
				"id": "cand-001",
				"name": "John Doe",
				"email": "john@example.com"
			},
			"ai_match_score": 87.5,
			"status": "SCREENING",
			"applied_at": "2025-01-10T14:20:00Z"
		}
	]
}
```

### 7.3 WebSocket Events

| Event                 | Descripción               | Payload                                     |
| --------------------- | ------------------------- | ------------------------------------------- |
| `application.new`     | Nueva aplicación recibida | `{jobId, applicationId, candidateName}`     |
| `evaluation.added`    | Nueva evaluación creada   | `{applicationId, evaluatorName, rating}`    |
| `interview.scheduled` | Entrevista agendada       | `{interviewId, candidateName, scheduledAt}` |

---
