# Roteiro de Testes – PDV Mercadinho

Compilar: `gcc pdv_mercadinho.c -o pdv` | Executar: `./pdv` (Windows: `pdv.exe`)

Os arquivos em `testes/` permitem reproduzir tudo de uma vez: `./pdv < testes/sessao_completa.in`

Estoque inicial usado nos testes: **101 Arroz 5kg (R$ 25,90 / 20 un)**, **102 Feijao 1kg (R$ 8,50 / 3 un)**, **103 Leite 1L (R$ 5,20 / 40 un)**.

| # | Caso | Entrada | Resultado esperado | Resultado obtido |
|---|------|---------|--------------------|------------------|
| 1 | Cadastro válido | Opção 1 → 101, Arroz 5kg, 25.90, 20 | Produto cadastrado | OK – "cadastrado com sucesso" |
| 2 | **Erro:** código repetido, preço negativo/zero, quantidade negativa | Código 101 (repetido), 0; preço -3, 0; quantidade -1 | Mensagem de erro e nova leitura até o dado ser válido | OK – cada campo é pedido de novo |
| 3 | Entrada em estoque válida | Opção 2 → 102, quantidade 0 (inválida), depois 10 | Rejeita 0; estoque do Feijão vai de 3 para 13 | OK – "Novo estoque: 13" |
| 4 | **Erro:** código inexistente | Opção 2 → 999 (também testado em consulta e venda) | "Codigo inexistente!" | OK |
| 5 | Listagem com estoque baixo | Opção 3 com Feijão em 3 un | Linha do Feijão marcada com `<== ESTOQUE BAIXO` | OK |
| 6 | Consulta de produto | Opção 4 → 101 | Mostra código, nome, preço e estoque | OK |
| 7 | Venda com vários itens e troco | Opção 5 → 101 x2, 103 x3, finaliza (0), paga 100 | Total R$ 67,40; troco R$ 32,60; estoque 101=18, 103=37 | OK |
| 8 | **Erro:** estoque insuficiente | Opção 5 → 102 x50 (só há 13) | "Estoque insuficiente! Disponivel: 13"; item não entra no carrinho | OK |
| 9 | **Erro:** valor pago menor que o total | Total R$ 17,00; paga 10 | "Valor insuficiente! Faltam R$ 7.00" e pede novo valor; depois paga 20 → troco R$ 3,00 | OK |
| 10 | Relatório do dia | Opção 6 após as duas vendas | 2 vendas, R$ 84,40 arrecadados, mais vendido: Leite 1L (3 un) | OK |
| 11 | **Erro:** entrada inválida no menu | Digitar `abc` e depois `9` | "Entrada invalida" / "Opcao invalida", sem travar | OK |
| 12 | Cancelar venda | Na etapa de pagamento digitar 0 | Venda cancelada, estoque inalterado | OK |
