# videos-aura

## Propósito

Esta carpeta centraliza en `gtm-agent-bot` el repositorio de trabajo del equipo de video de **Aura Fuentes**: procesos, guiones, plantillas y referencias que hoy viven en el equipo local (`C:\Users\Aura Fuentes Alegra\Documents\VIDEOS ALEGRA`).

El objetivo es que **Claude** y **Grok Bot (Lenny / Fer / Donna)** puedan leer el mismo estándar y producir paquetes completos de GTM:

- **Toolkit** (materiales y documentación de producto/go-to-market)
- **Videos para Paid** (piezas y formatos para medios pagos)
- **Video tutorial** con enlace publicado en **YouTube**

Todo lo versionable — guiones, prompts, código, metadatos y enlaces — vive aquí; los archivos pesados no.

## Estructura de subcarpetas

| Carpeta        | Contenido |
|----------------|-----------|
| `guiones/`     | Guiones maestros, hooks y estructuras de reels, promos y tutoriales |
| `paid/`        | Piezas, formatos, briefs y referencias de anuncios para Paid Media |
| `tutoriales/`  | Estructura de tutoriales paso a paso y registro/enlaces de YouTube |
| `plantillas/`  | Código, proyectos Remotion, prompts, estilos y configuraciones |
| `referencias/` | Ejemplos aprobados, guías de estilo y notas del equipo |

## Higiene del repositorio

- **No subir** archivos binarios pesados de video (`.mp4`, `.mov`, `.mkv`). Los masters y exports van en **Google Drive** o se publican en **YouTube**; aquí dejamos **enlaces**, guiones, prompts, código y metadatos.
- **No subir** credenciales ni secretos (`.env`, tokens, claves API). Usa los secretos del entorno del agente o del despliegue (por ejemplo Coolify) y documenta solo nombres de variables sin valores.

## Cómo usar esta carpeta

1. Coloca el guion o brief en `guiones/` o `paid/` según el tipo de pieza.
2. Registra tutoriales en `tutoriales/` con título, pasos y URL de YouTube cuando exista.
3. Reutiliza y evoluciona assets en `plantillas/` (Remotion, prompts, etc.).
4. Apunta a ejemplos aprobados en `referencias/` para mantener consistencia de marca y formato.