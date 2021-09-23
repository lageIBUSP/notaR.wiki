Para adicionar novos pacotes ao R do notaR, é preciso editar o arquivo [Docker/R/Dockerfile](https://github.com/lageIBUSP/notaR/blob/main/docker/R/Dockerfile).
Na parte do arquivo que tem o texto

```
RUN install.r Rserve \
    RSclient \
    RMySQL \
    bbmle
```

basta adicionar novas linhas com nomes dos pacotes, lembrando de terminar as linhas não-finais em `\`.

## Adicionando pacotes ao seu servidor local do notaR

Após modificar esse arquivo, rode o script `deploy.sh`. Com isso, o container de docker que contém o R será reconstruído, com os novos pacotes.

## Adicionando pacotes ao http://notar.ib.usp.br

Adicionar pacotes modifica o código do notaR. Por isso, é preciso fazer um _pull request_ com essa modificação.
Quando o _pull request_ for aprovado, o github mandará uma instrução para o notaR baixar o novo código e rodar os scripts de deploy, instalando os pacotes automaticamente!


