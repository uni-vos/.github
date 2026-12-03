# Guia de Contribuição (`CONTRIBUTING.md`)

Que bom ter você aqui! Este projeto é construído de forma aberta, colaborativa e sem fins lucrativos para devolver o valor do trabalho a quem realmente produz. **Não pedimos nem aceitamos doações em dinheiro** — toda contribuição ocorre por meio de tempo, conhecimento, código, design, organização e divulgação.

Antes de propor qualquer alteração, leia o nosso [Manifesto Tecnológico Contra a Precarização de Brasileiros](./manifesto_contra_uberizacao.pdf) para alinhar-se aos princípios fundamentais do movimento.

---

## 1. Como Você Pode Contribuir

Você não precisa saber programar para fortalecer esta iniciativa. Escolha a frente que mais combina com você:

### A. Código, Arquitetura e Segurança (Devs, DevOps, InfoSec, QA)
* **Revisão e Evolução do MVP:** Desenvolvimento modular começando pela **Fase 1 (Mobilidade / Motoristas)**.
* **Decisões de Arquitetura (ADRs):** Propostas técnicas priorizando baixo custo de nuvem, ferramentas livres e zero *vendor lock-in*.
* **Segurança e Antifraude:** Implementação de protocolos abertos para validação de identidade, proteção contra *spoofing* de GPS, prevenção a fraudes e auditoria de logs.
* **Testes e Auditabilidade:** Escrita de testes unitários e de integração legíveis, garantindo que qualquer pessoa ou auditoria externa consiga verificar a matemática exata dos repasses e das taxas operacionais.

### B. Jurídico, Contábil e Econômico (Especialistas Voluntários)
* **Modelagem Institucional:** Apoio na estruturação da futura ONG ou associação sem fins lucrativos.
* **Blindagem Legal e LGPD:** Revisão de termos de uso, política de privacidade (minimização de dados), conformidade regulatória e mediação justa de conflitos (fim dos bloqueios automatizados sem direito de defesa).
* **Modelo de Custeio:** Criação e validação de planilhas e regras contábeis transparentes para o rateio estrito dos custos de infraestrutura.

### C. Design, UX/UI e Comunicação Visual
* **Identidade Visual Aberta:** Logotipos em SVG, paleta de cores, tipografia e kits gráficos para redes sociais.
* **Experiência do Usuário (UX/UI):** Protótipos de interfaces simples, acessíveis e de baixo consumo de dados móveis para motoristas, entregadores, comércios e passageiros.

### D. Articulação Local e Divulgação
* **Conexão com a Ponta:** Diálogo com motoristas, entregadores, cooperativas e estabelecimentos locais para validar necessidades reais antes e durante o lançamento do MVP.
* **Amplificação:** Compartilhamento do manifesto e mobilização de comunicadores e influenciadores assim que a Fase 1 estiver funcional e auditada.

---

## 2. Regras Inegociáveis para Contribuições Técnicas

Todo código submetido aos repositórios da organização deve respeitar os seguintes critérios:

1. **Zero Caixa-Preta:** Algoritmos de pareamento (*matching*), cálculo de tarifas, repasses e taxas operacionais devem ser transparentes, determinísticos e documentados.
2. **Baixo Custo Operacional:** Evite dependências de APIs proprietárias caras que inviabilizem a manutenção da plataforma com taxa mínima. Dê preferência a padrões abertos (ex.: OpenStreetMap, PostGIS, protocolos abertos).
3. **Sem Banimento Silencioso:** Nenhuma funcionalidade pode aplicar bloqueios ou penalidades permanentes de forma puramente automatizada sem registro auditável e fluxo de contestação humana.
4. **Uso de Skills de IA:** Se você utiliza assistentes de IA (Copilot, Cursor, Claude Code, etc.), certifique-se de que o agente leu o arquivo `AGENTS.md` e as regras em `.github/skills/` antes de gerar código. As skills cobrem [arquitetura soberana](../skills/arquitetura-soberana/SKILL.md), [auditabilidade de repasse](../skills/auditabilidade-de-repasse/SKILL.md), [segurança e LGPD](../skills/seguranca-e-lgpd/SKILL.md) e [padrão de PR](../skills/padrao-de-pr/SKILL.md).

---

## 3. Fluxo de Trabalho (GitHub Flow)

### Para Propor Ideias, Dúvidas ou Melhorias no Manifesto
1. Verifique na aba **[Issues](../../issues)** se já existe uma discussão aberta sobre o tema.
2. Caso não exista, abra uma nova *Issue* escolhendo a categoria adequada (`[DOC]`, `[ADR]`, `[LEGAL]`, `[FIN]`, `[DESIGN]` ou `[FEAT]`).
3. Para sugerir alterações diretas no texto do manifesto, edite o arquivo `manifesto_contra_uberizacao.tex` via *Pull Request*.

### Para Enviar Código (`Pull Requests`)
1. Faça um **Fork** do repositório e crie uma branch descritiva a partir da `main`:
   * `feat/nome-da-funcionalidade`
   * `fix/descricao-do-bug`
   * `docs/ajuste-documentacao`
   * `sec/melhoria-antifraude`
2. Mantenha os *commits* pequenos, claros e objetivos.
3. Garanta que todos os testes automatizados estão passando e inclua novos testes para regras de negócio críticas (cálculo de valores, repasses, validações de segurança).
4. Abra o **Pull Request** descrevendo:
   * **O que** foi alterado e **por quê**;
   * **Impacto nos custos de infraestrutura** (se adicionar algum serviço externo ou banco de dados);
   * Referência à *Issue* relacionada (ex.: `Closes #12`).

---

## 4. Código de Conduta e Convivência

Este é um espaço de construção coletiva voltado à dignidade do trabalho. Não toleramos assédio, discriminação, ataques pessoais, autopromoção comercial disfarçada ou tentativas de capturar o projeto para interesses privados. Críticas técnicas e políticas são bem-vindas desde que sejam construtivas e focadas nas ideias e no código.

---

## 5. Licenciamento

Ao enviar uma contribuição (código, documentação ou arte) para este projeto, você concorda que ela será distribuída sob os mesmos termos de licença do repositório:

* **Código-fonte e serviços de rede:** [GNU Affero General Public License v3.0 (AGPL-3.0)](https://www.gnu.org/licenses/agpl-3.0.html) — garantindo que qualquer modificação ou implantação online permaneça 100% aberta e auditável.
* **SDKs de integração (quando aplicável):** Apache 2.0 ou MIT.
* **Documentação, Manifesto e Artes:** Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0).
