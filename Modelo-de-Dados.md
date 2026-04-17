# Modelo de Dados

## Tabelas Principais

| Tabela | Campos principais | Considerações LGPD |
|--------|-------------------|--------------------|
| `consultas` | id (uuid), session_id (uuid anônimo), respostas_formulario (jsonb), resultado_ia (jsonb), score_aderencia (numeric), criado_em | Não armazena nome, CPF ou contato nesta fase |
| `protocolos` | id, codigo (varchar único, `AAAA-XXXXXX`), telefone_hash, telefone_ultimos_digitos (4), tipo_documento (enum), status (aguardando_pagamento, pago, gerado, expirado, reembolsado), criado_em, expira_em (+6 meses) | Telefone em hash com salt; 4 últimos dígitos para suporte |
| `dados_documento` | id, protocolo_id (fk), payload_criptografado, hash_integridade, criado_em, expira_em | PII criptografada em coluna; chave via KMS; descarte após 6 meses |
| `documentos_gerados` | id, protocolo_id (fk), storage_path, hash_conteudo (sha256), tamanho_bytes, gerado_em, removido_em | PDF removido após 6 meses; metadados retidos |
| `pagamentos` | id, protocolo_id (fk), valor, moeda, metodo (pix/cartao/boleto), status, gateway, transacao_externa_id, criado_em, confirmado_em | Retenção legal de 5 anos para fins fiscais |
| `templates_documentos` | id, tipo_documento, versao (semver), schema_pdfme (jsonb), schema_dados (jsonb), prompt_ia, publicado, publicado_em, criado_por, ambiente (homolog/prod) | Versionamento completo; auditoria de quem publicou |
| `eventos_auditoria` | id, ator, ator_tipo (usuario_anonimo/sistema/admin), acao, entidade, entidade_id, payload, ip_hash, user_agent, criado_em | Retenção de 5 anos; sem PII em claro |
| `codigos_verificacao` | id, protocolo_id (fk), codigo_hash, tentativas (int), valido_ate, usado (boolean) | Hash bcrypt; expiração curta (10 min) |
| `chats_ia` | id, session_id, protocolo_id (nullable), mensagens (jsonb), tokens_in, tokens_out, modelo, criado_em | Mensagens anonimizadas após 7 dias; métricas agregadas mantidas |
| `usuarios_admin` | id, email, perfil (viewer/operator/admin), mfa_habilitado, criado_em | Gerenciado via Supabase Auth |

## Princípios de Modelagem

- **Minimização de PII** na fase de consulta — nunca coletar dado identificável antes de necessário.
- **Criptografia em coluna** para PII da fase paga, com chave gerenciada via KMS.
- **Hashes irreversíveis** para identificadores de longo prazo (telefone).
- **Auditoria desacoplada** do dado operacional — permite descarte do dado sem perder rastreabilidade do evento.
- **Row Level Security (RLS)** ativa no Supabase para todas as tabelas.

## Política de Retenção

| Categoria | Prazo |
|-----------|-------|
| PDF gerado (storage) | 6 meses |
| Código de verificação (hash) | 10 minutos |
| Mensagens de chat IA | 7 dias (após, apenas agregados) |
| Dados de pagamento | 5 anos (obrigação fiscal) |
| Eventos de auditoria | 5 anos |
| PII em `dados_documento` | 6 meses (descarte criptográfico) |

## Formato do Protocolo

`AAAA-XXXXXX` → `2026-A8K3F2`

- `AAAA` — ano com 4 dígitos
- `XXXXXX` — 6 caracteres alfanuméricos maiúsculos, sem caracteres ambíguos (`0`, `O`, `I`, `1`)
