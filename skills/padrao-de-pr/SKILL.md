---
name: padrao-de-pr
description: Prepare ou revise Pull Requests conforme o fluxo do projeto, cobrindo descrição, testes, impacto de custos, issue relacionada e critérios técnicos aplicáveis.
---

# Padrão de PR

Use esta skill ao preparar, revisar ou finalizar um Pull Request. Consulte o `AGENTS.md` e o `CONTRIBUTING.md`; eles são as fontes normativas quando houver dúvida.

## Critérios de validação

- Use uma branch descritiva baseada em `main`, com prefixo adequado: `feat/`, `fix/`, `docs/` ou `sec/`.
- Mantenha commits pequenos, claros e objetivos.
- Descreva no PR o que foi alterado e por quê.
- Inclua referência à issue relacionada (por exemplo, `Closes #12`) quando aplicável.
- Documente o impacto financeiro estimado por mil transações ao propor nova dependência ou serviço de infraestrutura.
- Garanta que os testes automatizados relevantes passam e adicione testes para regras críticas alteradas, incluindo cálculos, repasses e validações de segurança.
- Antes de concluir, aplique as skills pertinentes de arquitetura soberana, auditabilidade de repasse e segurança/LGPD; nem toda mudança exige todos os três domínios.
- Não afirme que testes, estimativas ou verificações passaram se não foram executados ou apresentados.

## Como revisar

1. Compare o escopo do PR com a issue e com a descrição de objetivo e motivação.
2. Verifique branch, commits, testes e referência à issue conforme os critérios acima.
3. Para novas dependências ou infraestrutura, procure a estimativa de custo por mil transações.
4. Determine quais regras técnicas são aplicáveis e confira evidência de conformidade nos arquivos e testes.
5. Separe bloqueadores, melhorias recomendadas e itens não verificados; não aprove como verificado algo sem evidência.

## Resultado esperado

Forneça um resumo do escopo, os critérios atendidos, os bloqueadores e os itens não verificados. Aponte os arquivos e testes relevantes e sugira ações concretas para resolver cada bloqueador.
