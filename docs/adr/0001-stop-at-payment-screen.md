# ADR 0001: Parar na Tela de Pagamento na v1

## Contexto
O Elvis-Shop automatiza a busca de até 10 produtos por mais vendidos, a seleção/ajuste via chat (texto e voz) e a montagem do carrinho em um supermercado de uma lista fixa.

## Decisão
O sistema avança **apenas até a tela de pagamento** e para, deixando a conclusão do pagamento exclusivamente para o usuário.

## Consequências
- **Positivas:** Elimina risco de cobrança automática indevida durante o desenvolvimento e uso inicial.
- **Negativas:** O usuário ainda precisa concluir manualmente a etapa final de pagamento no site.
