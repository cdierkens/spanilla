# Spanilla

A small component and runtime library for server-rendered HTML with web reactivity.

## Layout

- `packages/spanilla`: `@dierkens.dev/spanilla`, the library. Exports `./`, `./server`, and `./web`.
- `apps/spanilla-todomvc-server`: Fastify + Cypress TodoMVC demo that consumes the library through the workspace.
- `patches`: a `rrweb-cssom` patch needed by jsdom for Spanilla's test and server setup.

## Commands

- `pnpm install`
- `pnpm build`
- `pnpm dev`
- `pnpm --filter @dierkens.dev/spanilla test`
- `pnpm --filter @dierkens.dev/spanilla test:browser`
- `pnpm --filter @dierkens.dev/spanilla-todomvc-server cy:open`
- `pnpm --filter @dierkens.dev/spanilla-todomvc-server test`
