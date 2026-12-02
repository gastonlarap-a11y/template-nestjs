# Dependency updates

Procedure for any agent or person bumping dependencies in this repo. Moved verbatim from
AGENTS.md (it is only needed when touching dependencies, so it no longer loads every session).

- **Siempre la última LTS/estable, nunca a ciegas.** Node objetivo = la Active LTS
  actual (hoy Node 24; revisa el calendario de releases antes de asumirlo).
  Para cada dependencia, verifica la última versión publicada (`npm view <pkg>
  version`, o las release notes oficiales) antes de bumpear — no confíes en el
  training data para decidir "cuál es la última".
- **Verifica compatibilidad de peers antes de bumpear un major.** Antes de subir
  una versión mayor, lee su changelog/migration guide oficial (WebFetch) para
  Node mínimo requerido, breaking changes de config, y peerDependencies.
- **Nunca bumpees una dependencia directa por encima de lo que un paquete interno
  (ej. `@nestjs/platform-fastify`) fija como dependencia exacta** — eso duplica
  la instalación (dos versiones distintas del mismo paquete conviviendo) y rompe
  tipos que dependen de identidad nominal (visto con `fastify`: pínalo exacto,
  sin `^`, igual a lo que `@nestjs/platform-fastify` requiere). Corre `pnpm why
  <pkg>` para confirmar una sola versión resuelta tras cualquier bump.
- **Verifica siempre en una copia aislada, nunca en el `node_modules` real del
  usuario.** Este entorno (sandbox Linux) puede estar montado sobre el
  `node_modules` real de la máquina del usuario (con binarios nativos de su
  propio SO); correr `pnpm install` ahí lo sobreescribiría con binarios de otra
  plataforma. Copia el repo a un directorio temporal, instala y verifica
  (`typecheck`, `lint`, `test`, `build`) ahí, y solo copia de vuelta los
  archivos de texto verificados (`package.json`, `pnpm-workspace.yaml`,
  `pnpm-lock.yaml`, etc.) — nunca el `node_modules` en sí.
- **pnpm ≥11 no lee `package.json#pnpm`** — toda config de pnpm (`allowBuilds`,
  `supportedArchitectures`, etc.) vive en `pnpm-workspace.yaml`.
  `supportedArchitectures` incluye `linux`/`darwin`/`win32` × `x64`/`arm64` para
  que el lockfile resuelva los binarios nativos opcionales (`unrs-resolver`,
  motor de Prisma, etc.) de cualquier plataforma donde se corra `pnpm install`
  — evita el clásico "Cannot find native binding" al clonar en un SO distinto
  al que generó el lockfile.
