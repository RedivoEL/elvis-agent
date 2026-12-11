# Elvis-Shop — Regras do Repositório

## Visão Geral
Primeira entrega do ecossistema Elvis, focada exclusivamente em compras de supermercado via chat próprio com entrada por **texto e voz desde a v1**.
- **Arquitetura:** MVC em abordagem API First.
- **Stack principal:** JavaScript, Node.js, React, PostgreSQL, Docker e VS Code.
- **Fluxo central:**
  1. Recebe itens genéricos (ex.: arroz, feijão) por texto ou voz no chat próprio.
  2. Trabalha com lista fixa de mercados/região (sem comparador de preços entre mercados na v1).
  3. Busca até 10 produtos relacionados por item, ordenados por mais vendidos, exibe na tela e aguarda seleção.
  4. Permite escolher 1 ou mais opções por item, trocar ou remover itens via chat.
  5. Monta o carrinho no site do supermercado e avança **apenas até a tela de pagamento**, parando ali para o usuário concluir.

## Organização MVC e Responsabilidades
- **Model:** Regras de domínio da compra, estados da sessão, validações de fluxo e persistência no PostgreSQL via *migrations*.
- **View:** Interface React (chat de texto e voz, até 10 opções por item, seleção/troca/remoção, parada na tela de pagamento) e formatação/serialização de respostas na API.
- **Controller:** Recebe requisições da API, valida entradas, coordena Models e serviços de automação/voz/LLM e retorna respostas padronizadas.
- **Regras de fronteira:**
  - Mantenha controllers enxutos (sem SQL direto ou lógica complexa de domínio).
  - Mantenha views sem regra de negócio.
  - Respeite a abordagem API First: alinhe contratos antes de alterar rotas ou componentes.

## Regras Inegociáveis
1. **Nunca efetivar pagamento:** O sistema jamais clica em "finalizar compra/pagar" nem realiza cobrança automática. A execução para na tela de pagamento.
2. **Sem compras ou dados reais em testes:** Testes automatizados nunca devem fazer pedidos reais nem gastar dinheiro; use fixtures/mocks e banco/ambiente isolados.
3. **Respeite os contratos e migrations:** Toda mudança de schema deve ter *migration* no PostgreSQL. Mudanças de fluxo, payloads ou estados devem atualizar `docs/contracts/elvis-shop-flow.md` e os testes.
4. **Não vaze segredos:** Nunca comite credenciais, tokens, chaves de API, dados pessoais ou sessões reais de compra.
5. **Planeje antes de editar:** Para features ou mudanças estruturais, leia a documentação relevante e proponha o plano antes de escrever código.

## Documentação de Referência
- Requisitos: `docs/requirements.md`
- Arquitetura: `docs/architecture.md`
- Contrato do fluxo: `docs/contracts/elvis-shop-flow.md`
- Decisões arquiteturais (ADR): `docs/adr/0001-stop-at-payment-screen.md`

## Comandos do Projeto
> Preencher assim que o ambiente inicial for criado:
- Subir serviços (PostgreSQL / Docker): `[A DEFINIR]`
- Rodar migrations: `[A DEFINIR]`
- Rodar testes: `[A DEFINIR]`
- Lint / Formatação: `[A DEFINIR]`
- Subir back-end e front-end: `[A DEFINIR]`
