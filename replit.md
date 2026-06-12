# Sistema Pastelaria

Sistema de gestão para pastelaria brasileira: produtos, vendas, despesas, dashboard e relatórios.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/pastelaria run dev` — run the frontend
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS v4 + Recharts
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for all contracts)
- `lib/db/src/schema/` — Drizzle ORM table definitions (produtos, vendas, despesas, configuracoes)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/pastelaria/src/pages/` — Frontend pages (dashboard, vendas, produtos, despesas, relatorios, configuracoes)

## Architecture decisions

- Contract-first: OpenAPI spec drives both server Zod validation and frontend React Query hooks via Orval codegen
- Numeric fields stored as `numeric` in Postgres, cast to `Number()` at API boundary
- Settings stored as key-value rows in `configuracoes` table with sensible defaults
- Dashboard aggregates computed via SQL (no caching layer needed at this scale)

## Product

- **Dashboard**: Resumo financeiro do dia e do mês, gráfico de vendas dos últimos 30 dias, despesas por categoria
- **Vendas**: Registrar nova venda (produto + quantidade + forma de pagamento), histórico
- **Produtos**: Cardápio com preços, ativar/desativar produtos
- **Despesas**: Lançamento de despesas por categoria (Ingredientes, Aluguel, Energia, Outros)
- **Relatórios**: Gráficos detalhados, ranking de produtos mais vendidos
- **Configurações**: Nome da empresa, moeda, backup automático

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After any OpenAPI spec change, always re-run `pnpm --filter @workspace/api-spec run codegen`
- Numeric DB columns (preco, total, valor) are strings in Drizzle — always wrap with `Number()` before sending to API responses

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
