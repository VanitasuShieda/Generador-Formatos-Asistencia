# Plantilla de documento — Google Docs (constancia)

Este es el esquema de placeholders que el backend (`GoogleScript.js`, acción `submit`) reemplaza en el documento plantilla de Google Docs antes de generar el PDF. Úsalo como referencia al editar la plantilla en Google Docs.

## Placeholders reemplazados

| Placeholder | Valor | Origen |
|-------------|-------|--------|
| `{{NOMBRE_ALUMNO}}` | Nombre completo del alumno | `nombreAlumno` del formulario |
| `{{T_ALUMNO}}` | `alumno` / `alumna` / `estudiante` | `identidadAlumno` (sexo del alumno) |
| `{{DIRECTOR}}` | Nombre completo del director(a) | `director` del formulario |
| `{{TITULO}}` | `DIRECTOR DE` / `DIRECTORA DE` | Sexo del director |
| `{{SALUDO}}` | `Apreciable director` / `Apreciable directora` | Sexo del director |
| `{{ESCUELA}}` | Nombre de la escuela (mayúsculas) | `escuela` del formulario |
| `{{FECHA}}` | Fecha de hoy en español | `formatDateSpanish(new Date())` |
| `{{FECHAEVENTO}}` | Fecha del evento en español | `FECHA_EVENTO` de InfoEvento |
| `{{EVENTO}}` | Nombre del evento | `EVENTO` de InfoEvento |
| `{{ORGANIZADOREVENTO}}` | Organizador responsable | `ORGANIZADOR` de InfoEvento |
| `{{LUGAREVENTO}}` | Lugar / ciudad | `LUGAR` de InfoEvento |

## Flujo de generación

1. `submit` lee `InfoEvento` de Sheets.
2. Valida ventana `INICIO` / `FIN` (si definida).
3. Copia el archivo `TEMPLATE_ID` en Drive.
4. `body.replaceText` para cada placeholder.
5. Exporta a PDF, guarda en carpeta de respaldo (`ROOT_BK_FOLDER_ID`), devuelve URL.

## Configuración requerida (Properties de Apps Script)

| Propiedad | Descripción |
|-----------|-------------|
| `SPREADSHEET_ID` | ID de la hoja con `InfoEvento` y `OAUsers` |
| `TEMPLATE_ID` | ID del documento Google Docs plantilla (este archivo) |
| `ROOT_BK_FOLDER_ID` | ID de la carpeta Drive donde guardan los PDF |

Ninguno de estos IDs va hardcodeado en `GoogleScript.js`; véase `.env.example`.
