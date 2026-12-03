---
name: seguranca-e-lgpd
description: Revise alterações de segurança, antifraude e dados pessoais quanto à minimização, proteção mútua, devido processo, audit log e portabilidade de reputação.
---

# Segurança e LGPD

Use esta skill ao alterar ou revisar tratamento de dados pessoais, geolocalização, identidade, antifraude, avaliações, reputação, segurança ou estados de conta. Consulte também o `AGENTS.md`; ele é a fonte normativa quando houver dúvida.

## Critérios de validação

- Colete e retenha somente dados estritamente necessários à execução do serviço.
- Anonimize ou descarte histórico granular de geolocalização após o prazo operacional ou legal necessário.
- Verifique que medidas de segurança e antifraude protegem trabalhadores, passageiros, clientes e estabelecimentos.
- Não permita encerramento permanente de conta exclusivamente automatizado. Sinalizações e bloqueios preventivos temporários só podem ser usados por curtíssimo prazo em casos críticos de segurança física ou financeira; encerramento definitivo exige revisão humana.
- Registre de forma imutável toda ação administrativa, suspensão ou alteração de status da conta, com motivo explícito, evidência vinculada, timestamp e identificador da regra ou responsável.
- Estruture avaliações e histórico profissional de modo desacoplado e exportável em formato aberto (JSON assinado), sob controle do trabalhador.
- Valide entradas de API e eventos WebSocket com schemas Zod definidos em `packages/shared`.
- Preserve `strict: true` no TypeScript. Não use `any` sem justificativa explícita em comentário.

## Como revisar

1. Identifique dados coletados, finalidade, persistência, compartilhamentos e prazo de retenção afetados pela mudança.
2. Verifique que a coleta é necessária, que a geolocalização tem tratamento de retenção adequado e que entradas de fronteira são validadas.
3. Trace fluxos de detecção, bloqueio, suspensão e encerramento de conta; confirme revisão humana antes de encerramento permanente.
4. Confirme que eventos administrativos têm registro imutável com todos os campos exigidos e que os dados de reputação podem ser exportados.
5. Não infira conformidade legal apenas com base no código: identifique questões que dependam de validação jurídica ou de contexto operacional.

## Resultado esperado

Liste os fluxos e dados examinados, os controles encontrados, os riscos ou lacunas confirmados e os pontos que dependem de validação externa. Não declare dados seguros ou conformes sem evidência no código ou na documentação.
