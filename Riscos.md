# Riscos e Mitigações

| Risco | Categoria | Probabilidade | Impacto | Mitigação |
|-------|-----------|:-------------:|:-------:|-----------|
| Notificação da OAB por suposta prática de advocacia | Regulatório | Média | Alto | Escopo limitado a requerimentos administrativos; revisão jurídica de templates; disclaimer agressivo; parecer formal de advogado |
| Baixa acuracidade da IA na classificação | Produto | Média | Alto | Avaliação contínua com conjunto de teste anotado; humanos no loop em baixa confiança; mecanismo de feedback; rollback de prompts versionados |
| Fraude em pagamento | Segurança | Média | Médio | 3DS para cartão; validação HMAC de webhook; alertas de comportamento anômalo; integração futura com antifraude (Konduto) |
| Custo de IA escalando além do previsto | Financeiro | Média | Médio | Monitoramento por transação; abstração para trocar provedor; cache de respostas frequentes; limites por sessão; fallback para modelos baratos |
| Mudanças na legislação previdenciária | Regulatório | Alta | Médio | Monitoramento legislativo trimestral; contrato com escritório especializado para alertas; versionamento de templates com data de validade |
| Indisponibilidade da EvolutionAPI ou banimento do número WhatsApp | Operacional | Média | Alto | Múltiplos números em rotação; fallback SMS (Twilio/TotalVoice); e-mail como backup quando capturado |
| Vazamento de dados pessoais | Segurança | Baixa | Crítico | Criptografia em repouso e trânsito; minimização de dados; segregação de ambientes; pentest anual; plano de resposta; seguro cibernético |
| Concorrente bem capitalizado entrar na vertical | Mercado | Média | Médio | Velocidade de execução; foco em UX simples; construção de marca; parcerias com associações; expansão para verticais adjacentes |
| Baixa adesão por desconfiança do público | Mercado | Média | Alto | Investimento em prova social (vídeos); parcerias com influenciadores locais e ONGs; garantia de devolução em 7 dias; atendimento humano via WhatsApp |
| Recusa do INSS em aceitar documento gerado | Operacional | Baixa | Alto | Validação prévia com servidores aposentados consultores; conformidade estrita com formulários oficiais; monitoramento de feedback |
| Violação de direitos autorais de formulários oficiais | Regulatório | Baixa | Médio | Uso apenas de modelos públicos do INSS ou próprios baseados em normas; menção à fonte quando aplicável |
| Sobrecarga em picos (campanha viral) | Técnico | Média | Médio | Arquitetura serverless escalável; fila para geração de PDF; cache em CDN; plano de contingência com aumento manual de cotas |

## Riscos de Frontend Específicos

| Risco | Mitigação |
|-------|-----------|
| Lighthouse Performance abaixo de 90 | Orçamento de performance por página; monitoramento em PR via Lighthouse CI; budget de JS < 200 KB no first load |
| Acessibilidade WCAG 2.1 AA quebrada em release | axe-core no CI; revisão manual em fluxos críticos; checklist de acessibilidade por PR |
| Abandono alto no checkout | A/B tests no layout; variante `checkout` do Header; TrustBar proeminente; preço sempre visível |
| Falha de renderização do PDF no cliente | PDF sempre gerado no servidor; fallback de re-download via protocolo |
| Dados sensíveis em analytics (PostHog) | Revisão do schema de eventos; nunca incluir CPF/telefone/nome; uso de `identify` com session_id anônimo |
