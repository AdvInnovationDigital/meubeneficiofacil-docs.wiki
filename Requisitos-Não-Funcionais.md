# Requisitos Não Funcionais

| ID | Categoria | Requisito |
|----|-----------|-----------|
| RNF001 | Mobile-first | Experiência projetada primeiro para 360 px de largura, com expansão progressiva |
| RNF002 | Performance | FCP < 1,5 s em 4G simulada (Lighthouse) |
| RNF003 | Performance | Lighthouse Mobile > 90 em Performance, Acessibilidade, Best Practices e SEO |
| RNF004 | Performance | Geração de documento < 30 s no P95 (do pagamento confirmado ao PDF disponível) |
| RNF005 | Acessibilidade | WCAG 2.1 AA com testes automatizados (axe-core) e revisão manual em fluxos críticos |
| RNF006 | Acessibilidade | Navegação por teclado e leitores de tela em todos os fluxos críticos |
| RNF007 | Acessibilidade | Alt em imagens, contraste mínimo 4.5:1, tamanhos de toque ≥ 44×44 px |
| RNF008 | LGPD | Política de privacidade clara, em linguagem acessível, indicando bases legais |
| RNF009 | LGPD | Direito ao esquecimento automatizado com prazo de execução definido |
| RNF010 | LGPD | Retenção de PDF por 6 meses; PII por até 5 anos (fiscal); descarte após |
| RNF011 | Segurança | Criptografia em repouso (AES-256) e em trânsito (TLS 1.3) |
| RNF012 | Segurança | Rate limiting: 60 req/min por IP em consulta; 10 req/min em pagamento |
| RNF013 | Segurança | 3DS para cartão + validação HMAC de webhook do gateway |
| RNF014 | Segurança | Validação rigorosa de entrada no servidor com Zod ou similar |
| RNF015 | Segurança | Proteção anti-abuso de IA: limite de tokens, detecção de prompts maliciosos, bloqueio progressivo |
| RNF016 | Disponibilidade | SLA 99,5% mensal no MVP; janela de manutenção avisada com 48h de antecedência |
| RNF017 | Escalabilidade | API Routes stateless; escala horizontal via Vercel; fila de jobs para PDF |
| RNF018 | Custo de IA | Uso prioritário de modelos gratuitos (Llama 3.3, Gemini Flash, DeepSeek); monitoramento por transação |
| RNF019 | Idioma | Interface 100% pt-BR com revisão para ensino fundamental completo |
| RNF020 | Observabilidade | Sentry (erros) + PostHog (analytics) + logs estruturados |
| RNF021 | Manutenibilidade | Cobertura mínima de testes: 70% backend, 50% frontend no MVP |
| RNF022 | Manutenibilidade | Templates versionados com rollback e histórico auditável |
| RNF023 | Compliance | Conformidade com normas do INSS para formato de requerimentos |
