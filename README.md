# CAPS SAN PIO 2 - WEBSITE

Website con directorio interactivo e información para pacientes del **Centro de Salud San Pío II** (Santo Domingo 369, Barrio San Martín, La Rioja capital, Argentina).

Es una página web de un solo archivo (`index.html`), sin instalación ni servidor, pensada para verse bien tanto en el celular de los pacientes como en la computadora de recepción.

## Qué incluye

- **Directorio médico:** profesionales y servicios con días y horarios de atención, indicación de turno previo u orden de llegada, y cómo pedir turno. Se puede buscar por nombre o especialidad y filtrar por especialidad y día.
- **Preparación para estudios:** fichas con ayuno, indicaciones previas y qué traer (análisis, ecografías, electrocardiograma, glucemia). Incluye un botón para copiar las indicaciones y enviarlas por WhatsApp.
- **Novedades y campañas:** cartelera de noticias. El personal con usuario y contraseña puede publicar y eliminar novedades.
- **Contacto rápido:** dirección, teléfono, horario general y botones directos a WhatsApp, Canal de WhatsApp y Facebook.

## Tecnologías

HTML, [React 18](https://react.dev/) (versión UMD, sin compilación), [htm](https://github.com/developit/htm) y [Tailwind CSS](https://tailwindcss.com/) cargados desde CDN. Requiere conexión a internet para cargar esas librerías.

## Cómo editar los datos

Todos los datos están al inicio del script de `index.html`, bajo el comentario `DATOS EDITABLES`:

| Arreglo / constante | Qué contiene |
|---|---|
| `CENTRO` | Dirección, teléfono, WhatsApp, horario general, Canal de WhatsApp y Facebook |
| `PROFESIONALES` | Profesionales y servicios: horarios, días, modo de atención y notas |
| `ESTUDIOS` | Estudios con ayuno, indicaciones y qué traer |
| `NOVEDADES_INICIALES` | Novedades que se muestran al abrir la página |
| `USUARIOS` | Usuarios del personal autorizados a publicar novedades |

Las indicaciones de los estudios son orientativas: conviene que las valide el equipo médico.

## Acceso del personal

Desde la pestaña **Novedades**, el botón **Acceso del personal** pide usuario y contraseña. Una vez dentro se pueden publicar y eliminar novedades.

Para crear un usuario nuevo:

1. Ingresar con una cuenta existente.
2. Abrir **Crear credenciales nuevas**, escribir el usuario y la contraseña, y presionar **Generar línea**.
3. Pegar la línea generada dentro de `USUARIOS` en `index.html` y volver a subir el archivo.

Las contraseñas no se guardan en el código, solo su hash (SHA-256).

### Limitaciones

- La verificación se hace en el navegador. Evita que un paciente publique desde la interfaz, pero no equivale a la seguridad de un servidor.
- Las novedades publicadas desde la página se ven solo en esa sesión del navegador. Para dejarlas fijas, agregarlas a `NOVEDADES_INICIALES` y volver a subir el archivo.
- Si el repositorio es público, el código y los hash de los usuarios son visibles.

## Cookies y medición del uso

El sitio muestra un aviso de cookies y **solo mide el uso si el visitante acepta**. Si rechaza, no se carga ninguna herramienta de estadísticas y se borran las cookies de medición.

- **Cookie propia:** `sanpio2_cookies` (6 meses), guarda la elección del visitante.
- **Estadísticas:** Google Analytics 4 (`_ga`, `_ga_*`), con IP anonimizada. No se envían nombres, DNI ni datos de salud.
- **Eventos medidos:** secciones vistas, uso del botón "Copiar indicaciones" y clics en los botones de contacto (teléfono, WhatsApp, Canal y Facebook).
- **Cambiar la decisión:** enlace "Configurar cookies" al pie de la página.

Para activar la medición, crear una propiedad en [Google Analytics](https://analytics.google.com/) y pegar el ID de medición (`G-XXXXXXXXXX`) en la constante `ANALYTICS_ID`, dentro de `DATOS EDITABLES`. Mientras esté vacía no se mide nada.

## Publicación con GitHub Pages

1. Subir `index.html` a la raíz del repositorio.
2. Ir a **Settings → Pages**.
3. En **Source**, elegir **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Guardar. A los pocos minutos la página queda disponible en `https://<usuario>.github.io/<repositorio>/`.

## Contacto del CAPS

- **Dirección:** Santo Domingo 369, Barrio San Martín, La Rioja
- **Teléfono:** 3804468547
- **WhatsApp:** 3804852345
- **Redes:** [@sanpio2](https://www.facebook.com/sanpio2) (Facebook e Instagram)
- **Horario:** lunes a viernes, sin atención fines de semana ni feriados

La atención en el centro es gratuita: el acceso a la salud es un derecho público.
