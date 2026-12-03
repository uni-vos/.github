---
name: arquitetura-soberana
description: Avalie propostas e alterações de arquitetura quanto à stack oficial, soberania tecnológica, custo operacional, portabilidade e modularidade do monorepo.
---

# Arquitetura Soberana

Use esta skill ao propor, implementar ou revisar mudanças de arquitetura, dependências, serviços externos, infraestrutura ou organização de módulos. Consulte também o `AGENTS.md`; ele é a fonte normativa quando houver dúvida.

## Critérios de validação

- Preserve a stack TypeScript ponta a ponta e a organização do monorepo: `pnpm workspaces` e Turborepo; `apps/api`, `apps/mobile` e `packages/shared`.
- No backend, prefira Node.js LTS, TypeScript com `strict: true`, Fastify, PostgreSQL/PostGIS, Drizzle e Valkey.
- No mobile, use React Native com Expo, MapLibre e tiles baseados em OpenStreetMap. Não introduza Google Maps SDK pago por carregamento.
- Para roteamento e geocodificação, prefira OSRM ou Valhalla auto-hospedados.
- Não introduza dependência de APIs proprietárias caras — incluindo Google Maps Platform ou Firebase Realtime Database — quando houver alternativa aberta e auto-hospedável adequada.
- Mantenha a infraestrutura executável em contêineres Docker/OCI e portável entre provedores sem reescrita.
- Mantenha o custo de nuvem no mínimo possível. Para nova dependência ou serviço de infraestrutura, exija estimativa de impacto financeiro por mil transações na descrição do PR.
- Separe no núcleo identidade, pagamentos/split (Pix), geolocalização, notificações e auditoria financeira dos módulos de domínio.
- Preserve a evolução em fases: mobilidade urbana; logística e delivery; serviços gerais e federação entre instâncias.

## Como revisar

1. Identifique os componentes, dependências e serviços adicionados ou alterados.
2. Compare cada escolha com os critérios acima e procure alternativas abertas, auto-hospedáveis e de menor custo.
3. Verifique se a mudança preserva portabilidade, separação de responsabilidades e a evolução modular em fases.
4. No PR, sinalize desvios, dependências proprietárias e custos sem estimativa; não trate uma estimativa ausente como custo zero.
5. Se o contexto não permitir confirmar um critério, registre-o como não verificado em vez de presumir conformidade.

## Resultado esperado

Apresente os critérios verificados, os desvios encontrados e os itens não verificáveis. Para cada desvio, indique os arquivos ou componentes afetados e a alternativa ou justificativa necessária.
