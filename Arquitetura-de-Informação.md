# Arquitetura de Informação

## Mapa de Rotas (MVP)

```
/                                    Landing page
/consulta                            Início do formulário adaptativo
/consulta/[etapa]                    Cada passo do formulário
/resultado/[sessionId]               Tela de benefícios identificados
/documento/[beneficio]/dados         Coleta de dados pessoais
/documento/[beneficio]/revisao       Revisão e resumo antes do pagamento
/documento/[beneficio]/pagamento     Checkout
/documento/[beneficio]/sucesso       Tela de sucesso + download + protocolo
/recuperar                           Recuperação via protocolo
/recuperar/verificar                 Código de 6 dígitos
/faq                                 Perguntas frequentes
/sobre                               Sobre o produto
/precos                              Tabela pública de preços
/termos                              Termos de uso
/privacidade                         Política de privacidade
/lgpd                                Informações detalhadas LGPD + canal de direitos
/contato                             Formas de contato

/admin                               Login administrativo
/admin/dashboard                     KPIs diários
/admin/protocolos                    Busca e detalhe de protocolos
/admin/templates                     Gestão de templates (homolog/prod)
/admin/auditoria                     Logs de auditoria
```

## Hierarquia de Conteúdo da Landing

1. **Hero** — proposta de valor + CTA "Iniciar consulta gratuita"
2. **Como funciona** — 3 passos (Consulte → Gere → Protocole)
3. **Benefícios cobertos** — cards com ícones e descrição simples
4. **Prova social** — depoimentos em vídeo curto
5. **Segurança** — selos de LGPD, cadeado, Mercado Pago, CNPJ
6. **Preços** — tabela resumida com link para `/precos`
7. **FAQ** — perguntas mais comuns em accordion
8. **Rodapé institucional** — links legais, disclaimer OAB

## Stepper do Formulário de Consulta

Etapas variáveis (adaptativas) mas sempre convergem em:

1. Consentimento LGPD
2. Dados sociodemográficos básicos
3. Situação ocupacional
4. Perguntas específicas por caminho (saúde, família, contribuição)
5. Resultado

Em mobile, Stepper **compacto** ("Etapa 3 de 7"). Em desktop, Stepper horizontal completo.

## Arquitetura Navegacional

- **Sem menu principal persistente** no fluxo de conversão — apenas logo (volta à home), link "Recuperar" e chat flutuante.
- **Header minimalista** no checkout para reduzir abandono.
- **Rodapé completo** apenas em páginas institucionais.
- **BackButton sempre visível** em fluxos multi-etapa.
