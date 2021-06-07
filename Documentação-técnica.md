# Documentação técnica 
## Perfis de acesso 

O sistema pode ser acessado por:

  - Professor: Pode cadastrar exercícios, e ver relatórios como notas por aluno, exercícios com mais dificuldades, etc,
  - Aluno: Pode submeter exercícios e ver tabelas com as próprias notas recebidas anteriormente,
  - Ouvinte: Pode submeter exercícios, mas sua nota não é gravada no sistema
![Perfis](https://github.com/lageIBUSP/notaR/blob/master/wiki_img/utilizacao.png)

## Módulos

O sistema é composto pelos seguintes módulos:
  - Visualização: escrito em PHP
  - Processamento: escrito em R, é quem realiza a correção de exercícios propriamente dita
  - Dados: banco em MySQL
![Modulos](https://github.com/lageIBUSP/notaR/blob/master/wiki_img/modulos.png)

Em verde, estão os módulos funcionais; em amarelo, em desenvolvimento; em vermelho, os módulos planejados mas que ainda não começaram a ser implementados.

O corretor é uma função em R que executa sequencialmente:
  - Precondições (importação de bibliotecas, leitura de dados, criação de objetos)
  - Resposta enviada pelo aluno. Respostas que não executam (contendo erros de sintaxe ou erros semânticos) não recebem nota.
  - Série de testes que avaliam para VERDADEIRO ou FALSO, testando se o exercício foi realizado com sucesso ou não.

O corretor está implementado para correção de códigos em R, mas pode ser desenvolvido futuramente um módulo para correção em outras linguagens (como C++), integrado no mesmo sistema.
## Modelo de dados

Em construção...
![Dados](https://github.com/lageIBUSP/notaR/blob/master/wiki_img/dados.png)
