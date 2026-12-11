# CLAUDE.md — myc-web

Guía para Claude Code en este repositorio. Mantén este archivo actualizado cuando cambien decisiones, comandos o convenciones.

## Qué es Manage Your Church

**Manage Your Church (MYC)** es un ERP open source (AGPL-3.0) para iglesias evangélicas, publicado por `diakonia-labs` en GitHub. Se divide en tres repositorios:

| Repo | Rol | Stack |
|------|-----|-------|
| **`myc-web`** (este) | Web informativa: tutoriales, redes sociales, info y descargas | Astro |
| `myc-api` | API en la nube: reglas de negocio, auth, sincronización | Go, PostgreSQL, Docker |
| `myc-app` | App multiplataforma local-first (móvil, tablet, escritorio) | React Native (Expo) + RN Web + Electron |

Diseño UX/UI: **Penpot**.

## Propósito de la web

Web pública y estática que explica qué es MYC y ayuda a usarlo:

- **Inicio / características**: módulos (miembros y familias, ministerios y grupos, eventos y calendario, finanzas), multi-iglesia y sedes, local-first y **cifrado de extremo a extremo** (ni el servidor puede leer los datos).
- **Modos de uso**: nube (oficial), solo local (sin cuenta) y self-hosted — explicar claramente las diferencias.
- **Descargas**: enlaces a tiendas (iOS, Android) y binarios de escritorio (Windows, macOS, Linux).
- **Tutoriales**: guías paso a paso de la app (contenido principal y que más crecerá).
- **Self-hosting**: guía para desplegar `myc-api` con Docker.
- **Redes sociales y comunidad**: enlaces, repos de GitHub, cómo contribuir.
- **Legal**: privacidad, términos, licencia AGPL-3.0.

No hay backend propio: la web no llama a `myc-api` salvo que se decida explícitamente (p. ej. estado del servicio).

## Stack y convenciones

- **Astro** con salida estática. Gestor de paquetes: **pnpm**. TypeScript `strict`.
- **Content collections** con esquemas tipados (zod) para tutoriales (MDX/Markdown). Cada tutorial: `title`, `description`, `module`, `platforms`, `order`, `updatedAt`, `lang`.
- **i18n**: español (por defecto) e inglés con el routing i18n de Astro (`/` español, `/en/` inglés). Todo texto de UI en archivos de traducción; los tutoriales existen por idioma.
- JavaScript mínimo en cliente: usar islas sólo cuando haga falta interactividad.
- Seguir el sistema de diseño de Penpot (tokens de color, tipografía, espaciado) para mantener coherencia visual con `myc-app`.
- SEO: metadatos y Open Graph por página, `sitemap`, `hreflang` entre idiomas.
- Accesibilidad: HTML semántico, contraste suficiente, imágenes con `alt`, navegación por teclado.
- Imágenes optimizadas con `astro:assets`; capturas de la app en `src/assets/`.
- Enlaces a redes sociales y descargas centralizados en un único archivo de configuración (p. ej. `src/config/site.ts`), no repetidos por páginas.

## Estructura (propuesta, ajustar al crear el proyecto)

```
src/
  pages/            # rutas (es por defecto, en/ para inglés)
  layouts/
  components/
  content/
    tutorials/
      es/
      en/
  i18n/             # traducciones de UI
  config/site.ts    # redes sociales, enlaces de descarga, repos
  assets/
public/
```

## Comandos

> Pendiente: el proyecto aún no está inicializado. Al crearlo, documentar aquí los comandos reales (`pnpm install`, `pnpm dev`, `pnpm build`, `pnpm preview`, lint/check).

## Decisiones pendientes

- Plataforma de hosting: **Netlify o Vercel** (plan gratuito), falta elegir cuál. Mantener la salida estática para que el despliegue sea portable entre ambas y no depender de funciones de servidor propietarias.
- Dominio.
- Analítica respetuosa con la privacidad (o ninguna).
- Integración de tutoriales en vídeo (YouTube/PeerTube) además de texto.
