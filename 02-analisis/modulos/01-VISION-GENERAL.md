# 1️⃣ VISIÓN GENERAL - WELALAH

## 📋 Información Básica del Proyecto

**Nombre oficial:** Welalah - People Experience and Engagement Platform

**Tipo de aplicación:** LXP (Learning Experience Platform)

**URL Pública:** https://welalah.com/

**URL Plataforma:** https://plataforma.welalah.com/

**Routing:** Hash-based (#/) - SPA (Single Page Application)

---

## 🎯 Propósito

Welalah es una plataforma digital de desarrollo y bienestar laboral que:

- ✅ **Realiza diagnósticos en tiempo real** mediante encuestas "Pulso"
- ✅ **Mide engagement y bienestar** a través de Key Drivers (12 métricas)
- ✅ **Proporciona recomendaciones contextualizadas** basadas en datos
- ✅ **Facilita planes de acción** (Misiones) para mejorar aspectos identificados
- ✅ **Ofrece contenidos personalizados** (Transfórmate, Acciona)
- ✅ **Humaniza organizaciones** con un enfoque circular y regenerativo

---

## 👥 Usuarios Principales

| Rol | Descripción | Acceso |
|-----|-------------|--------|
| **Colaborador** | Empleado de la organización | Responde encuestas, ve contenidos, acciona |
| **Líder/Gerente** | Jefe de equipo o departamento | Dashboard completo, crea encuestas, ve resultados |
| **Admin** | Administrador de la plataforma | Gestión de usuarios, preguntas, Key Drivers |
| **Super Admin** | Propietario/decisor | Control total, facturación, configuración |

---

## 📱 Estructura de la Plataforma

### **PARTE PÚBLICA (welalah.com)**
No requiere login. Objetivo: Marketing, posicionamiento, conversión a demo.

```
Home
├── Hero section + CTA "Quiero una demo"
├── Sección clientes (logos de empresas)
└── Footer newsletter

Metodología (/plataforma-welalah/)
├── ¿Qué es Welalah?
├── 4 pasos de la metodología
├── Módulos (Compromiso, Desarrollo, Innovación)
└── Testimonios

Propósito (/somos/)
├── Misión y visión
├── Valores
└── Impacto positivo

Recursos (/recursos/)
├── Contenidos descargables
├── Guías

Contacto (/contacto/)
├── Formulario de contacto
├── Links sociales (LinkedIn, Email)
```

### **PARTE PRIVADA (plataforma.welalah.com/#/)**
Requiere login. Objetivo: Experiencia de usuario, análisis, acción.

```
Dashboard Principal
├── Home (#/home)
│   ├── Greeting personalizado
│   ├── Métricas rápidas
│   └── Encuestas pendientes
│
├── Dashboard (#/dashboard)
│   ├── Gauges de 12 Key Drivers
│   ├── Filtros (fecha, equipo, métrica)
│   └── Insights (fortalezas, oportunidades)
│
├── Encuestas (#/polls)
│   ├── Listado de encuestas
│   ├── Crear/editar encuestas
│   └── Ver resultados
│
├── Misiones (#/missions)
│   ├── Planes de acción
│   ├── Estado (pendiente, en progreso, lograda)
│   └── Seguimiento
│
├── Lab de Mejora
│   ├── Transfórmate (#/resources)
│   │   └── Contenidos educativos por Key Driver
│   └── Acciona (#/actions)
│       └── Acciones recomendadas contextualizadas
│
└── Organización
    ├── Colaboradores (#/collaborators)
    ├── Preguntas (#/questions)
    └── Key Drivers (#/keydrivers)
```

---

## 🔑 Key Drivers (12 Métricas Principales)

Los 12 pilares que mide la plataforma:

| # | Key Driver | Descripción | Ejemplo |
|---|------------|-------------|---------|
| 1 | **Flexibilidad** | Capacidad de adaptarse a cambios | Horarios, modalidad de trabajo |
| 2 | **Compromiso** | Nivel de dedicación y lealtad | Participación en iniciativas |
| 3 | **Logro** | Sensación de avance y cumplimiento | Alcanzar objetivos |
| 4 | **Felicidad** | Bienestar emocional en el trabajo | Ambiente, relaciones |
| 5 | **Bienestar** | Salud física y mental | Estrés, balance vida-trabajo |
| 6 | **Feedback** | Calidad de la retroalimentación | Evaluaciones, coaching |
| 7 | **Reconocimiento** | Apreciación del trabajo | Premios, reconocimiento público |
| 8 | **Alineación** | Entendimiento de objetivos comunes | Claridad de metas |
| 9 | **Apoyo del Líder** | Soporte y mentoría del jefe | Disponibilidad, guía |
| 10 | **Realización** | Desarrollo de potencial personal | Crecimiento, skills |
| 11 | **Trabajo en Equipo** | Colaboración y cohesión | Comunicación, sinergia |
| 12 | **Crecimiento Personal** | Oportunidades de aprendizaje | Capacitaciones, desarrollo |

---

## 🛠 Stack Técnico Probable

```
┌─────────────────────────────────────────────────┐
│           FRONTEND (Client-Side)                │
├─────────────────────────────────────────────────┤
│ Framework:    Vue.js 3 o React 18+             │
│ Language:     JavaScript / TypeScript           │
│ Routing:      Vue Router (hash-based: /#/)     │
│ State Mgmt:   Vuex/Pinia o Redux               │
│ UI Styles:    Tailwind CSS o Custom CSS        │
│ Charts:       Chart.js, Recharts, o D3.js      │
│ Build:        Vite o Webpack                   │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│           BACKEND (Server-Side)                 │
├─────────────────────────────────────────────────┤
│ Runtime:      Node.js (v16+)                   │
│ Framework:    Express.js o NestJS              │
│ Language:     JavaScript / TypeScript           │
│ API Style:    RESTful (JSON)                   │
│ Auth:         JWT (JSON Web Tokens)            │
│ Database:     PostgreSQL 13+                   │
│ ORM:          Prisma o TypeORM                 │
│ Validation:   Joi, Zod, o Class Validator     │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│        DATABASE & INFRASTRUCTURE                │
├─────────────────────────────────────────────────┤
│ Primary DB:   PostgreSQL 13+                   │
│ Cache:        Redis (sesiones, caché)          │
│ Storage:      AWS S3 (imágenes, documentos)    │
│ Email:        SendGrid o AWS SES               │
│ Hosting:      AWS, Vercel, o DigitalOcean     │
│ CDN:          CloudFlare o AWS CloudFront      │
│ Monitoring:   DataDog, New Relic, o Sentry     │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│         DEVELOPMENT & DEPLOYMENT                │
├─────────────────────────────────────────────────┤
│ Version Control: Git + GitHub/GitLab            │
│ CI/CD:          GitHub Actions o GitLab CI      │
│ Testing:        Jest, Vitest (unit/integration)│
│ E2E Testing:    Cypress o Playwright           │
│ Documentation:  Swagger/OpenAPI                │
│ Containerization: Docker + Docker Compose      │
└─────────────────────────────────────────────────┘
```

---

## 📊 Métricas de Éxito

### Para Usuarios
- ✅ Tiempo de carga < 2 segundos
- ✅ Tasa de respuesta de encuestas > 80%
- ✅ Satisfacción de usuario > 4.5/5
- ✅ NPS (Net Promoter Score) > 50

### Para Negocio
- ✅ Retención de clientes > 90%
- ✅ Expansión de features = 2 features/mes
- ✅ Bug fix time < 24 horas
- ✅ Uptime > 99.5%

---

## 🚀 Fases de Desarrollo (5 Fases)

```
FASE 1: Setup Inicial (1-2 semanas)
├─ Configurar repo, estructura de carpetas
├─ Setup DB, migración de datos
├─ Crear esquema Prisma/ORM
└─ Documentación inicial

FASE 2: Autenticación + Landing (2-3 semanas)
├─ Sistema de login/registro
├─ Recuperación de contraseña
├─ Landing page pública (responsive)
└─ Integración con email service

FASE 3: Dashboard Básico (3-4 semanas)
├─ Componentes de UI (botones, inputs, cards)
├─ Dashboard con Key Drivers (gauges)
├─ Filtros y búsqueda
└─ Sidebar + top bar navegación

FASE 4: Funcionalidades Core (4-5 semanas)
├─ Encuestas CRUD
├─ Misiones/Planes de acción
├─ Contenidos (Transfórmate, Acciona)
├─ Sistema de notificaciones
└─ Gestión de colaboradores

FASE 5: Testing + Polish (2-3 semanas)
├─ Testing (unit, integration, E2E)
├─ Optimización de performance
├─ Seguridad (OWASP, penetration testing)
├─ Documentación final
└─ Deployment a producción
```

**Total estimado:** 12-17 semanas (3-4 meses)

---

## 📚 Especificaciones Externas

**Documentos relacionados:**

- Diseño Visual → Ver: `/02-DESIGN-BRANDING.md`
- Autenticación → Ver: `/03-AUTENTICACION.md`
- Parte Externa → Ver: `/04-PARTE-EXTERNA.md`
- Parte Interna → Ver: `/05-PARTE-INTERNA.md`
- Base de Datos → Ver: `/06-BASE-DATOS.md`
- Funcionalidades → Ver: `/07-FUNCIONALIDADES.md`
- API → Ver: `/08-API-ENDPOINTS.md`
- Flujos → Ver: `/09-FLUJOS-CRITICOS.md`

---

**Próximo archivo:** `/02-DESIGN-BRANDING.md` 🎨
