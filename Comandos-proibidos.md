# Comandos proibidos

Há dois motivos para impedir que os alunos usem certas funções nos seus scripts. O primeiro é didático: se você está pedindo que o aluno calcule a variância de um conjunto de dados "na mão", ele obviamente não pode usar a função **var**. O segundo, muito mais importante, é manter a segurança do servidor. Por exemplo, nenhum script pode tentar remover arquivos arbitrários do servidor. Alguns exemplos importantes de comandos que devem ser proibidos: (1) remoção de arquivos, (2) chamadas em outra linguagem (C/Fortran), (3) manipulação de conexões de bancos de dados, (4) gerenciamento de "environments", etc.

Um impedimento global é uma palavra proibida, que não pode aparecer em nenhum lugar do script enviado pelo aluno. Esse impedimento não está associado a um único exercício, ou seja, será impossível para qualquer aluno executar uma resposta a qualquer exercício contendo esse impedimento. É possível gerenciar impedimentos globais à partir do link "Impedimentos" no menu lateral. É possível cadastrar novos impedimentos globais, e remover impedimentos.

**Tome cuidado** de nunca cadastrar um impedimento que seja parte de outra função importante; por exemplo, cadastrar "plot" como impedimento faz com que seja impossível usar "plot.new".

Veja como criar proibições específicas em cada exercício na página de [[Cadastro]].