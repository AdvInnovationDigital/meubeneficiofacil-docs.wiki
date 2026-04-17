# LGPD

## Aspectos Gerais

| Aspecto | Tratamento |
|---------|-----------|
| **Mapeamento** | Inventário completo de dados pessoais coletados, com base legal, finalidade, retenção e descarte por categoria |
| **Bases legais** | Consentimento (formulário), execução de contrato (geração e entrega), obrigação legal (retenção fiscal), legítimo interesse (auditoria e prevenção de fraude) |
| **DPO** | Indicação obrigatória de Encarregado pelo Tratamento de Dados, com canal de contato público |
| **Direitos do titular** | Fluxo automatizado para acesso, correção, exclusão, portabilidade e revogação de consentimento |
| **Incidentes** | Plano de resposta documentado, com prazo de comunicação à ANPD em conformidade com a LGPD |

## Política de Retenção

| Categoria de dado | Prazo |
|-------------------|-------|
| PDF gerado (storage) | 6 meses |
| Código de verificação (hash) | 10 minutos |
| Mensagens de chat IA | 7 dias (após, apenas agregados anonimizados) |
| Dados de pagamento | 5 anos (obrigação fiscal) |
| Eventos de auditoria | 5 anos |
| PII em `dados_documento` | 6 meses (descarte criptográfico após) |
| Telefone (hash com salt) | indefinido — não é PII em claro |

## Camada Frontend

Responsabilidades específicas do frontend na conformidade LGPD:

- **Banner de consentimento** antes de qualquer coleta — opt-in granular, sem caixa pré-marcada.
- **Política de privacidade linkada** em todos os pontos de coleta.
- **Formulário de direitos do titular** em página pública, sem exigir login.
- **Indicação visual** de quais dados são obrigatórios vs. opcionais.
- **Feedback explícito** ao usuário sobre o que acontece com os dados após envio.
- **Nenhum tracking de terceiros** antes do consentimento (analytics, pixels, etc.).

## Minimização de Dados

Princípio aplicado em três camadas:

1. **Fase de consulta:** zero PII. Apenas dados estruturais sobre situação (idade aproximada, ocupação, etc.).
2. **Fase de geração:** PII coletada **apenas** no que é necessário para preencher o documento.
3. **Fase pós-entrega:** PII do documento é descartada após 6 meses; apenas metadados de auditoria permanecem.

## Direitos do Titular (Canal Automatizado)

- **Acesso** — usuário com protocolo pode solicitar exportação dos dados vinculados.
- **Correção** — fluxo de reedição gratuita em 24h após geração.
- **Exclusão** — antecipação do descarte de 6 meses para qualquer momento, via canal público.
- **Portabilidade** — exportação em formato estruturado (JSON) dos dados do titular.
- **Revogação** — retirada de consentimento sem prejuízo para serviços já entregues.

**SLA:** 15 dias úteis para atendimento de solicitações, conforme LGPD.

## Incidentes

- Plano de resposta a incidentes documentado.
- Notificação à ANPD em caso de vazamento com **risco relevante** aos titulares.
- Comunicação aos titulares afetados via WhatsApp (canal primário) + e-mail (se capturado).
- Seguro cibernético contratado como mitigação financeira.

## Criptografia

- **Em repouso:** AES-256 em banco e storage.
- **Em trânsito:** TLS 1.3 em todas as comunicações.
- **Colunas com PII:** criptografia adicional com chave gerenciada via KMS.
- **Telefone:** hash com salt (irreversível).
