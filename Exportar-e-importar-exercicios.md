Cada exercício pode ser exportado para um arquivo de texto em formato [Yaml](https://yaml.org/). Esse arquivo pode ser modificado e usado para editar o exercício existente, ou criar novos exercícios. É possível exportar todos os exercícios existentes em formato Zip, mas a importação deve ser feita um a um para evitar erros.

## Como acessar a função de importação/exportação

# Quem pode exportar exercícios

Atualmente, apenas usuários admin podem exportar exercícios. Isso é porque a exportação revela todo o código dos testes e précondições, que precisam ficar ocultas para os alunos.

# Como exportar um exercício

Para exportar todos os exercícios, clique no botão 'exportar todos' na página dos Exercícios.
Para exportar um único exercício, clique no botão 'exportar' na página do exercício.

# Como criar um novo exercício a partir de um arquivo

Na página de criação de exercício, clique no botão 'importar dados de arquivo' e selecione o arquivo. Se o arquivo estiver no formato correto, o formulário será preenchido com as informações do arquivo. Verifique todos os campos e clique em 'Criar'.

# Como editar um exercício existente usando um arquivo

Na página de edição de exercício, use o botão 'importar dados de arquivo'. Se o arquivo estiver no formato correto, o formulário será atualizado com as informações do arquivo. Verifique todos os campos e clique em 'Salvar'.

## Documentação do formato Yaml para importação de exercícios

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
    - { condicao: exists("fruta"), dica: Não existe a variável fruta!, peso: 1.0 }
    - { condicao: fruta==teste_fruta, dica: A variável tem o valor errado., peso: 1.0 }
```