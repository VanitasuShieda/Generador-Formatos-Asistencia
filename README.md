# Formats-Vanitasu — Generador de Constancias Tlacuaches

Sistema web para la generación automática de documentos PDF (constancias de participación) para alumnos. Funciona directamente desde el navegador sin instalar software: el alumno llena un formulario, el backend genera el PDF desde una plantilla de Google Docs y lo entrega para descarga (y opcionalmente por correo).

## Sobre este proyecto

**¿Qué es?** Una herramienta gratuita y de código abierto para que cualquier institución educativa emita constancias de participación a sus alumnos sin instalar programas ni pagar servidores. Todo corre en la nube de Google (Apps Script, Sheets, Drive) y el frontend se hostea gratis en GitHub Pages.

**¿Para quién?** Escuelas, colegios, universidades, talleres, cursos o cualquier organización que necesite generar constancias en masa para eventos, talleres o actividades estudiantiles.

**¿Por qué existe?** Para eliminar la barrera técnica y económica de emitir documentos oficiales: no requiere servidor propio, ni dominio, ni licencia de software. Cualquier persona con una cuenta de Google puede desplegarlo y adaptarlo a su institución.

**¿Se puede reutilizar?** Sí. El proyecto es libre para clonar, modificar y desplegar en tu propia cuenta de Google Apps Script y GitHub Pages. Solo necesitas:
1. Una hoja de cálculo de Google con las pestañas `InfoEvento` y `OAUsers`.
2. Un documento de Google Docs como plantilla de constancia.
3. Una carpeta de Drive para guardar los PDF generados.

## Arquitectura

| Capa | Tecnología | Rol |
|------|-----------|-----|
| Frontend | React 19 + Vite + MUI | Formulario del alumno, panel admin, vista previa de plantilla |
| Backend | Google Apps Script (`GoogleScript.js`) | Orquesta generación de documento, guarda registro y PDF |
| Base de datos | Google Sheets | `InfoEvento` (datos del evento) y `OAUsers` (login admin) |
| Almacenamiento | Google Drive | PDF generados, organizados por evento y fecha |
| Hosting | GitHub Pages | Despliegue gratuito del frontend |

## Comunicación

Frontend y backend se comunican mediante **JSONP** (`doGet` + `callback` en Apps Script) para evitar errores de CORS/preflight desde GitHub Pages. Toda la petición centraliza en `src/services/apiService.ts` con una única URL de ejecución del script.

## Flujo

1. Alumno llena `StudentForm` (nombre, identidad, escuela, director, sexo director, correo opcional).
2. `submit` envía a Apps Script, que:
   - Lee `InfoEvento` de Sheets.
   - **Valida ventana de tiempo** (`INICIO` / `FIN`): bloquea la generación si `ahora` está fuera del rango.
   - Copia la plantilla de Google Docs, reemplaza placeholders (`{{NOMBRE_ALUMNO}}`, etc.) y genera PDF.
   - Guarda el PDF en Drive (carpeta `Respaldo`) y devuelve `pdfUrl`.
3. Alumno descarga el PDF y, si dio correo, recibe copia por email.

## Panel de administración (`AdminPanel`)

Protegido por login (`LoginDialog` → hoja `OAUsers`). Permite editar `InfoEvento`:
- Nombre del evento, fecha, lugar, organizador.
- **Ventana de generación**: `INICIO` y `FIN` (fecha/hora) para habilitar/bloquear la emisión de constancias en un periodo determinado.
- Vista previa aproximada de la plantilla de Google Docs con datos de prueba.

## Variables de entorno / configuración

Los IDs sensibles **no están hardcodeados**. `GoogleScript.js` los lee de **Properties Service** de Apps Script (el equivalente a variables de entorno en GAS):

- `SPREADSHEET_ID` — ID de la hoja de cálculo con `InfoEvento` y `OAUsers`.
- `TEMPLATE_ID` — ID del documento Google Docs plantilla.
- `ROOT_BK_FOLDER_ID` — ID de la carpeta de Drive donde se guardan los PDF.

Configúralas en: *Editor de Apps Script > Proyecto > Configuración > Propiedades del script*.

Localmente hay `.env.example` (plantilla sin valores reales). `.env` está en `.gitignore` y **no se sube**.

## Cómo reutilizar o mejorar este proyecto

Si quieres usar este proyecto en tu propia institución o contribuir:

### 1. Clona y despliega
```bash
git clone https://github.com/VanitasuShieda/Formats-Vanitasu.git
cd Formats-Vanitasu
npm install
npm run dev
```

### 2. Configura el backend
Crea un proyecto en [script.google.com](https://script.google.com), pega el código de `GoogleScript.js`, y define las tres propiedades de script (`SPREADSHEET_ID`, `TEMPLATE_ID`, `ROOT_BK_FOLDER_ID`) en *Proyecto > Configuración > Propiedades del script*.

### 3. Prepara Google Sheets y Docs
- Crea una hoja con las pestañas `InfoEvento` (clave | valor) y `OAUsers` (correo | contraseña).
- Crea un documento Google Docs con los placeholders de la plantilla (ver `docs/config/plantilla-documento-template.md`).
- Consulta `docs/config/evento-config-template.md` para los campos de configuración.

### 4. Despliega el frontend
```bash
npm run build
npm run deploy   # GitHub Pages
```

### 5. Contribuye
Pull requests bienvenidos. Puedes mejorar:
- El diseño de las constancias (plantilla de Google Docs).
- Nuevos campos en el formulario de alumno.
- Autenticación más robusta que login simple por hoja.
- Envío de notificaciones por WhatsApp o SMS.
- Exportación de reportes de generación desde el panel admin.

## Scripts

```bash
npm run dev      # servidor de desarrollo (Vite)
npm run build    # build de producción
npm run preview  # previsualizar build
npm run deploy   # build + despliegue a GitHub Pages (gh-pages)
```

## Estructura

```
src/
  components/   MainLayout, LoginDialog, StudentForm, AdminPanel, AboutPage
  services/     apiService  (cliente JSONP centralizado)
  theme/        Theme (MUI)
GoogleScript.js # backend en Google Apps Script
.env.example    # plantilla de variables (no commitear .env real)
```

