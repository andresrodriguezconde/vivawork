# 📘 ESPECIFICACIONES TÉCNICAS WELALAH
**Versión:** 2.0 Completa (Público + Privado)
**Fecha:** 5 de Mayo 2026
**Estado:** ✅ Listo para Desarrollo
**Generado por:** Claude in Chrome Plugin + Análisis Técnico

---

## 🎯 ÍNDICE RÁPIDO

**Para desarrolladores, empieza aquí:**

1. **Visión General** → `/01-VISION-GENERAL.md`
2. **Diseño & Branding** → `/02-DESIGN-BRANDING.md`
3. **Autenticación** → `/03-AUTENTICACION.md`
4. **Parte Externa (Público)** → `/04-PARTE-EXTERNA.md`
5. **Parte Interna (Dashboard)** → `/05-PARTE-INTERNA.md`
6. **Base de Datos** → `/06-BASE-DATOS.md`
7. **Funcionalidades** → `/07-FUNCIONALIDADES.md`
8. **API Endpoints** → `/08-API-ENDPOINTS.md`
9. **Flujos Críticos** → `/09-FLUJOS-CRITICOS.md`
10. **Stack Técnico** → `/10-STACK-TECNICO.md`

---

## 📊 RESUMEN EJECUTIVO

### Plataforma: **Welalah**
- **Tipo:** LXP (Learning Experience Platform)
- **Propósito:** Desarrollo y bienestar laboral en tiempo real
- **Enfoque:** Metodología circular y regenerativa

### Stack Probable
```
Frontend:  Vue.js 3 / React 18 + TypeScript
Backend:   Node.js (Express/NestJS)
BD:        PostgreSQL
Auth:      JWT (JSON Web Tokens)
Hosting:   Cloud (AWS/Vercel/Digital Ocean)
```

### Usuarios Principales
- ✅ Líderes de equipos / Gerentes
- ✅ Colaboradores / Empleados
- ✅ Administradores de plataforma
- ✅ Super Admins de organizaciones

### Funcionalidades Core
1. 📋 **Encuestas Pulso** - Diagnósticos en tiempo real
2. 📊 **Dashboard Analítico** - Visualización de Key Drivers con gauges
3. 🚩 **Misiones** - Planes de acción contextualizados
4. 📚 **Contenidos Personalizados** - Cápsulas de video y artículos
5. 👥 **Gestión Organizacional** - Colaboradores, preguntas, Key Drivers
6. 🔔 **Notificaciones** - Sistema de alertas y mensajes
7. 📈 **Reportes** - Exportación de datos

---

## 🚀 CÓMO USAR ESTE DOCUMENTO

### Para Desarrolladores Frontend:
```
1. Lee: 01-VISION-GENERAL.md
2. Lee: 02-DESIGN-BRANDING.md (colores, componentes)
3. Lee: 04-PARTE-EXTERNA.md + 05-PARTE-INTERNA.md
4. Consulta: 08-API-ENDPOINTS.md
5. Referencia rápida: 10-STACK-TECNICO.md
```

### Para Desarrolladores Backend:
```
1. Lee: 01-VISION-GENERAL.md
2. Lee: 06-BASE-DATOS.md (tablas, relaciones)
3. Lee: 08-API-ENDPOINTS.md (rutas, métodos)
4. Lee: 09-FLUJOS-CRITICOS.md (lógica)
5. Lee: 03-AUTENTICACION.md
```

### Para Diseñadores:
```
1. Lee: 02-DESIGN-BRANDING.md (paleta, tipografía, componentes)
2. Consulta: screenshots en /01-referencias/pantallas/
3. Extrae componentes de: 05-PARTE-INTERNA.md
```

### Para Product Managers:
```
1. Lee: ESTE ARCHIVO (resumen ejecutivo)
2. Lee: 07-FUNCIONALIDADES.md (matriz de features)
3. Lee: 09-FLUJOS-CRITICOS.md (user journeys)
```

---

## 📁 ESTRUCTURA DE ARCHIVOS

```
02-analisis/
├── 00-INICIO-AQUI.md              ← TÚ ESTÁS AQUÍ
├── modulos/
│   ├── 01-VISION-GENERAL.md
│   ├── 02-DESIGN-BRANDING.md
│   ├── 03-AUTENTICACION.md
│   ├── 04-PARTE-EXTERNA.md
│   ├── 05-PARTE-INTERNA.md
│   ├── 06-BASE-DATOS.md
│   ├── 07-FUNCIONALIDADES.md
│   ├── 08-API-ENDPOINTS.md
│   ├── 09-FLUJOS-CRITICOS.md
│   └── 10-STACK-TECNICO.md
├── completo/
│   └── DOCUMENTO-TECNICO-COMPLETO.md (versión sin modularizar)
├── assets/
│   ├── colores.json
│   ├── componentes.json
│   └── endpoints.json
└── README.md
```

---

## 🔑 INFORMACIÓN CRÍTICA

### Paleta de Colores Principal
```
Primary Teal:     #008B93 (botones, headers, nav activa)
Light Teal:       #17B8BF (backgrounds de secciones)
Success Green:    #2CA96F (estados positivos)
Warning Yellow:   #F5C844 (estados de alerta)
Error Red:        #E74C3C (errores, estados críticos)
White:            #FFFFFF (fondo principal)
Light Gray:       #F4F4F4 (backgrounds secundarios)
Dark Text:        #0C0C0C (textos principales)
```

### Tipografía
```
Font Family:  Inter / Poppins (sans-serif moderno)
H1: Bold 32-48px   (títulos de página)
H2: Bold 24-32px   (subtítulos)
H3: Bold 18-24px   (headings de cards)
Body: Regular 14-16px (textos)
Small: Regular 12-14px (labels)
```

### Rutas Principales
```
PÚBLICO:
/               → Home
/#/login        → Login
/#/register     → Registro
/#/forgot       → Recuperación de contraseña
/plataforma-welalah/ → Metodología
/somos/         → Propósito
/recursos/      → Recursos
/contacto/      → Contacto

AUTENTICADO (Dashboard):
/#/home         → Inicio (greeting + métricas rápidas)
/#/dashboard    → Dashboard analítico (Key Drivers)
/#/polls        → Encuestas Pulso
/#/missions     → Misiones/Planes de Acción
/#/resources    → Transfórmate (contenidos)
/#/actions      → Acciona (acciones recomendadas)
/#/collaborators → Gestión de colaboradores
/#/questions    → Gestión de preguntas
/#/keydrivers   → Key Drivers
```

---

## ⚡ QUICK START PARA COWORK

Cuando utilices **Cowork**, dale esta instrucción:

```
"Analiza esta carpeta welalah-project completa y dame:

1. Arquitectura de componentes React/Vue
2. Schema de base de datos PostgreSQL
3. Estructura de carpetas para proyecto
4. API Routes (Express/NestJS)
5. Plan de desarrollo en 5 fases

Documentación técnica está en: /02-analisis/"
```

---

## ⚡ SIGUIENTE PASO: STITCH

**Falta configurar Stitch** para capturar interacciones complejas:

- [ ] Instalar extensión Stitch de Google
- [ ] Navegar plataforma Welalah en ambiente de prueba
- [ ] Grabar flujos específicos
- [ ] Exportar como JSON/XML
- [ ] Comparar con esta documentación

Ver → `/05-recursos/GUIA-STITCH.md` (próxima sección)

---

## 📝 NOTAS IMPORTANTES

### Áreas Documentadas Completamente
✅ Autenticación (login, registro, forgot password)
✅ Diseño visual (colores, tipografía, componentes)
✅ Estructura del dashboard
✅ Tablas de datos
✅ Funcionalidades por módulo
✅ Flujos de usuario críticos

### Áreas que Necesitan Validación con Stitch
⚠️ Comportamientos complejos de filtros
⚠️ Validaciones específicas de formularios
⚠️ Animaciones y transiciones
⚠️ Comportamiento responsive en detalle
⚠️ Mensajes de error exactos

---

## 📞 CONTACTO Y SOPORTE

**Preguntas sobre especificaciones?**
- Email: hola@welalah.com
- Slack: #soporte (en workspace interno)
- Notion: [Base de datos de features]

**Cambios en documentación:**
- Version 2.0 (actual): Completa con parte privada
- Última actualización: 5 de mayo 2026
- Siguiente revisión: Después de validar con Stitch

---

**👉 Comienza leyendo: `/modulos/01-VISION-GENERAL.md`**
