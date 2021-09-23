Para adicionar novos pacotes ao R do notaR, é preciso editar o arquivo [Docker/R/Dockerfile](https://github.com/lageIBUSP/notaR/blob/main/docker/R/Dockerfile).
Na parte do arquivo que tem o texto

```
RUN install.r Rserve \
    RSclient \
    RMySQL \
    bbmle
```

basta adicionar novas linhas com nomes dos pacotes, lembrando de terminar as linhas não-finais em `\`.

Depois disso, é preciso rodar o script `deploy.sh` para reconstruir o container de docker que contém o R a partir do arquivo editado. Isso pode ser um pouco demorado, já que todos os pacotes serão reinstalados. Por outro lado, com isso podemos garantir que o ambiente R seja exatamente igual entre todas as instalações.

## Para adicionar/atualizar os pacotes do http://notar.ib.usp.br

Adicionar pacotes modifica o código do notaR. Por isso, é preciso fazer um _pull request_ com essa modificação.
Quando o _pull request_ for aprovado, o github mandará uma instrução para o notaR baixar o novo código e rodar os scripts de deploy, instalando os pacotes automaticamente!


