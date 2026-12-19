# geo-pilot

GEO Pilot — мікро-SaaS: AI-Search Optimizer для інтернет-магазинів (Shopify / WooCommerce / OpenCart).
Власний проєкт. Код: `/Volumes/Projects/MAMP/htdocs/other/own/geo-pilot` (поки лише локально, без remote).

- Стек: Next.js (App Router) + TypeScript + Tailwind + shadcn/ui, Supabase (Postgres, Auth, RLS), OpenAI + Perplexity Sonar, Lemon Squeezy.
- Специфікація (майстер-промпт із Gemini): `/Volumes/Projects/materials/other/own/geo-pilot/gemini-answers/claude-prompt.md`, розбір — `geo-pilot.md` поруч.
- Схема БД: `supabase/migrations/`. Сервер ходить під service_role; публічний звіт `/audit/[id]` рендериться сервером, анонімного доступу до таблиць нема.
