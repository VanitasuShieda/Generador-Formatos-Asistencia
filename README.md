# Formats-Vanitasu — Generador de Constancias Tlacuaches

Sistema web para la generación automática de documentos PDF (constancias de participación) para alumnos. Funciona directamente desde el navegador sin instalar software: el alumno llena un formulario, el backend genera el PDF desde una plantilla de Google Docs y lo entrega para descarga (y opcionalmente por correo).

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
