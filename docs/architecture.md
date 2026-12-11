# Arquitetura — Elvis-Shop (v1)

## Visão Geral
O sistema segue arquitetura **MVC** em abordagem **API First**, com **Node.js (JavaScript)**, **React** e **PostgreSQL** em ambiente containerizado.

## Camadas MVC
- **Model:** Entidades e regras do domínio de compras (sessões, lista fixa de mercados, itens solicitados, até 10 candidatos por item, seleções, trocas/remoções, estados do fluxo e *guardrail* de parada na tela de pagamento), persistidos no PostgreSQL via *migrations*.
- **View:**
  - *Front-end (React):* Chat próprio com texto e voz, exibição de até 10 opções por item, seleção múltipla, troca/remoção de itens e aviso na tela de pagamento.
  - *Back-end (API):* Formatação e serialização padronizada das respostas JSON da API.
- **Controller:** Recebe requisições da API, valida entradas (incluindo transcrições de voz), coordena Models e serviços de busca/carrinho/voz e devolve respostas à View.

## Fluxo de Execução
1. Usuário envia lista genérica por texto ou voz no chat próprio.
2. Controller e serviços consultam o supermercado da lista fixa e buscam até 10 produtos por item ordenados por mais vendidos.
3. View exibe as opções na tela; usuário seleciona 1 ou mais por item, troca ou remove itens.
4. Controller aciona a montagem do carrinho no site do supermercado e avança **apenas até a tela de pagamento**, parando o fluxo automático ali.
