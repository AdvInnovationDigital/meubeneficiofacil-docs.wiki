# Métricas de Sucesso (KPIs)

Metas para os primeiros 90 dias do MVP.

| KPI | Definição | Meta |
|-----|-----------|------|
| Taxa de conclusão da consulta gratuita | % de usuários que iniciam e finalizam o formulário | ≥ 60% |
| Taxa de conversão consulta → pagamento | % de consultas concluídas que resultam em pagamento confirmado | ≥ 8% |
| Ticket médio | Receita bruta ÷ pagamentos confirmados | ≥ R$ 40,00 |
| NPS | Pesquisa pós-entrega via WhatsApp | ≥ 50 |
| Taxa de uso do chat de IA | % de sessões que abrem o chat ao menos uma vez | ≥ 25% |
| Taxa de recuperação por protocolo | % de protocolos que retornam para novo download | 10% a 20% (saudável) |
| Taxa de entrega WhatsApp | % de mensagens entregues com sucesso na 1ª tentativa | ≥ 95% |
| Tempo médio de geração do documento | Do pagamento confirmado ao PDF disponível (P95) | ≤ 30 segundos |
| CAC projetado | Custo total de marketing ÷ pagantes do período | ≤ R$ 15,00 |
| Taxa de chargeback | % de pagamentos contestados | ≤ 0,5% |
| Custo médio de IA por transação | Total gasto em LLM ÷ documentos gerados | ≤ R$ 0,80 |

## Observabilidade

- **Sentry** — captura de erros em frontend e backend.
- **PostHog** — analytics de funil, session replays e feature flags.
- **Logtail / BetterStack** — logs estruturados com níveis padronizados.

## Analytics Frontend

Eventos mínimos a serem instrumentados:

- `consulta_iniciada`
- `consulta_pergunta_respondida` (por etapa)
- `consulta_concluida`
- `beneficio_visualizado`
- `documento_iniciado`
- `checkout_iniciado`
- `pagamento_confirmado`
- `pdf_baixado`
- `whatsapp_entregue`
- `chat_ia_aberto`
- `chat_ia_mensagem_enviada`
- `recuperacao_iniciada`
- `recuperacao_concluida`
