# PDV Mercadinho em C

Trabalho prático de Programação Imperativa e Funcional (PIF) – CESAR School 2026.2.

## Conteúdo
- `pdv_mercadinho.c` – código-fonte (arquivo único)
- `relatorio.pdf` – relatório (integrantes, como usar, decisões e dificuldades)
- `roteiro_testes.md` – roteiro com 12 casos de teste (inclui casos de erro)
- `testes/` – entradas prontas para reproduzir os testes

## Como compilar e executar
```
gcc pdv_mercadinho.c -o pdv
./pdv
```
Para reproduzir os testes: `./pdv < testes/sessao_completa.in`

## Funcionalidades
Cadastro de produtos, entrada em estoque, listagem (com alerta de estoque baixo), consulta por código,
venda com vários itens e cálculo de troco, e relatório do dia. Todos os dados ficam em memória.
