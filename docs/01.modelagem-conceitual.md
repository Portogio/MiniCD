# miniCD - Modelagem Conceitual

## Visão Geral
ERP de CD que atende 5 filiais. Escopo só CD: recebimento e expedição. Sem venda, sem financeiro, sem contábil.

## Fluxo
1. Pedido - criado manualmente quando estoque atinge o mínimo
2. Recebimento - entrada com número igual ao pedido, funciona como NF
3. Conferência - automática, quantidade igual ao pedido
4. Armazenagem - automática, por palete, em endereço livre da mesma rua
5. Expedição - pedido da filial, análise, impressão, separação, digitação, aprovação e NF com baixa no endereço
6. Loja - campo escuro, só vende e gera novo pedido

## Regras
- 1 endereço = 1 palete = 1 produto, até QTD_POR_PALETE
- Rua imutável após cadastro
- Armazenamento por palete, com quantidade por fardo e validade no endereço
- FILIAL é lado escuro, só destino
- Expedição usa FEFO - primeiro que vence, primeiro que sai
- Quando faturar a NF, dá baixa no endereço da separação. Se zerou, LIVRE. Se sobrou, OCUPADO.
- Inventário: contagem no papel, digitação no sistema, divergências no final.

## Entidades
Fornecedor, Produto, Filial, Endereço, Pedido, Recebimento, Expedição, Inventário

## Atributos
- FORNECEDOR: id_fornecedor PK, nome_fornecedor único obrigatório
- PRODUTO: id_produto PK, nome_produto, id_fornecedor FK, rua imutável, qtd_por_caixa, qtd_por_fardo, qtd_por_palete, estoque_minimo
- FILIAL: id_filial PK, nome_filial único obrigatório
- ENDEREÇO: id_endereco PK, codigo_endereco único, rua, status LIVRE/OCUPADO, id_produto FK, quantidade_fardos, data_validade
- PEDIDO: id_pedido PK, id_fornecedor FK, data_pedido, status ABERTO/RECEBIDO
- RECEBIMENTO: id_recebimento PK, id_pedido FK, data_recebimento, quantidade_recebida por fardo, data_validade
- EXPEDIÇÃO: id_expedicao PK, id_filial FK, data_pedido_filial, status PEDIDO/ANALISADO/IMPRESSO/SEPARADO/APROVADO/NF GERADA
- INVENTÁRIO: id_inventario PK, rua, data_inventario, status ABERTO/FECHADO

## Cardinalidades
- FORNECEDOR - PRODUTO = 1 - 1
- PRODUTO - ENDEREÇO = 1 - N
- PEDIDO - RECEBIMENTO = 1 - 1
- FILIAL - EXPEDIÇÃO = 1 - N
- RECEBIMENTO - ENDEREÇO = 1 - N
- ENDEREÇO - INVENTÁRIO = N - N

## 20 Produtos
Rua 1 Cereais: Arroz 30, Feijão 20, Açúcar 25, Farinha 20
Rua 2 Massas: Miojo 50, Espaguete 40, Parafuso 40, Lasanha 30
Rua 3 Conserva: Milho 30, Ervilha 30, Sardinha 25, Atum 25
Rua 4 Matinais: Café 20, Leite em Pó 20, Achocolatado 25, Biscoito 35
Rua 5 Bebida: Suco em Pó 40, Refrigerante Lata 30
Rua 6 Limpeza: Detergente 30, Sabão em Pó 20
