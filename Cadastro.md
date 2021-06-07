# Cadastro de exercícios 

## Criando novos exercícios

Usuários administradores do notaR podem criar novos exercícios através da página de cadastro. 

Antes de cadastrar um exercício, lembre que a correção automática não pode ser usada em questões dissertativas ou de interpretação. Mesmo nas questões que forem corrigidas automaticamente, é importante existir uma "segunda passada" por um humano de vez em quando, para poder fazer comentários sobre estilo, forma, identação, etc, assuntos que o corretor automático vai ignorar e que são importantes para gerar código que pode ser lido por seus colegas!

**Importante**: o nome de um exercício deve sempre seguir a convenção "{número da unidade}.{número do exercício} {nome do exercício}", como "1.1 Exemplo".

Lembre que a correção dos exercícios é feita em três etapas, que correspondem a avaliação de:
  - Precondições (importação de bibliotecas, criação de variáveis para comparar respostas)
  - Resposta enviada pelo aluno
  - Série de testes que avaliam para VERDADEIRO ou FALSO, testando se o exercício foi realizado com sucesso ou não.

Para cadastrar um novo exercício, devem ser fornecidos:
  - **Nome:** será usado para identificar o exercício na home e em todos os relatórios
  - **Descrição:** contém a descrição ou o enunciado do exercício, que será apresentado para os alunos. A descrição deve ser clara, precisa e deve explicitar o nome e as propriedades de todos os objetos que devem ser criados e serão avaliados. Aceita html, inclusive links, formatação e latex.
  - **Precondições:** contém o código R que deve ser executado ANTES da resposta enviada pelo aluno. Pode ser usada para criar objetos "gabarito" contra os quais as respostas serão verificadas. Use nomes incomuns para esses objetos, para evitar que sejam sobrescritos acidentalmente.

Cada teste corresponde a um comando R que será avaliado após a resposta do aluno. Eles devem avaliar para TRUE caso a resposta seja satisfatória e para FALSE caso contrário. 

Cada teste deve ser cadastrado com os seguintes campos:

  - **Ordem:** indica a ordem na qual os testes serão realizados. Isso é importante pois apenas a dica que aparecer primeiro (ou seja, de menor ordem) será mostrada para uma determinada tentativa do aluno. Assim, tente organizar os testes de forma que os primeiros testes verificam se os objetos solicitados existem, DEPOIS verifique propriedades, etc.
  - **Peso:** número usado para dar peso maior para algumas condições. A nota final é ponderada usando esses pesos.
  - **Condição:** comando R que será avaliado. Veja alguns nas dicas, abaixo.
  - **Dica:** qual será a mensagem retornada para o aluno caso esse teste avalie para FALSE (falhe no teste). Deve ser clara e indicativa do que aluno deve fazer para corrigir o problema.

Você pode arrastar os testes para reordená-los. Use os botões de + e - ao lado dos testes para remover testes ou adicionar novos.

### Equações 

Para inserir equações em um exercício, use a marcação &lt;span class="latex"&gt;&lt;/span&gt; e insira a equação em LaTeX. Veja exemplos nos exercícios já cadastrados.

### Funções proibidas

Por efeitos didáticos, às vezes é interessante impedir que os alunos utilizem alguma função do R. Por exemplo, se o exercício é construir uma função que calcula a variância de um vetor, não deve ser possível usar a função *var*.

Para impedir que os alunos usem certas funções dentro de um exercício específico, use a função `proibir("nome da função")` nas pré-condições, e depois, chame a função `proibidas()` nos testes do exercício.

Note que a função `proibir` não impede o aluno de usar a função proibida. O script será executado normalmente, mas o uso da função proibida ficará registrado, e poderá ser verificado com a função `proibidas`. 

![Como usar "proibidas" ao criar um exercício](https://user-images.githubusercontent.com/1994997/120852064-17a9ed80-c550-11eb-9cdf-76165fb91f80.png

### Arquivos 

O notaR cria um diretório temporário para cada exercício corrigido, contendo todos os arquivos que forem gerados pelo aluno. Desta forma, os testes podem testar se um certo arquivo foi gerado corretamente.

Nesse diretório também estão os arquivos que serão utilizados pelo script dos alunos. O notaR copia automaticamente todos os arquivos de dados disponíveis para essa área de trabalho antes da execução dos exercícios. 

Veja mais detalhes sobre arquivos na página [[Gerenciar arquivos]].

### Dicas para construção dos testes

* Comece testando se os objetos existem com exists(). Depois, teste propriedades dele (length, class).
```R
  > a <- 1;
  > exists("a");
  [1] TRUE
  > class(a) == "logical"
  [1] FALSE
```

  * Para comparar listas de valores sem se importar com a ordem, use comandos como %in%:
```R
  > "x" %in% letters
  [1] TRUE
  > all( c("x", "A") %in% letters)
  [1] FALSE
```
  * Para comparar vetores incluindo a ordem, use identical().

  * Um bom conjunto de testes tem vários testes triviais com peso baixo na nota e alguns testes importantes com peso alto (por exemplo: os valores finais solicitados estão corretos?)

  * Uma boa distribuição dos pesos deve deixar os testes triviais com menos de 50% da nota.

  * Cuidado ao comparar números reais (floating point). Às vezes, alterar a ordem de uma conta pode causar diferenças perto da décima sexta casa decimal. Em vez de usar `identical`, use sempre a função `eq` para números ou vetores de números!
```R
  > identical (1/3, 4/3 - 1)
  [1] FALSE
  > eq (1/3, 4/3 - 1)
  [1] TRUE
```

## Editando exercícios 

Para editar um exercício que já foi cadastrado, clique no botão de editar. Você será redirecionado para uma página idêntica a do cadastro de um novo exercício.

**EVITE** alterar exercícios durante a execução do curso: isso pode causar inconsistências entre as notas dos alunos que entregaram as diferentes versões.

## Removendo exercícios 

Por uma questão de segurança dos dados, não há nenhuma forma de remover exercícios cadastrados através da interface web que tenham pelo menos uma nota cadastrada ou prazo associado.

Ao invés de remover, você pode salvar o arquivo como rascunho. Assim, ele não ficará visível para os alunos ou visitantes.