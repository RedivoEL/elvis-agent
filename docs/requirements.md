# Especificação de Requisitos — Elvis-Shop (v1)

## 1. Objetivo
Permitir que o usuário envie uma lista genérica de compras de supermercado por texto ou voz em um chat próprio, visualize até 10 opções relacionadas por item ordenadas por mais vendidos em um mercado de uma lista fixa, selecione/ajuste itens e tenha o carrinho montado no site do supermercado até a **tela de pagamento** — onde o sistema para para conclusão manual do usuário.

## 2. Requisitos Funcionais
- **RF-01 — Chat próprio com texto e voz:** Suportar entrada por texto e por voz desde a primeira entrega funcional, transcrevendo a fala para o fluxo do chat.
- **RF-02 — Saída no chat:** Exibir na tela até 10 produtos relacionados por item para seleção e ajustes visuais, com apoio de resposta em voz quando configurado/ativado sem substituir a visualização das opções na tela.
- **RF-03 — Mercado de lista fixa:** Operar sobre uma lista fixa de supermercados/região nesta primeira versão (sem comparador de preços entre supermercados).
- **RF-04 — Busca por mais vendidos:** Para cada item genérico informado (ex.: "arroz", "feijão"), buscar no site do supermercado até 10 produtos relacionados ordenados por mais vendidos.
- **RF-05 — Seleção e ajustes:** Permitir escolher 1 ou mais opções por item, trocar um item ou remover itens antes de montar o carrinho.
- **RF-06 — Carrinho e parada na tela de pagamento:** Montar o carrinho no site do supermercado com a seleção confirmada e avançar **apenas até a tela de pagamento**, parando nesse ponto.

## 3. Fora de Escopo (v1)
- Comparação de preços ou carrinhos entre múltiplos supermercados.
- Pagamento automático ou finalização de compra sem o usuário assumir na tela de pagamento.
- Outros subagentes além do Elvis-Shop.
- Canais externos fora do chat próprio.

## 4. Pontos em Aberto (A Definir)
- Critério exato de escolha do supermercado dentro da lista fixa (padrão, seleção inicial ou por sessão).
- Tratamento de itens sem retorno, fora de estoque ou falhas de transcrição/navegação.
- Detalhes operacionais de sessão, autenticação na loja e entrega/retirada.
