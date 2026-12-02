# Sistema de Matrícula – Colegio La Herradura

Aplicación web para recopilar en línea la **Ficha de Matrícula** de los alumnos del Colegio La Herradura. Los apoderados completan el formulario desde el computador o el celular, los datos se envían a una hoja de cálculo de Google Sheets y el colegio puede gestionarlos desde un panel de administración.

Sitio publicado: <https://alvarotabilos.github.io/la-herradura/formulario.html>

---

## Características

- **Formulario de 7 secciones:** datos del alumno, antecedentes familiares, sociales, apoderados, académicos, salud y verificación.
- **Validación por sección:** no se puede avanzar si faltan campos obligatorios.
- **Textos en MAYÚSCULAS:** todo lo que se escribe se convierte automáticamente (los correos se mantienen en minúsculas) y los datos se normalizan otra vez antes de enviarlos.
- **Diseño responsive:** en móvil las secciones se navegan con un menú retráctil (☰), los campos ocupan todo el ancho y los botones son fáciles de tocar.
- **Campos condicionales:** los campos "Si respondió SI, ¿cuál?" solo aparecen cuando corresponde.
- **Envío a Google Sheets** mediante Google Apps Script, con copia local en el navegador (`localStorage`).
- **Generación de PDF** de la ficha (jsPDF) y **exportación a CSV**.
- **Panel de administración** con inicio de sesión (`index.html` → `administracion.html`).

---

## Estructura del proyecto

```
la-herradura/
├── index.html              # Inicio de sesión (administración)
├── formulario.html         # Formulario de matrícula (página principal para apoderados)
├── administracion.html     # Panel de administración
├── config-gsheets.html     # Instrucciones para configurar Google Sheets
├── test-csv.html           # Página de prueba de exportación CSV
├── css/
│   ├── styles.css          # Estilos generales
│   ├── form.css            # Estilos del formulario y pestañas
│   └── admin.css           # Estilos del panel de administración
└── js/
    ├── form.js             # Lógica del formulario, validación, mayúsculas y envío
    ├── cursos.js           # Lista de cursos disponibles
    ├── config.js           # Configuración general y mapeo de campos para el PDF
    ├── utils.js            # Funciones de utilidad (RUT, fechas, descargas, etc.)
    ├── google-sheets.js    # Integración con Google Sheets / Apps Script
    ├── pdf-generator.js    # Generación del PDF de la ficha
    ├── csv-exporter.js     # Exportación a CSV
    ├── export.js           # Exportación desde el panel de administración
    ├── auth.js             # Inicio y cierre de sesión del administrador
    └── admin.js            # Lógica del panel de administración
```

> Los archivos `.pdf` y `deepseek_html_*.html` del repositorio son material de referencia (plantillas y borradores), no forman parte de la aplicación.

---

## Tecnologías

- HTML5, CSS3 y JavaScript (sin frameworks ni proceso de compilación)
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 (vía CDN) para los PDF
- Google Apps Script + Google Sheets para almacenar las matrículas
- Firebase (inicializado en `index.html`)
- GitHub Pages para el alojamiento

---

## Uso local

No requiere instalación.

1. Clona o descarga el repositorio:
   ```bash
   git clone https://github.com/AlvaroTabiloS/la-herradura.git
   cd la-herradura
   ```
2. Abre `formulario.html` en el navegador, o levanta un servidor local:
   ```bash
   python3 -m http.server 8000
   # luego visita http://localhost:8000/formulario.html
   ```

---

## Publicación en GitHub Pages

1. Sube los cambios a la rama principal.
2. En el repositorio ve a **Settings → Pages** y selecciona la rama y la carpeta raíz (`/`).
3. Espera uno o dos minutos y recarga la página con **Ctrl + F5** para evitar que el navegador use archivos en caché.

---

## Configuración

| Qué cambiar | Dónde |
|---|---|
| Lista de cursos | `js/cursos.js` (constante `CURSOS_DISPONIBLES`) |
| Cursos del selector en el HTML | `formulario.html` (campo `cursoEstudiante`) |
| Año y nombre del colegio | `js/config.js` (`SYSTEM_CONFIG.school`) |
| URL del Google Apps Script | `js/form.js` (`GOOGLE_SCRIPT_URL`) y `js/google-sheets.js` (`scriptUrl`) |
| Columnas de la hoja de cálculo | `js/google-sheets.js` (`sheetHeaders`) |
| Campos del PDF | `js/config.js` (`FIELD_MAPPING`) y `js/pdf-generator.js` |

### Configurar Google Sheets

Sigue las instrucciones de `config-gsheets.html`. En resumen:

1. Crea un proyecto en [script.google.com](https://script.google.com) con el código del Apps Script y el ID de tu hoja de cálculo.
2. Despliégalo como **aplicación web** (acceso: "Cualquiera").
3. Copia la URL que termina en `/exec` y pégala en `js/form.js` y `js/google-sheets.js`.

> Si agregas o quitas campos del formulario, actualiza también `sheetHeaders` y el Apps Script para que las columnas coincidan.

---

## Flujo de datos

```
Apoderado completa formulario.html
        │
        ▼
 Validación por sección  →  Conversión a MAYÚSCULAS
        │
        ├──► localStorage (copia local en el navegador)
        └──► Google Apps Script ──► Google Sheets
```

---

## Seguridad y privacidad

El sistema maneja **datos personales y de salud de menores de edad**, por lo que conviene tener en cuenta lo siguiente:

- **Las credenciales del administrador están escritas en `js/auth.js`.** Como es código del lado del cliente, cualquier persona puede verlas desde el navegador. Esta validación solo oculta el panel, no lo protege realmente. Para proteger datos reales se recomienda usar autenticación de Firebase Authentication u otro servicio del lado del servidor, y cambiar las credenciales actuales.
- **Los datos se guardan también en `localStorage`**, es decir, en el navegador del equipo usado para completar el formulario. En computadores compartidos esto puede dejar información visible.
- **La URL del Apps Script es pública** (queda visible en el código). Conviene validar los datos recibidos en el propio script y restringir el acceso a la hoja de cálculo.
- Si se usa Firebase, revisa las **reglas de seguridad** del proyecto para que no queden abiertas.
- Mantén la hoja de cálculo con acceso restringido solo al personal autorizado.

---

## Pendientes y mejoras sugeridas

- Actualizar los textos "2025" a "2027" en `index.html`, `administracion.html`, `config-gsheets.html` y `js/config.js`.
- Reemplazar la autenticación del administrador por una solución segura.
- Alinear los campos obligatorios definidos en `js/form.js` (plantillas JS) con los del HTML.
- Validar el dígito verificador del RUT (hoy solo se revisa el largo).
- Evitar duplicar datos en `localStorage` o borrarlos tras el envío exitoso.

---

## Autor

Proyecto desarrollado para el Colegio La Herradura por [AlvaroTabiloS](https://github.com/AlvaroTabiloS).
