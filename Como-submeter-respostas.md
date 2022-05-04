# Onde achar exercícios e prazos

A página [Exercícios](https://notar.ib.usp.br/exercicio) traz a lista de todos os exercícios cadastrados. Você não precisa resolver todos. Para ver os exercícios obrigatórios para sua turma, entre na página da sua turma, ou no seu próprio perfil. 

No seu perfil, você pode ver as listas de exercícios com prazos futuros e passados. Cada exercício mostra ao lado do nome a sua melhor nota e o prazo para entrega. Você ainda poderá tentar resolver um exercício depois do prazo terminar, mas sua nota não será considerada.

# Submetendo respostas 

A página de cada exercício traz o enunciado e duas formas de submissão de resposta: por arquivo e por caixa de texto.

## Submetendo resposta por arquivo

Escreva o script com a resposta em um arquivo de texto simples (**Nunca** use ferramentas como o Microsoft Word), salve no seu computador e envie usando o botão `Envie um arquivo`. Você pode usar o nome de arquivo que quiser, mas use a extensão `.R`.

## Submetendo resposta pela caixa de texto

Copie ou escreva o seu código na caixa de resposta e envie usando o botão `Enviar`.

## Correção

O corretor vai executar o seu código e dar um aproveitamento de 0 a 100% baseado em quantas condições você cumprir. O resultado da correção aparecerá abaixo da caixa de envio de resposta. Se o seu aproveitamento for menor do que 100%, a caixa vai trazer uma dica de como melhorar. Você pode submeter quantas tentativas quiser até o prazo final: apenas a sua melhor nota será considerada.

Sugestões:

  * Fique atento ao enunciado! 
  * Tenha certeza de que seu script cria os objetos com o nome correto!
  * Existem alguns comandos que não são permitidos por motivos de segurança, como **system**, **setwd** ou **library**. Não se preocupe com eles: se algo como carregar uma biblioteca for necessário, o notaR vai se encarregar sozinho de executar os comandos.
  * Seja honesto: não copie a resposta de seus colegas (da mesma turma ou de turmas passadas). Nós estamos vigiando.

# Mensagens de erro 

Se o notaR retornar uma mensagem de erro, preste atenção nas seguintes coisas:

  * Tente executar seu script no R. Talvez exista algum erro de digitação.
  * Se o exercício pede para você ler algum arquivo, tome cuidado de salvar os arquivos de dados exatamente com o nome que aparece no enunciado dos exercícios. Preste atenção nas maiúsculas e minúsculas, e não use diretórios: ''read.csv("C:/Users/esaligna.CSV")'' vai dar errado, enquanto ''read.csv("esaligna.csv")'' vai dar certo.
  * Verifique se o seu script está fazendo referência a algum objeto que foi criado na sessão. Para isso, você pode abrir novamente o R e executar *apenas* o script que você está entregando.
  * O notaR não se dá perfeitamente bem com gráficos. Na maior parte das vezes, os gráficos gerados são apenas ignorados, mas se você encontrar um problema na execução de um script, tente remover comandos que abrem dispositivos gráficos (como *plot* ou *hist*) do seu código antes de enviar.