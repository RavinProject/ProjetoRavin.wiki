# Requisitos do Sistema

O projeto desenvolvido em sala será um sistema de gestão de mesas de um restaurante que conta com as funcionalidades descritas abaixo.

---

## Requisitos Funcionais

### Funcionários

- RF01 - O sistema deve permitir a inclusão, exclusão, atualização e listagem de funcionários. As informações referentes a um funcionário são:

  - Nome
  - Telefone
  - Data de nascimento
  - CPF
  - RG
  - Estado civil
  - Escolaridade
  - Cargo
  - Número da carteira de trabalho
  - Data da admissão
  - Data de demissão
  - Disponibilidade (OCUPADO/DISPONÍVEL)
  - Status (ATIVO/INATIVO)

### Clientes

- RF02 - O sistema deve permitir o gerenciamento de clientes. As informações referentes a clientes são:

  - Nome
  - Telefone
  - Data de nascimento
  - CPF
  - Endereço
  - Observação
  - Status (ATIVO/INATIVO)

### Mesas

- RF03 - O sistema deve permitir o gerenciamento das mesas (Alocação, Reserva, Liberação). As informações referentes a uma mesa são:

  - Funcionário vinculado a mesa
  - Nome
  - Código
  - Número
  - Status da Mesa (LIVRE/RESERVADA/OCUPADA)
  - Quantidade máxima de pessoas

### Comandas

- RF04 - O sistema deve permitir o gerenciamento de comandas. As informações referentes a uma comanda são:

  - Mesa à qual a comanda está vinculada
  - Cliente ao qual a comanda está vinculada
  - Lista de Produtos vinculados à comanda
  - Status da comanda (EM ABERTO/PAGA/FECHADA)
  - Código da comanda
  - Valor total da comanda

### Produtos

- RF05 - O sistema deve permitir o gerenciamento de produtos. As informações referentes a um produto são:

  - Nome
  - Descrição
  - Código
  - Preço de custo
  - Preço de venda
  - Status de preparo (PRONTO/PREPARANDO/AGUARDANDO)
  - Tempo de preparo (Tempo estimado de preparo)
  - Observações
  - Status (ATIVO/INATIVO)

### Cardápios

- RF06 - O sistema deve permitir o gerenciamento dos cardápios. As informações referentes a um cardápio são:

  - Nome
  - Lista de produtos do Cardápio
  - Código
  - Status (ATIVO/INATIVO)

- RF07 - O sistema deve permitir vincular produtos a um cardápio;

- RF08 - O sistema deve permitir adicionar produtos a uma comanda, informando a quantidade que foi consumida daquele produto naquela comanda.

---

## Requisitos Não Funcionais

- RNF01 - O sistema deve ser desenvolvido em Java;
- RNF02 - O sistema deve ser auditável, ou seja, deve contar com os campos de auditoria em todas as classes;
- RNF03 - O sistema deve ser desenvolvido utilizando as boas práticas da orientação a objetos.
