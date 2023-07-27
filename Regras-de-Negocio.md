<ol>
    <li><a href="#RN01">Desconto de aniversariante</a></li>
    <li><a href="#RN02">Verificação de itens pagos</a></li>
    <li><a href="#RN03">Verificação de comanda em mesa</a></li>
    <li><a href="#RN04">Verificação de comanda em mesa livre</a></li>
    <li><a href="#RN05">Recálculo automático do valor da comanda</a></li>
    <li><a href="#RN06">Verificação de status do cliente</a></li>
    <li><a href="#RN07">Listagem de clientes na mesa pelo garçom</a></li>
    <li><a href="#RN08">Verificação de comandas pela gerência</a></li>
    <li><a href="#RN09">Inativação de funcionário excluído</a></li>
    <li><a href="#RN10">Verificação de cadastro para pedido</a></li>
    <li><a href="#RN11">Verificação de capacidade de mesa</a></li>
    <li><a href="#RN12">Restrição de idade para funcionários</a></li>
</ol>

<h2 id="RN01"><a id="RN01" style="visibility: hidden;"></a>RN01 - Desconto de aniversariante</h2>
Sempre que uma comanda for fechada e a comanda for pertencente a um cliente que faz aniversário naquele mês deve-se aplicar um desconto de 10%.

<h2 id="RN02"><a id="RN02" style="visibility: hidden;"></a>RN02 - Verificação de itens pagos</h2>
Uma comanda não pode ser fechada se ela contiver itens em para serem pagos.

<h2 id="RN03"><a id="RN03" style="visibility: hidden;"></a>RN03 - Verificação de comanda em mesa</h2>
Antes de reservar uma mesa deve-se verificar se não existe nenhuma comanda vinculada a ela.

<h2 id="RN04"><a id="RN04" style="visibility: hidden;"></a>RN04 - Verificação de comanda em mesa livre</h2>
Antes de mudar o status de uma mesa de ocupada para livre é preciso verificar se não existe nenhuma comanda em aberta naquela mesa.

<h2 id="RN05"><a id="RN05" style="visibility: hidden;"></a>RN05 - Recálculo automático do valor da comanda</h2>
Sempre que um novo produto for adicionado a uma comanda o valor da comanda já deve ser automaticamente recalculado.

<h2 id="RN06"><a id="RN06" style="visibility: hidden;"></a>RN06 - Verificação de status do cliente</h2>
Um cliente só pode ser atrelado a uma mesa caso o status do cliente dele não esteja inativo.

<h2 id="RN07"><a id="RN07" style="visibility: hidden;"></a>RN07 - Listagem de clientes na mesa pelo garçom</h2>
O garçom poderá listar os clientes existentes numa mesa.

<h2 id="RN08"><a id="RN08" style="visibility: hidden;"></a>RN08 - Verificação de comandas pela gerência</h2>
O gerente poderá verificar as comandas de uma mesa a partir de um status (EM ABERTO/FECHADA/PAGA).

<h2 id="RN09"><a id="RN09" style="visibility: hidden;"></a>RN09 - Inativação de funcionário excluído</h2>
Quando o funcionário for excluído, ele deverá internamente ser marcado como inativo.

<h2 id="RN10"><a id="RN10" style="visibility: hidden;"></a>RN10 - Verificação de cadastro para pedido</h2>
Para permitir fazer um pedido, o cliente deve estar cadastrado.

<h2 id="RN11"><a id="RN11" style="visibility: hidden;"></a>RN11 - Verificação de capacidade de mesa</h2>
Ao adicionar uma pessoa a uma mesa, deve-se verificar a quantidade máxima de pessoas.

<h2 id="RN12"><a id="RN12" style="visibility: hidden;"></a>RN12 - Restrição de idade para funcionários</h2>
Não pode adicionar funcionários menores de idade.
