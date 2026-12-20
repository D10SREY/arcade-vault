# CLAUDE.md

Este archivo orienta a Claude Code (claude.ai/code) cuando trabaja con el código de este repositorio.

@AGENTS.md

## Proyecto

Arcade Vault es una plataforma para jugar online y competir por la mayor cantidad de puntos. El repositorio todavía es la plantilla de `create-next-app` (`app/page.tsx`, los metadatos y `lang="en"` son los que vienen por defecto): aún no hay juegos, puntuaciones, persistencia ni autenticación. El README está escrito en español.

## Flujo de trabajo: Spec Driven Design

Las funcionalidades se construyen partiendo de una especificación, con las skills `/spec` y `/spec-impl` de [Klerith/fernando-skills](https://github.com/Klerith/fernando-skills): primero se escribe la especificación y luego se implementa a partir de ella. Si esas skills no están disponibles en la sesión, se instalan con `npx skills@latest add Klerith/fernando-skills`.

## Comandos

```bash
npm run dev     # servidor de desarrollo en http://localhost:3000
npm run build   # build de producción
npm run start   # sirve el build de producción
npm run lint    # ESLint (flat config); un solo archivo: npm run lint -- app/page.tsx

# Comprobación de tipos. Primero typegen: genera los tipos globales de rutas (LayoutProps, PageProps)
npx next typegen && npx tsc --noEmit
```

No hay ningún framework de tests ni script de tests configurado.

## Arquitectura

Next.js 16 con App Router, React 19 y TypeScript (strict). El alias de importación `@/*` apunta a la raíz del repositorio, no a `src/`.

`next.config.ts` activa comportamientos que cambian la forma de escribir las rutas:

- `cacheComponents: true`: la obtención de datos es dinámica por defecto y la caché se activa explícitamente con `use cache` (con `cacheLife`/`cacheTag`). Las rutas se prerenderizan parcialmente, así que los datos sin caché o que dependen de la petición necesitan un límite `<Suspense>`. La opción de segmento `runtime` no está soportada. El estado de los componentes se conserva al navegar en el cliente (React `<Activity>`), así que no cuentes con que se desmonten para reiniciarlo, por ejemplo en una partida.
- `partialPrefetching: true`: `<Link>` precarga un solo app shell por ruta; el contenido que depende de `params`/`searchParams` se resuelve después de navegar, salvo que el enlace use `prefetch={true}`.

Tailwind CSS v4 se ejecuta con el loader `@tailwindcss/turbopack` declarado en `turbopack.rules`, no con PostCSS. No existe `tailwind.config.*`: los tokens del tema están en el bloque `@theme inline` de `app/globals.css`, y el modo oscuro sigue `prefers-color-scheme`.
