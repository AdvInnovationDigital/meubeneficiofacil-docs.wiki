# Requisitos Funcionais

## 4.1 Consulta Gratuita de Direitos

| ID | Requisito |
|----|-----------|
| RF001 | Formulário inicial dinâmico e adaptativo — próximas perguntas variam conforme respostas anteriores |
| RF002 | Perguntas em linguagem simples, evitando termos técnicos sem explicação contextual |
| RF003 | Permitir interromper e retomar via link enviado por WhatsApp (sem cadastro) |
| RF004 | Chat de IA conversacional acessível em qualquer etapa |
| RF005 | Classificação automática via IA dos benefícios aplicáveis, com nível de aderência (alto/médio/baixo) |
| RF006 | Resultado em tela com explicação em linguagem simples e requisitos pendentes |
| RF007 | Consulta **totalmente gratuita** — sem pagamento, cadastro ou informação de pagamento como pré-condição |
| RF008 | Registrar consulta com identificador anônimo (sem CPF/RG/dado sensível na fase gratuita) |
| RF009 | Mensagem clara quando nenhum benefício for identificado |
| RF010 | Compartilhamento do resultado via WhatsApp com link efêmero (24h) |

## 4.2 Geração de Documento (Pago)

| ID | Requisito |
|----|-----------|
| RF011 | Botão "Gerar Documento" para cada benefício com aderência alta ou média |
| RF012 | Preço claro antes do checkout — zero cobrança oculta |
| RF013 | Coleta dos dados pessoais necessários ao documento |
| RF014 | PIX, cartão de crédito e boleto — sem cadastro/login do usuário |
| RF015 | Integração Mercado Pago ou Asaas com webhook de confirmação |
| RF016 | Acionar IA para preencher template com os dados coletados após confirmação de pagamento |
| RF017 | Gerar PDF com identidade visual, cabeçalho institucional e marca d'água de autenticação |
| RF018 | Download imediato do PDF |
| RF019 | Envio do PDF por WhatsApp via EvolutionAPI |
| RF020 | Reedição gratuita de dados em até 24h após a geração (erro de digitação) |
| RF021 | Recusar geração com dados obrigatórios ausentes ou inconsistentes (validação síncrona) |

## 4.3 Orientações Pós-Documento

| ID | Requisito |
|----|-----------|
| RF022 | PDF inclui lista detalhada dos documentos pessoais necessários para protocolar |
| RF023 | PDF indica órgão competente (agência INSS, Meu INSS, Central 135) com canais alternativos |
| RF024 | PDF traz passo a passo de protocolo (presencial, online, telefone) |
| RF025 | PDF informa prazos legais de análise e direitos em caso de indeferimento (recurso via CRPS) |
| RF026 | Página de sucesso pós-pagamento replica orientações em formato web acessível |

## 4.4 Sistema de Protocolo e Recuperação

| ID | Requisito |
|----|-----------|
| RF027 | Protocolo único no formato `AAAA-XXXXXX` (ex: `2026-A8K3F2`) |
| RF028 | Envio do protocolo via WhatsApp imediatamente após confirmação do pagamento |
| RF029 | Tela pública "Recuperar Documento" sem login |
| RF030 | Código numérico de 6 dígitos, validade de 10 minutos, enviado por WhatsApp |
| RF031 | Inserção do código libera novo download |
| RF032 | Limite de 5 tentativas por protocolo em janela de 1 hora |
| RF033 | PDFs disponíveis por 6 meses |
| RF034 | Após 6 meses, PDF removido; metadados de auditoria permanecem |
| RF035 | Alerta 7 dias antes da expiração via WhatsApp |

## 4.5 IA como Apoio Transversal

| ID | Requisito |
|----|-----------|
| RF036 | IA na triagem, com pontuação de aderência |
| RF037 | IA na geração, preenchendo templates personalizados |
| RF038 | IA no chat de dúvidas, em qualquer etapa |
| RF039 | **Guardrails** impedindo aconselhamento jurídico personalizado |
| RF040 | Camada de abstração do provedor de IA (trocável entre OpenRouter/OpenAI/Anthropic) |
| RF041 | Registro de prompts e respostas com anonimização antes de persistência analítica |
| RF042 | Moderação de entrada e saída (anti-jailbreak, anti-prompt-injection, conteúdo abusivo) |

## 4.6 Painel Administrativo Interno

| ID | Requisito |
|----|-----------|
| RF043 | Login via Supabase Auth com **MFA obrigatório** para perfis administrativos |
| RF044 | Dashboard diário: consultas, conversões, faturamento, ticket médio, protocolos gerados |
| RF045 | Busca de protocolos por código, telefone hash ou intervalo de datas |
| RF046 | Detalhes de cada protocolo: histórico, pagamento, logs de envio WhatsApp |
| RF047 | Gestão de templates com versionamento, homologação e publicação controlada |
| RF048 | Auditoria completa de ações administrativas |
| RF049 | Reenvio manual de documento/protocolo via WhatsApp em caso de falha |
| RF050 | Reembolso parcial ou total com motivo registrado |

## 4.7 Sem Cadastro de Usuário Final

| ID | Requisito |
|----|-----------|
| RF051 | Não há área logada, perfil ou histórico para o cidadão |
| RF052 | Identificação via WhatsApp + protocolo |
| RF053 | Número de WhatsApp em **hash com salt**, mantendo apenas 4 últimos dígitos em claro |

## 4.8 Compliance e LGPD

| ID | Requisito |
|----|-----------|
| RF054 | Consentimento explícito antes do formulário, com opt-in granular |
| RF055 | Canal público de exclusão de dados, atendido em até 15 dias |
| RF056 | Disclaimer em todas as páginas — não presta serviço advocatício |
| RF057 | Disclaimer no rodapé de cada PDF gerado |
