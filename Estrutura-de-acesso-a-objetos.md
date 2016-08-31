Existe uma pilha, contendo os escopos encontrados, cada um com um id próprio, o qual é derivado do escopo pai, por exemplo:

O padrão do id é <id_do_escopo_pai><id_do_escopo_interno>

Função A -> if -> if -> if  
\t1 \t11 \t12 \t121

Também existe uma lista encadeada contendo os objetos do sistema e um campo contendo o id do escopo no qual ele foi declarado, e o nome dos objetos.

circle (1) -> square (11) -> square (12)

quando for encontrado no código uma chamada a uma variável por exemplo:

    circle.height = 10

o compilador irá buscar o último escopo que foi declarado, que será o último elemento da pilha, pois é o corrente, e irá buscar na lista de objetos um objeto _square_ com o id do escopo corrente.

Caso não seja encontrado o objeto, o programa remove o último número do id, e tenta novamente a busca.

Esta busca é recursiva até que o objeto seja encontrado, ou que o id seja vazio, neste caso retorna-se um erro de compilação