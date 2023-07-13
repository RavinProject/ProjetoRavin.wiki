# Regras de Negócio

As regras de negócio descrevem as operações, definições e restrições que se aplicam ao sistema. Segue a lista de regras aplicáveis ao nosso projeto:

## [RN01 - Aplicação de Desconto em Comandas de Aniversariantes](#rn01)
Sempre que uma comanda for fechada e a comanda for pertencente a um cliente que faz aniversário naquele mês deve-se aplicar um desconto de 10%.

## [RN02 - Verificação de Itens a Pagar](#rn02)
Uma comanda não pode ser fechada se ela contiver itens em para serem pagos.

## [RN03 - Reserva de Mesa](#rn03)
Antes de reservar uma mesa deve-se verificar se não existe nenhuma comanda vinculada a ela.

## [RN04 - Liberação de Mesa](#rn04)
Antes de mudar o status de uma mesa de ocupada para livre é preciso verificar se não existe nenhuma comanda em aberta naquela mesa.

## [RN05 - Recálculo de Comanda](#rn05)
Sempre que um novo produto for adicionado a uma comanda o valor da comanda já deve ser automaticamente recalculado.

## [RN06 - Vinculação de Cliente a Mesa](#rn06)
Um cliente só pode ser atrelado a uma mesa caso o status do cliente dele não esteja inativo.

## [RN07 - Listagem de Clientes na Mesa](#rn07)
O garçom poderá listar os clientes existentes numa mesa.

## [RN08 - Verificação de Comandas por Status](#rn08)
O gerente poderá verificar as comandas de uma mesa a partir de um status (EM ABERTO/FECHADA/PAGA)

## [RN09 - Exclusão de Funcionário](#rn09)
Quando o funcionário for excluído, ele deverá internamente ser marcado como inativo.

## [RN10 - Pedido de Cliente Cadastrado](#rn10)
Para permitir fazer um pedido, o cliente deve estar cadastrado.

## [RN11 - Verificação de Capacidade de Mesa](#rn11)
Ao adicionar uma pessoa a uma mesa deve-se verificar a quantidade máxima de pessoas.

## [RN12 - Adição de Funcionários Menores de Idade](#rn12)
Não pode adicionar funcionários menores de idade.
