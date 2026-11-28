# GTA VI PC RACE v2

## Configuración elegida
- Plataforma: YouTube.
- Alojamiento objetivo: nube, sin depender del PC local.
- Música: continua, con reducción de volumen durante escenas especiales.
- Emisión: panel de seguimiento más escenas cinematográficas.
- Controles: separados en `admin.html`; pantalla pública en `index.html`.

## Abrir
Abre `index.html` para la pantalla pública y `admin.html` para el panel privado. La pantalla pública no contiene botones de prueba ni controles de administración.

## Estado real de esta entrega
Esta versión es el frontend v2 y una base para el despliegue. La pantalla pública consulta `GET /api/public-state` cada 15 segundos. Si no existe backend, muestra "Backend no conectado" y no inventa estadísticas. El panel admin guarda solo datos locales de demostración; aún no administra una instancia cloud.

El JSON del endpoint debe incluir:
- `projects`: `name`, `repo`, `githubUrl`, `verifiedProgress`, `verification` (`confirmed`, `reported`, `pending`), `stage`, `evidenceSummary`, `stars`, `openPRs`, `fps`, `updatedAt`.
- `events`: `title`, `description`, `priority` (`normal`/`epic`), `createdAt`, `url`.
- `goals`: `name`, `value`, `target`.
- `lastUpdated`, `githubStatus`.
- `music.playlist`: hasta 20 pistas con `title`, `artist`, `url`.

## Backend necesario para la versión 24/7
1. API Node.js/TypeScript + PostgreSQL.
2. Trabajador GitHub con REST API, webhooks, caché y gestión de rate limits.
3. Sistema evidence-first inspirado en PortWatch: cada hito conserva URL de evidencia, autoría, fecha, entorno de prueba, GPU, resolución, FPS y nivel de verificación. Los commits no generan porcentaje técnico automáticamente.
4. YouTube Data API con OAuth del canal, chat en tiempo real, comandos y métricas permitidas. Los tokens deben almacenarse cifrados en el servidor.
5. Motor de eventos con cola, deduplicación, prioridades y WebSocket/SSE.
6. Música en almacenamiento cloud, con licencias adecuadas; el reproductor baja volumen durante escenas y lo recupera después.
7. Codificador persistente en VM cloud (OBS o FFmpeg según la escena final), con supervisor, reinicio automático, logs y alertas.
8. Despliegue separado de frontend, API, base de datos y codificador.

## OBS
Añade solo `index.html` servido desde el dominio público como Browser Source. No uses `admin.html` en la emisión. Resolución recomendada 1920x1080.

No hay credenciales incluidas. El despliegue cloud 24/7 tiene coste y requiere configurar la cuenta/canal de YouTube y sus permisos.
