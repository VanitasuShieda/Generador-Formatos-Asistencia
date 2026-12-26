# Plantilla de configuración de evento — InfoEvento

Esta plantilla documenta los campos que el sistema lee de la hoja `InfoEvento` de Google Sheets (clave | valor). El panel de administración (`AdminPanel`) permite editar estos valores y se reflejan en el formulario del alumno y en los PDF generados.

| Clave | Descripción | Ejemplo | Obligatorio |
|-------|-------------|---------|-------------|
| `EVENTO` | Nombre del evento que aparece en la constancia | Tlacuaches Marching Band | Sí |
| `FECHA_EVENTO` | Fecha del evento (ISO `YYYY-MM-DD`) | 2026-03-31 | Sí |
| `LUGAR` | Lugar / ciudad del evento | Auditorio Estatal | Sí |
| `ORGANIZADOR` | Organización responsable | Secundaria del Deporte | Sí |
| `INICIO` | Fecha/hora de apertura de generación (ISO) | 2026-03-01T08:00 | No* |
| `FIN` | Fecha/hora de cierre de generación (ISO) | 2026-04-15T18:00 | No* |

\* Si `INICIO` y `FIN` están vacíos, no hay ventana de restricción: se puede generar en cualquier momento. Si se definen, `submit` rechaza la generación fuera del rango `[INICIO, FIN]`.

## Hoja OAUsers (login admin)

| Columna A | Columna B | Descripción |
|-----------|-----------|-------------|
| correo | contraseña | Credenciales de acceso al panel admin (correo insensible a mayúsculas) |

## Notas

- Los IDs de hoja, plantilla y carpeta de respaldo **no están en este archivo**. Se configuran como Properties de Apps Script (`SPREADSHEET_ID`, `TEMPLATE_ID`, `ROOT_BK_FOLDER_ID`), véase `.env.example`.
