# Fluxos de Usuário

## 1. Descoberta e Consulta

O cidadão acessa a landing page após indicação ou anúncio. A landing apresenta proposta de valor, depoimentos e botão **Iniciar Consulta Gratuita**.

1. Cidadão aceita o termo de consentimento LGPD.
2. Inicia formulário adaptativo — perguntas começam em dados sociodemográficos básicos (idade, gênero, situação ocupacional) e evoluem conforme o caminho mais provável de elegibilidade.
3. Ao final, tela de resultado apresenta os benefícios identificados, com explicação em linguagem simples e botões para gerar cada documento.
4. Chat lateral com a IA está disponível em qualquer etapa para dúvidas.

## 2. Pagamento e Geração

A partir da tela de resultado:

1. Cidadão escolhe um benefício e clica em **Gerar Documento**.
2. Sistema apresenta formulário objetivo dos dados pessoais necessários (nome completo, CPF, RG, endereço, dados específicos do benefício como CID, data de afastamento, dependentes).
3. Cidadão revisa resumo e preço, escolhe forma de pagamento e finaliza.
4. **PIX:** QR code + código copia-e-cola; sistema escuta webhook do gateway.
5. **Confirmado o pagamento:** cidadão vai para tela de sucesso onde, em até 30 segundos, surge botão de download do PDF + protocolo.
6. Em paralelo, a mesma informação é enviada via **WhatsApp**.

## 3. Recuperação

O cidadão acessa a página **Recuperar Documento** (link visível no rodapé e na mensagem de WhatsApp):

1. Insere o protocolo.
2. Recebe código de 6 dígitos no WhatsApp.
3. Insere o código na tela.
4. Sistema valida e oferece download.
5. Se documento expirado: sistema explica política de retenção e oferece gerar novamente (nova cobrança).

## 4. Tira-Dúvidas com IA

Em qualquer etapa, um botão flutuante no canto inferior direito aciona o widget de chat:

- Contexto da etapa atual é enviado ao prompt do sistema.
- Chat indica claramente que é assistente virtual, não substitui advogado, e dúvidas complexas devem ir a profissional.
- Cada conversa é vinculada à sessão anônima do usuário.

## Princípios Transversais

- **Progresso sempre visível** (stepper compacto em mobile).
- **Salvar e retomar** — link de continuação enviado via WhatsApp.
- **Voltar persistente** em todo fluxo multi-etapa.
- **Uma ação primária por tela**.
- **Preço antes do clique** — zero pegadinha.
