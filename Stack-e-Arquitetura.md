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
| Pagamento | **InfinitePay** (substitui Mercado Pago/Stripe) | PIX/cartão, ADR 2026-05-08 |
| WhatsApp | EvolutionAPI auto-hospedada em **Oracle Cloud Always Free** (ARM Ampere) | Custo recorrente zero, controle do número |
| Fila WhatsApp | **Upstash Redis (REST)** + worker Node em VM Oracle | Webhook responde <200ms; worker isolado consome com retry exponencial |
| Inbound tunnel | **Cloudflare Tunnel** → `evo.direitofacil.com.br` | Sem IP público na VM, free tier |
| Chat dúvidas | Widget web flutuante + `/api/chat` síncrono com guardrails (regex pre + LLM classifier post) | RF038. WhatsApp restrito a entrega/OTP/alertas — chat só web no MVP |
| Hospedagem | Vercel (frontend + API Routes) + Supabase Cloud + Oracle Cloud (worker WA) | |
| Observabilidade | Sentry (erros) + PostHog (analytics) + KPI views SQL em Supabase | Stack enxuta, free tiers |
| CI/CD | GitHub Actions | Workflow `test-llm` nightly bate OpenRouter real |
| Filas | Upstash Redis para `wa:delivery` + `wa:otp`; `pg_cron` para crons diários (alerta expira, anonimizar chats) | |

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

## Entrega WhatsApp + Chat de dúvidas (EPIC-6)

Pós-pagamento aprovado, o PDF do requerimento é entregue por WhatsApp em <1min. Chat web de dúvidas com LLM real e guardrails fortes contra aconselhamento jurídico personalizado.

### Fluxo de entrega

1. Webhook InfinitePay aprovado em `/api/webhooks/infinitepay` → INSERT `mensagens_whatsapp` (status `pendente`) + `enqueueDelivery` no Upstash Redis. Responde <200ms.
2. Worker Node em VM Oracle consome `wa:delivery` (BRPOP loop), busca signed URL do PDF (TTL 24h, Supabase Storage), chama `evolution.sendMedia`. Persiste `external_message_id` e status.
3. EvolutionAPI envia status delivered/read via webhook inbound (`/api/webhooks/evolution`, HMAC verified) → UPDATE em `mensagens_whatsapp`.
4. Falha retryable: `tentativas++`, re-enqueue com backoff. Após 5 tentativas: `falha_permanente` + evento estruturado.

### Chat web

- `POST /api/chat` síncrono. Rate limit Upstash sliding window 20 turnos/h por `sessionId`.
- **Pre-guardrail:** regex blacklist (CPF, RG, valor monetário, "vou processar", "meu advogado") → resposta canned disclaimer canônico, sem chamar LLM.
- LLM real via OpenRouter — `meta-llama/llama-3.3-70b-instruct:free` primário + `google/gemma-4-31b:free` fallback. System prompt restrito + history últimas 8 mensagens.
- **Post-guardrail:** chamada LLM curta "esta resposta dá aconselhamento jurídico personalizado? S/N". Hit → substitui pela mensagem canônica do [Disclaimer OAB](LGPD#disclaimer-oab).
- Persistência em `conversas_chat`. Anonimização após 7 dias via cron `pg_cron`.

### Crons diários (pg_cron)

| Cron | Schedule UTC | Edge Function | Função |
|------|--------------|---------------|--------|
| Alerta expiração PDF | `0 12 * * *` (09h BRT) | `alerta-expiracao-pdf` | Envia alerta 7d antes do PDF expirar (RF035) |
| Anonimização chats | `0 13 * * *` | `anonimizar-chats` | Zera `mensagens` de `conversas_chat` com 7d+ |

### Segurança

- Número WhatsApp at rest cifrado **AES-256-GCM** (`protocolos.whatsapp_cifrado`). Chave `WHATSAPP_ENCRYPTION_KEY` compartilhada Vercel ↔ worker Oracle.
- Webhook inbound EvolutionAPI valida HMAC com `EVOLUTION_WEBHOOK_SECRET`.
- Worker é o único processo que fala com EvolutionAPI; webhooks Vercel nunca chamam direto.

### Decisões

Ver ADR [[2026-05-20-epic6-arquitetura-entrega-whatsapp]] no vault.
