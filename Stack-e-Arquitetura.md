# Stack e Arquitetura

## Componentes

| Camada | Tecnologia | Justificativa |
|--------|-----------|---------------|
| Frontend | Next.js 14+ (App Router) + TypeScript + Tailwind + shadcn/ui | SSR para SEO, otimização nativa de imagens, componentes acessíveis prontos |
| Backend | API Routes do Next.js (MVP); migração futura para FastAPI em serviços específicos | Reduz complexidade inicial; FastAPI entra quando houver Python pesado |
| Banco | Supabase (PostgreSQL gerenciado) | Postgres robusto, RLS nativa, dashboard de administração, Auth integrado |
| Storage | Supabase Storage | Integração nativa, controle de acesso por políticas, custo previsível |
| Auth admin | Supabase Auth com MFA | Autenticação madura, suporte a OTP e WebAuthn |
| Geração de PDF | **pdfme** (sobre react-pdf) | Templates visuais editáveis pelo time de produto sem deploy, schema-driven, leve no servidor |
| LLM | OpenRouter (Llama 3.3, Gemini Flash, DeepSeek) com camada de abstração própria (`LLMProvider`) | Custo zero/baixo no MVP; abstração permite trocar para OpenAI/Anthropic sem refatorar |
| Pagamento | **Mercado Pago** | PIX nativo, alta penetração no Brasil, checkout transparente sem login, taxas competitivas para PIX |
| WhatsApp | EvolutionAPI auto-hospedada em VPS dedicada | Custo baixo, controle do número, ampla comunidade |
| Hospedagem | Vercel (frontend + API Routes) + Supabase Cloud | Deploy simples, edge functions, zero ops inicial |
| Observabilidade | Sentry (erros) + PostHog (analytics) + Logtail/BetterStack (logs) | Stack moderna, free tiers generosos |
| CI/CD | GitHub Actions | Padrão, integração nativa com Vercel e Supabase |
| Filas | Supabase Edge Functions agendadas + tabela de jobs, ou Upstash QStash | Stack enxuta no MVP |

## Stack Frontend Específica

| Camada | Tecnologia | Observação |
|--------|-----------|------------|
| Framework | Next.js 14+ com App Router | Server Components por padrão |
| Linguagem | TypeScript `strict: true` | Tipagem rigorosa |
| Estilização | Tailwind CSS | Utility-first, sem CSS Modules |
| Componentes base | shadcn/ui | Copiados para `/src/components/ui` |
| Animações | Framer Motion | Apenas onde houver ganho perceptivo |
| Formulários | React Hook Form + Zod | Schema-driven |
| Data fetching | TanStack Query | Cache estratégico, retries, mutations |
| Ícones | Lucide React | Sempre acompanhados de texto |
| Tema | next-themes | Apenas light mode no MVP |
| Estado global | Zustand (opcional) | Preferir estado local ou query cache |
| Máscaras | react-imask / imask-react | CPF, telefone, CEP |

## Diagrama Textual

```
                ┌────────────────────────────────────────────────────┐
                │                     USUÁRIO                         │
                │            (smartphone, navegador móvel)            │
                └──────────────────────┬─────────────────────────────┘
                                       │ HTTPS
                                       ▼
                ┌────────────────────────────────────────────────────┐
                │       Next.js (App Router) na Vercel                │
                │  ┌──────────────┐   ┌────────────────────────────┐ │
                │  │   Páginas    │   │       API Routes            │ │
                │  │  React/TSX   │◄──┤  /consulta /pagamento /pdf  │ │
                │  └──────────────┘   └─────────────┬──────────────┘ │
                └────────────────────────────────────┼────────────────┘
                                                    │
        ┌───────────────────────────────────────────┼─────────────────────────────────────┐
        │                                           │                                     │
        ▼                                           ▼                                     ▼
┌──────────────────┐                 ┌─────────────────────────┐               ┌────────────────────┐
│   OpenRouter     │                 │       Supabase           │               │   Mercado Pago     │
│  (LLM Provider)  │                 │  Postgres + Storage +    │               │  PIX, Cartão,       │
│  Llama / Gemini  │                 │  Auth + Edge Functions   │               │  Boleto             │
└──────────────────┘                 └─────────────┬───────────┘               └─────────┬──────────┘
                                                   │                                     │
                                                   │  Webhook                            │  Webhook
                                                   ▼                                     ▼
                                       ┌────────────────────────────────────────────────────┐
                                       │           API Route /webhooks                       │
                                       └─────────────────────┬──────────────────────────────┘
                                                             │
                                                             ▼
                                       ┌────────────────────────────────────────────────────┐
                                       │          Job Worker (Edge Function ou QStash)       │
                                       │  1. Carrega template (pdfme)                        │
                                       │  2. Chama LLM para preencher campos                 │
                                       │  3. Renderiza PDF                                   │
                                       │  4. Salva em Supabase Storage                       │
                                       │  5. Aciona EvolutionAPI                             │
                                       └─────────────────────┬──────────────────────────────┘
                                                             ▼
                                                ┌─────────────────────────┐
                                                │     EvolutionAPI         │
                                                │   (VPS dedicada)         │
                                                │  envia PDF + protocolo   │
                                                └─────────────────────────┘

Observabilidade transversal: Sentry, PostHog, Logtail
Painel administrativo: subdomínio admin.* protegido por Supabase Auth + MFA
```

## Padrões Arquiteturais Recomendados

- **Repository Pattern** — isolamento da camada de persistência.
- **Strategy Pattern** — diferentes tipos de documento e seus templates.
- **Provider abstrato** — para LLM, gateway de pagamento e mensageria.
- **Service Layer** entre API Routes e domínio — facilita testes e migração futura para FastAPI.
