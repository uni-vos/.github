---
name: auditabilidade-de-repasse
description: Valide transparência, determinismo, precisão em centavos e cobertura de testes em cálculos de tarifas, repasses, rateio, matching e prestação de contas.
---

# Auditabilidade de Repasse

Use esta skill ao alterar ou revisar regras de tarifas, repasses, split de pagamento, rateio de custos, matching ou prestação de contas. Consulte também o `AGENTS.md`; ele é a fonte normativa quando houver dúvida.

## Critérios de validação

- Mantenha em `packages/shared` toda função de cálculo financeiro ou de matching; ela deve ser pura, determinística e amplamente documentada.
- Represente dinheiro somente em centavos inteiros (`number` inteiro ou `bigint`), nunca em ponto flutuante.
- Documente o método de arredondamento e garanta que ele seja determinístico.
- Torne possível explicar e verificar o destino de cada centavo de uma transação. Não esconda taxas, descontos, prioridades ou critérios que afetem o resultado.
- Não implemente penalidades silenciosas, shadowban, redução oculta de oferta ou priorização arbitrária sem critério público.
- Inclua testes unitários Vitest para alterações em cálculo de tarifa, split, prestação de contas, matching e bloqueio de usuários; cubra casos de borda relevantes.

## Como revisar

1. Localize a regra alterada e confirme que o cálculo está em `packages/shared`, sem efeitos colaterais ou dependência de estado implícito.
2. Rastreie os valores de entrada até a distribuição final e confirme a unidade (centavos inteiros) em cada etapa.
3. Verifique que arredondamentos, taxas, rateios e critérios de matching estão explícitos e documentados.
4. Examine os testes para casos de borda e resultados reproduzíveis; não aceite ausência de teste para regra crítica.
5. Registre qualquer cálculo que não possa ser explicado ou reconciliado centavo a centavo como bloqueador de revisão.

## Resultado esperado

Informe a regra e os arquivos afetados, a unidade monetária e o arredondamento observados, a cobertura de testes relevante e quaisquer diferenças ou critérios opacos. Separe achados confirmados de itens não verificados.
