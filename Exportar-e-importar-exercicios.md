Cada exercício pode ser exportado para um arquivo de texto em formato [Yaml](https://yaml.org/). Esse arquivo pode ser modificado e usado para editar o exercício existente, ou criar novos exercícios. É possível exportar todos os exercícios existentes em formato Zip, mas a importação deve ser feita um a um para evitar erros.

# Documentação do formato Yaml para importação de exercícios

Yaml é um formato simples de escrever e ler, que pode ser lido facilmente por programas, e que pode ser combinado com outros formatos como Markdown. Saiba mais sobre Yaml na [Wikipedia](https://pt.wikipedia.org/wiki/YAML) ou na [Página Oficial Yaml.org](https://yaml.org/).

Um arquivo de um exercício simples vai se parecer com isto:

```yaml
name: '101.1: Título do Exercício'
description: |-
    Este é um exercício de exemplo. Este é o enunciado do exercício. 

    Eu sou o <a href="http://notar.ib.usp.br">notaR</a>, uma plataforma de correção automática de exercícios do R!
    O notaR funciona executando o script (código) que você envia e verificando se esse script cumpre os requisitos do exercício.

    Crie uma variável chamada `fruta` que tenha o valor `morango`.
precondicoes: |-
    library(bbmle)

    teste_fruta <- "morango"
testes:
    - { condicao: 'exists("fruta")', dica: 'Não existe a variável fruta!', peso: 1.0 }
    - { condicao: 'fruta==teste_fruta', dica: 'A variável tem o valor errado.', peso: 1.0 }
```

## Estrutura básica

O arquivo deve conter campos nomeados, com um `:` indicando a separação entre nome e conteúdo.

O conteúdo do campo pode estar todo em uma linha, ou estar em múltiplas linhas, desde que identificado e identado corretamente.
Campos em uma linha só devem estar no formato `nome: conteúdo`, enquanto campos multilinha terão a estrutura:
```yaml
nome: <sinal>
    conteúdo linha 1
    conteúdo linha 2
```

Campos com várias linhas de texto como o enunciado e as pré-condições devem ser iniciados pelo sinal `|-`.

Por via das dúvidas, é bom usar aspas para conteúdos de uma única linha. Alguns caracteres são interpretados pelo Yaml, e por isso requerem que o conteúdo seja posto entre aspas simples ou duplas, como no Título do enunciado acima. Conteúdos de múltiplas linhas são interpretados como texto e não devem estar entre aspas.

## Identação

Identação é um elemento fundamental do Yaml, tome cuidado!

Se o conteúdo estiver em múltiplas linhas, cada linha deve começar com quatro espaços em branco (`    `), ou seja, identação de tamanho 4.
Isso vale tanto para campos de texto (enunciado e precondções) como para listas (testes). Se esse conteúdo tiver subcampos, a identação pode aumentar.

## Os campos básicos

O arquivo aceita esses quatro campos:
1. name: o título do exercício
2. description: o enunciado do exercício
3. precondicoes: código em R
4. testes: uma lista de testes, cada um começado por um hífen

Não há nenhum problema em enviar um arquivo sem algum desses campos; por exemplo, um arquivo só com o enunciado, ou só com testes, será aceito igualmente. Os campos faltantes não serão atualizados.

## Subcampos dos testes

Cada teste deve ser iniciado em um nova linha, com identação de 4 espaços, e um hífen. Cada teste pode ter 3 campos:
- condicao: código em R
- dica: um texto curto
- peso: um número, para dar maior ou menor peso para cada teste em relaçao aos outros

Os testes podem ser escritos com chaves e vírgulas em uma linha só, como no exemplo acima, ou com identação, em várias linhas, como abaixo:

```yaml
testes:
    -  
        condicao: 'exists("fruta")'
        dica: 'Não existe a variável fruta!'
        peso: 1.0
    -  
        condicao: 'fruta==teste_fruta'
        dica: 'A variável tem o valor errado.'
        peso: 1.0
```

***


# Como acessar a função de importação/exportação

## Quem pode exportar exercícios

Atualmente, apenas usuários admin podem exportar exercícios. Isso é porque a exportação revela todo o código dos testes e précondições, que precisam ficar ocultas para os alunos.

## Como exportar um exercício

Para exportar todos os exercícios, clique no botão 'exportar todos' na página dos Exercícios.
Para exportar um único exercício, clique no botão 'exportar' na página do exercício.

## Como criar um novo exercício a partir de um arquivo

Na página de criação de exercício, clique no botão 'importar dados de arquivo' e selecione o arquivo. Se o arquivo estiver no formato correto, o formulário será preenchido com as informações do arquivo. Verifique todos os campos e clique em 'Criar'.

## Como editar um exercício existente usando um arquivo

Na página de edição de exercício, use o botão 'importar dados de arquivo'. Se o arquivo estiver no formato correto, o formulário será atualizado com as informações do arquivo. Verifique todos os campos e clique em 'Salvar'.