Existe uma pilha, contendo os escopos encontrados, cada um com um id próprio, derivado do escopo pai, esse padrão segue o formato `<id_do_escopo_pai><id_do_escopo_interno>`, por exemplo:

```ruby
# scope 11
def A:
   # scope 111
   if (...)
   # scope 112
   for (...)
      # scope 1121
      if (...)
```

Também existe uma lista encadeada contendo os objetos do sistema, o campo id do escopo no qual ele foi declarado e o nome de instancia dos objetos.

    circle (1) -> rect (1) -> square (11) -> square (12)

quando for encontrado no código uma chamada a uma variável por exemplo:

    circle.height = 10

o compilador irá buscar o último escopo que foi declarado, que será o último elemento da pilha, pois é o corrente, e irá buscar na lista de objetos um objeto _square_ com o id do escopo corrente.

Caso não seja encontrado o objeto, o programa remove o último número do id, e tenta novamente a busca.

Esta busca é recursiva até que o objeto seja encontrado, ou que o id seja vazio, neste caso retorna-se um erro de compilação.