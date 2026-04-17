# Casos de Uso

## UC01 — Realizar Consulta Gratuita de Direitos

| Item | Descrição |
|------|-----------|
| Ator | Cidadão (usuário final) |
| Pré-condição | Cidadão acessa o site em qualquer dispositivo |
| Fluxo principal | 1. Clica em "Iniciar Consulta". 2. Aceita consentimento LGPD. 3. Responde formulário adaptativo. 4. Sistema classifica benefícios via IA com score de aderência. 5. Apresenta resultado em linguagem simples. |
| Fluxos alternativos | Abrir chat IA para dúvida e retornar. Falha na IA → mensagem de tentar novamente. Nenhum benefício → orientação alternativa. |
| Pós-condição | Consulta registrada com identificador anônimo, resultado disponível em tela e por link compartilhável. |

## UC02 — Gerar e Pagar Documento Administrativo

| Item | Descrição |
|------|-----------|
| Ator | Cidadão |
| Pré-condição | UC01 concluído com pelo menos um benefício elegível |
| Fluxo principal | 1. Clica em "Gerar Documento". 2. Preenche dados pessoais. 3. Revisa resumo e preço. 4. Escolhe método (PIX, cartão, boleto) e paga. 5. Gateway notifica via webhook. 6. Sistema enfileira job de geração. 7. IA preenche template, renderiza PDF, armazena. 8. Tela de sucesso com download e protocolo. |
| Fluxos alternativos | Validação falha → campos destacados. Pagamento recusado → nova tentativa. Falha na geração → admin notificado, reembolso oferecido. |
| Pós-condição | Protocolo criado, pagamento registrado, PDF disponível, WhatsApp enfileirado. |

## UC03 — Receber Protocolo e Documento via WhatsApp

| Item | Descrição |
|------|-----------|
| Ator | Cidadão + Sistema |
| Pré-condição | UC02 concluído |
| Fluxo principal | 1. Sistema chama EvolutionAPI. 2. Mensagem enviada com protocolo, link de download e instruções. 3. Webhook confirma recebimento. |
| Fluxos alternativos | Falha de envio → flag + nova tentativa em 5, 15 e 60 minutos. |
| Pós-condição | Cidadão de posse do protocolo e do documento. |

## UC04 — Recuperar Documento via Protocolo

| Item | Descrição |
|------|-----------|
| Ator | Cidadão |
| Pré-condição | Cidadão tem protocolo válido não expirado |
| Fluxo principal | 1. Acessa "Recuperar Documento". 2. Informa protocolo. 3. Sistema envia código de 6 dígitos por WhatsApp. 4. Cidadão insere código. 5. Sistema valida e libera download via link assinado (30 min). |
| Fluxos alternativos | Protocolo inexistente → mensagem genérica (anti-enumeração). Código incorreto → contador incrementa; bloqueio após 5 tentativas em 1h. Documento expirado (>6 meses) → explicação da política de retenção. |
| Pós-condição | Documento entregue novamente ou negativa registrada. |

## UC05 — Tirar Dúvida com IA Durante o Preenchimento

| Item | Descrição |
|------|-----------|
| Ator | Cidadão |
| Pré-condição | Em qualquer etapa do fluxo |
| Fluxo principal | 1. Clica no botão flutuante de chat. 2. Envia mensagem. 3. Sistema aplica moderação. 4. IA responde com contexto da etapa. 5. Resposta respeita guardrails (sem aconselhamento personalizado). |
| Fluxos alternativos | Entrada bloqueada → mensagem informativa. Tentativa de conselho jurídico → guardrail devolve resposta padrão sugerindo advogado. |
| Pós-condição | Interação registrada para analytics, anonimizada. |

## UC06 — Administrador Consulta Métricas

| Item | Descrição |
|------|-----------|
| Ator | Administrador |
| Pré-condição | Autenticado com MFA |
| Fluxo principal | 1. Acessa painel. 2. Visualiza KPIs do período. 3. Filtra por intervalo, tipo, status. 4. Exporta CSV. |
| Fluxos alternativos | Volume excessivo → exportação assíncrona com notificação por e-mail. |
| Pós-condição | Relatório consultado ou exportado. |

## UC07 — Administrador Atualiza Template

| Item | Descrição |
|------|-----------|
| Ator | Administrador com perfil operador/admin |
| Pré-condição | Autenticado com permissão de templates |
| Fluxo principal | 1. Acessa "Templates". 2. Cria nova versão (semver +1). 3. Edita schema pdfme e prompt IA em homologação. 4. Gera prévia com dados de teste. 5. Marca para publicação com confirmação dupla e motivo. 6. Versão publicada; anteriores disponíveis para rollback. |
| Fluxos alternativos | Erro na renderização → mantém em homologação com diagnóstico. Rollback disponível após publicação. |
| Pós-condição | Template atualizado, evento auditado, novas gerações usam a versão publicada. |
