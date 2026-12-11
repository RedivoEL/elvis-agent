# Contrato do Fluxo — Elvis-Shop (v1)

## Estados da Sessão
- `IDLE`: Aguardando lista de compras inicial ou comando no chat.
- `FETCHING_OPTIONS`: Buscando até 10 produtos por item (mais vendidos) no supermercado da lista fixa.
- `AWAITING_SELECTION`: Opções exibidas na tela; usuário pode escolher 1+ opções por item, trocar ou remover itens.
- `BUILDING_CART`: Montando o carrinho no site do supermercado com os itens selecionados.
- `STOPPED_AT_PAYMENT`: Carrinho montado e navegação avançada até a tela de pagamento; **nenhuma ação de pagamento é executada pelo sistema**.
- `ERROR_STATE`: Falha tratada (ex.: áudio não compreendido, erro de busca/site) com mensagem clara para recuperação.

## Regras de Fronteira e Segurança
- **Parada obrigatória:** A transição para `STOPPED_AT_PAYMENT` encerra a automação de compra; é proibido disparar pagamento ou confirmação final de cobrança.
- **Seleção válida:** Só é permitido iniciar `BUILDING_CART` quando houver seleção válida confirmada após `AWAITING_SELECTION`.
- **Voz -> Texto:** Comandos falados são convertidos em texto e seguem as mesmas regras do fluxo por chat; ações de alteração/avanço devem ser verificáveis na tela.
