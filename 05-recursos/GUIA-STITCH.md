# 🔍 GUÍA STITCH: CAPTURA DE FLUJOS Y COMPORTAMIENTOS

## ¿QUÉ ES STITCH?

**Stitch** es una herramienta (extensión de Google Chrome) que permite:

- ✅ Grabar navegación en sitios web
- ✅ Capturar clicks, scrolls, cambios de estado
- ✅ Crear "guiones" de interacción
- ✅ Exportar como JSON/XML con estructura detallada
- ✅ Documentar automáticamente flujos de usuario

### Diferencia vs Claude in Chrome Plugin

| Aspecto | Claude in Chrome | Stitch |
|---------|-----------------|--------|
| **Para qué sirve** | Análisis inteligente + toma de screenshots | Grabación de interacciones |
| **Output** | Documento técnico redactado | JSON/XML de flujos |
| **Mejor para** | Documentación estructurada | Automatización y QA |
| **Ya lo usaste?** | ✅ SÍ | ⏳ PRÓXIMO |

---

## 🚀 INSTALACIÓN DE STITCH

### Paso 1: Instalar Extensión
1. Ve a [Chrome Web Store](https://chrome.google.com/webstore)
2. Busca: **"Stitch"** o **"Record Browser Actions"**
3. Haz click en **"Agregar a Chrome"**
4. Confirma permisos

### Paso 2: Verificar Instalación
- Verás icono de Stitch en toolbar de Chrome (esquina superior derecha)
- Click en icono → debe mostrar panel de control

---

## 📋 QUÉ GRABAR CON STITCH

Debes grabar los flujos **más complejos** que aún no documentaste completamente:

### 🎯 Prioridad ALTA (Graba primero):

```
1. ✅ FLUJO DE REGISTRO
   ├─ Ingresa email
   ├─ Selecciona 3 categorías
   ├─ Marca checkbox privacidad
   ├─ Click "Registrarse"
   └─ Validaciones en tiempo real

2. ✅ FLUJO DE LOGIN CON ERROR
   ├─ Email inválido (validación)
   ├─ Contraseña incorrecta (alerta)
   ├─ Password field toggle visibility
   └─ "¿Olvidaste contraseña?" click

3. ✅ FLUJO DE CREAR ENCUESTA
   ├─ Click "Agregar encuesta"
   ├─ Rellena título
   ├─ Selecciona preguntas (multi-check)
   ├─ Elige equipos
   ├─ Establece fecha
   ├─ Click "Lanzar"
   └─ Confirmación y redireccionamiento

4. ✅ FILTRAR DASHBOARD
   ├─ Abre filtro dropdown
   ├─ Selecciona equipo
   ├─ Cambia rango de fechas (date picker)
   ├─ Presiona enter/aplica
   └─ Dashboard actualiza (sin reload)

5. ✅ RESPONDER ENCUESTA
   ├─ Encuesta abierta carga
   ├─ Responde preguntas (multi-tipo)
   ├─ Progreso se actualiza
   ├─ Click "Completar"
   └─ Confirmación visual
```

### 🎯 Prioridad MEDIA (Si tienes tiempo):

```
6. ✅ CREAR MISIÓN
   ├─ Click "+ Misión"
   ├─ Formulario dinámico
   ├─ Asigna responsables
   ├─ Establece fechas
   └─ Guarda y actualiza tabla

7. ✅ CAMBIAR ESTADO DE MISIÓN
   ├─ Dropdown inline en tabla
   ├─ Estados: Pendiente → En Progreso → Lograda
   ├─ Checkbox "En Riesgo"
   └─ Actualización instantánea

8. ✅ BUSCAR Y FILTRAR CONTENIDOS
   ├─ Busca por texto
   ├─ Filtra por categoría
   ├─ Grid actualiza dinámicamente
   └─ Click en card → abre detalle

9. ✅ RESPONSIVE: Hamburger Menu (Mobile)
   ├─ Click hamburger icon
   ├─ Menú lateral abre
   ├─ Click item → navega y cierra
   └─ Vuelve a click: menú cierra
```

---

## 🎬 CÓMO GRABAR CON STITCH

### Flujo Básico:

**Paso 1: Inicia Grabación**
```
1. Click icono Stitch en toolbar (arriba derecha)
2. Panel Stitch abierto
3. Click botón "Record" (rojo/grabación)
4. Aceptar permisos si lo pide
```

**Paso 2: Realiza la Acción**
```
1. Navega a página Welalah
2. Realiza el flujo completo
3. Stitch registra cada click, cambio, scroll
4. Por cada acción verás feedback visual
```

**Paso 3: Detén Grabación**
```
1. Click botón "Stop" en panel Stitch
2. Se genera automáticamente un "guión" (script)
3. Puedes previsualizar en el panel
```

**Paso 4: Exporta**
```
1. Click botón "Export" o "Download"
2. Elige formato:
   - JSON (mejor para análisis)
   - XML (compatible con otros tools)
   - PDF (para reportes)
3. Guarda con nombre descriptivo:
   flujo-registro-welalah.json
   flujo-login-error-welalah.json
   etc.
```

---

## 📊 ESTRUCTURA DEL ARCHIVO EXPORTADO (Ejemplo)

```json
{
  "recording": {
    "name": "Flujo de Registro - Welalah",
    "date": "2026-05-01T14:30:00Z",
    "duration": 45000,
    "url_start": "https://plataforma.welalah.com/#/register",
    "actions": [
      {
        "type": "click",
        "timestamp": 1000,
        "element": {
          "tag": "input",
          "type": "email",
          "placeholder": "Email",
          "id": "email-input",
          "selector": "#email-input"
        },
        "position": { "x": 450, "y": 200 }
      },
      {
        "type": "input",
        "timestamp": 2000,
        "element": {
          "tag": "input",
          "type": "email",
          "value": "user@example.com"
        },
        "value_typed": "user@example.com"
      },
      {
        "type": "click",
        "timestamp": 3000,
        "element": {
          "tag": "select",
          "name": "category1",
          "selector": "[name='category1']"
        }
      },
      {
        "type": "select_option",
        "timestamp": 3500,
        "option": {
          "value": "viajes",
          "text": "Viajes"
        }
      },
      {
        "type": "validation_error",
        "timestamp": 4000,
        "element": {
          "tag": "input",
          "type": "password"
        },
        "error_message": "Las contraseñas no coinciden",
        "error_class": "error-text"
      },
      {
        "type": "click",
        "timestamp": 5000,
        "element": {
          "tag": "button",
          "text": "REGISTRARSE",
          "class": "btn btn-primary"
        }
      },
      {
        "type": "page_transition",
        "timestamp": 6000,
        "from_url": "https://plataforma.welalah.com/#/register",
        "to_url": "https://plataforma.welalah.com/#/login",
        "transition_type": "redirect"
      }
    ],
    "network_requests": [
      {
        "method": "POST",
        "url": "https://api.welalah.com/auth/register",
        "status": 201,
        "response_time": 1500,
        "payload": {
          "email": "user@example.com",
          "password": "***",
          "category1_id": "uuid-1",
          "category2_id": "uuid-2",
          "category3_id": "uuid-3",
          "consent": true
        }
      }
    ]
  }
}
```

---

## 🎯 QUESIONES A VALIDAR CON STITCH

Después de grabar, verifica:

### Validaciones
- [ ] ¿Email válido requerido?
- [ ] ¿Contraseña requiere mayús + minús + número?
- [ ] ¿Las contraseñas deben coincidir?
- [ ] ¿Categorías son obligatorias (3)?
- [ ] ¿Checkbox privacidad es requerido?

### Comportamientos
- [ ] ¿Botones se deshabilitan durante carga?
- [ ] ¿Hay spinner/loader visual?
- [ ] ¿Mensajes de error aparecen inline?
- [ ] ¿Campos se limpian después del envío?
- [ ] ¿Hay redirección automática tras éxito?

### UX
- [ ] ¿Tooltips en campos complejos?
- [ ] ¿Ayuda contextual (help text)?
- [ ] ¿Feedback visual en hover/focus?
- [ ] ¿Tab order lógico?
- [ ] ¿Accesibilidad (labels, ARIA)?

---

## 📁 DÓNDE GUARDAR ARCHIVOS STITCH

Crea carpeta en tu proyecto:

```
welalah-project/
├── 01-referencias/
│   ├── pantallas/ (ya existe)
│   ├── videos/ (ya existe)
│   ├── contenidos/ (ya existe)
│   └── 📁 stitch/ ← NUEVA CARPETA
│       ├── flujo-registro.json
│       ├── flujo-login-error.json
│       ├── flujo-crear-encuesta.json
│       ├── flujo-filtrar-dashboard.json
│       └── README-STITCH.md
```

---

## 🔄 COMPARAR STITCH CON DOCUMENTO TÉCNICO

Después de exportar de Stitch:

1. **Abre tu documento técnico** (este archivo)
2. **Lee la sección relevant** (Ej: "03-AUTENTICACION.md")
3. **Compara con flujo grabado:**
   - ¿Validaciones coinciden?
   - ¿Mensajes de error son exactos?
   - ¿Flujo es el que esperabas?
   - ¿Hay comportamientos no documentados?

4. **Si hay discrepancias:**
   - Actualiza documento técnico
   - Nota en: `02-analisis/DISCREPANCIAS-ENCONTRADAS.md`

---

## ⚡ FLUJO RECOMENDADO: STITCH + CLAUDE

**Opción Más Potente:**

```
1. Graba con Stitch
2. Exporta como JSON
3. En Claude in Chrome/Chat:
   - Pega el JSON
   - Di: "Analiza este flujo Stitch y compáralo 
     con nuestras especificaciones. 
     ¿Hay validaciones o comportamientos 
     que falten documentar?"
4. Claude identifica gaps
5. Actualiza documento técnico
```

---

## 📋 CHECKLIST: ANTES DE PASAR A COWORK

- [ ] Instalaste Stitch en Chrome
- [ ] Grabaste al menos 3 flujos principales
- [ ] Exportaste como JSON
- [ ] Guardaste en `/01-referencias/stitch/`
- [ ] Comparaste con documento técnico
- [ ] Actualizar discrepancias si las hay
- [ ] Documento técnico está 100% completo

**Entonces SÍ puedes ir a Cowork y Claude Code** ✅

---

## 🎓 RECURSOS ADICIONALES

- [Documentación Stitch oficial](https://chrome.google.com/webstore)
- [Tutorial videos Stitch](https://www.youtube.com/results?search_query=stitch+browser+recording)
- Comparar con: `/03-AUTENTICACION.md` (validaciones esperadas)

---

**Próxima parada:** Después de grabar con Stitch, vuelve aquí y ejecuta Cowork. 🚀
