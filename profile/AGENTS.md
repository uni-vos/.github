# AGENTS.md — Diretrizes de Engenharia, Stack Técnica e Auditabilidade

Este arquivo define as instruções obrigatórias para **agentes de IA** (GitHub Copilot, Cursor, Claude Code, etc.) e **desenvolvedores colaboradores** que atuam nos repositórios desta organização.

O objetivo deste projeto é construir uma infraestrutura pública digital e *open source* (sob licença **GNU AGPLv3**) capaz de substituir monopólios de uberização no Brasil, cobrando estritamente os custos operacionais de infraestrutura e sustentação, com **zero margem de lucro** e **contas 100% abertas e auditáveis**.

---

## 1. Stack Tecnológica Oficial (100% TypeScript Ponta a Ponta)

Para maximizar a atração de desenvolvedores voluntários, compartilhar validações/fórmulas entre servidor e cliente e manter os custos de infraestrutura no mínimo possível, adotamos a seguinte stack oficial:

### 1.1. Organização do Monorepo
* **Gerenciador de Pacotes & Build:** `pnpm workspaces` + `Turborepo`
* **Estrutura Base:**
  * `apps/api`: Backend em TypeScript.
  * `apps/mobile`: Aplicativo único em React Native com alternância de modo (**Modo Passageiro** / **Modo Motorista** na Fase 1, expandindo para Entregador/Estabelecimento na Fase 2).
  * `packages/shared`: Tipos TypeScript, schemas de validação (**Zod**) e funções puras e auditáveis de cálculo de tarifas, repasses e rateio de custos.

### 1.2. Backend (`apps/api`)
* **Runtime & Linguagem:** Node.js (LTS) + TypeScript (`strict: true`).
* **Framework HTTP:** **Fastify** (escolhido pelo baixo consumo de RAM/CPU em VPS enxutas e validação nativa de schemas).
* **Tempo Real:** WebSockets nativos (`@fastify/websocket`) ou `Socket.io` para telemetria de GPS e despacho de corridas.
* **Banco de Dados Principal:** **PostgreSQL + PostGIS** (consultas geoespaciais nativas sem depender de APIs externas).
* **Acesso a Dados:** **Drizzle ORM** (leve, transparente e próximo ao SQL puro para facilitar auditorias).
* **Cache & Mensageria Efêmera:** **Valkey** (fork *open source* do Redis) para localização em tempo real e filas de pareamento (*matching*).

### 1.3. Aplicativo Mobile (`apps/mobile`)
* **Framework:** **React Native + Expo** (TypeScript).
* **Mapas no Cliente:** **MapLibre (`@maplibre/maplibre-react-native`)** + tiles baseados em **OpenStreetMap** (proibido usar Google Maps SDK pago por carregamento).
* **Geolocalização & Notificações:** `expo-location` (com suporte a rastreamento em segundo plano para motoristas/entregadores) e `expo-notifications`.
* **Roteamento & Geocodificação:** **OSRM** ou **Valhalla** auto-hospedados via contêineres Docker.

---

## 2. Princípios Arquiteturais Inegociáveis

Ao propor código, criar novos módulos ou revisar *Pull Requests*, siga rigorosamente estas 5 regras:

### 2.1. Baixo Custo de Nuvem e Zero *Vendor Lock-in*
* **Proibição de APIs proprietárias caras:** Nenhuma funcionalidade pode depender de serviços com cobrança abusiva por requisição (ex.: Google Maps Platform, Firebase Realtime Database) quando houver alternativa aberta auto-hospedável.
* **Portabilidade:** Toda a infraestrutura deve rodar via contêineres padrão (**Docker / OCI**), permitindo implantação em qualquer VPS ou provedor sem reescrever código.

### 2.2. Transparência Algorítmica (Fim da "Caixa-Preta")
* **Determinismo e legibilidade:** Toda função responsável por calcular preços, rateio de custos operacionais, repasses aos trabalhadores ou fila de pareamento (*matching*) deve residir em `packages/shared`, ser **pura, determinística e amplamente documentada**.
* **Auditabilidade universal:** Qualquer cidadão, trabalhador, coletivo ou auditor independente deve conseguir inspecionar o código de cálculo financeiro e verificar exatamente para onde vai cada centavo da transação.
* **Proibição de vieses ocultos:** É estritamente proibido implementar penalidades silenciosas (*shadowban*), redução oculta de oferta de corridas/entregas ou priorização arbitrária sem critério público.

### 2.3. Devido Processo Contra Bloqueios Unilaterais
* **Nenhum banimento automático permanente:** Algoritmos antifraude podem sinalizar anomalias ou aplicar bloqueios preventivos temporários de curtíssima duração em casos críticos de segurança física/financeira, mas **jamais** podem encerrar uma conta definitivamente sem revisão humana.
* **Registro imutável (*Audit Log*):** Toda ação administrativa, suspensão ou alteração de status de conta deve gerar um registro imutável contendo: motivo explícito, evidência vinculada, timestamp e identificador da regra/responsável.

### 2.4. Segurança, Antifraude e Soberania de Dados (LGPD)
* **Minimização de dados:** Colete apenas os dados estritamente necessários para a execução do serviço. Histórico granular de geolocalização deve ser anonimizado ou descartado após o prazo operacional/legal necessário.
* **Proteção mútua:** Módulos de antifraude e segurança (validação de identidade, detecção de *GPS spoofing*, verificação de integridade) devem proteger tanto os trabalhadores quanto os passageiros, clientes e estabelecimentos.
* **Portabilidade de reputação:** Estruture modelos de dados de avaliações e histórico profissional de forma desacoplada e exportável em formatos abertos (JSON assinado), permitindo que o trabalhador detenha o controle sobre sua própria reputação.

### 2.5. Modularidade em Fases (Superapp)
* O núcleo do sistema (*core*) deve separar claramente identidade, pagamentos/split (Pix), geolocalização, notificações e auditoria financeira dos módulos de domínio:
  * **Fase 1:** Mobilidade Urbana (Motoristas e Passageiros).
  * **Fase 2:** Logística e Delivery (Entregadores e Estabelecimentos).
  * **Fase 3:** Serviços Gerais e Federação entre instâncias locais.

---

## 3. Padrões de Código TypeScript, Testes e Revisão

* **Tipagem Estrita:** `strict: true` obrigatório no `tsconfig.json`. É proibido o uso de `any` sem justificativa explícita em comentário.
* **Precisão Financeira:** Nunca utilize `number` em ponto flutuante para representar valores monetários. Utilize sempre **inteiros em centavos** (`number` inteiro / `bigint`) com arredondamento determinístico documentado.
* **Validação de Fronteira:** Toda entrada de API e evento de WebSocket deve ser validada com schemas **Zod** definidos em `packages/shared`.
* **Cobertura Obrigatória em Regras Críticas:** Nenhuma alteração em módulos de **cálculo de tarifa, split de pagamento, prestação de contas, matching ou bloqueio de usuários** pode ser aceita sem testes unitários (Vitest) cobrindo casos de borda.
* **Observabilidade de Custos:** Sempre que uma nova dependência ou serviço de infraestrutura for proposto, documente no *Pull Request* o impacto financeiro estimado por mil transações.

---

## 4. Checklist Obrigatório para Agentes de IA antes de Gerar Código

Antes de concluir qualquer tarefa neste repositório, o agente de IA deve validar:

1. [ ] O código usa a stack oficial TypeScript (`Fastify`, `Drizzle`, `PostGIS`, `Expo`, `MapLibre`, `Zod`) sem introduzir APIs pagas proprietárias?
2. [ ] O custo de execução em nuvem foi mantido no mínimo possível?
3. [ ] Os cálculos financeiros operam estritamente em centavos inteiros e residem em `packages/shared` com regras transparentes?
4. [ ] Há proteção contra banimento automatizado sem direito de defesa e registro em *audit log*?
5. [ ] Os dados pessoais e de geolocalização respeitam a minimização exigida pela LGPD?
6. [ ] Foram incluídos testes automatizados (Vitest) para todas as regras de negócio alteradas?