# AGENTS.md — jmfr-products-pack

Librería de componentes de producto (patrón compound components) publicada en npm.

## Stack

- React 19.2.7
- TypeScript 6.0.3
- Vitest 4.1.8
- Rollup 4.61.1

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm test` | `vitest run` |
| `npm run test:watch` | `vitest watch` |
| `npm run build` | `npm run test && rollup -c rollup.config.mjs` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/components/` | ProductCard, Image, Title, Buttons |
| `src/hooks/` | useProduct |
| `src/index.ts` | API pública |
| `rollup.config.mjs` | Build |

## Arquitectura

- Compound components con contexto + render props para estado externo.

## Convenciones

- Exportar todo lo público en `src/index.ts`.
- React como peer dependency.

## Precauciones

- `build` ejecuta tests antes de Rollup.

Más detalle en [README.md](./README.md).
