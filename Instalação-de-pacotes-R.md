## Instalação de pacotes R

Para adicionar novos pacotes ao R do notaR, é preciso fazer um _pull request_ no nosso github, editando o arquivo [Docker/R/Dockerfile](https://github.com/lageIBUSP/notaR/blob/main/docker/R/Dockerfile).
Na parte do arquivo que tem o texto

```
RUN install.r Rserve \
    RSclient \
    RMySQL \
    bbmle
```

basta adicionar novas linhas com nomes dos pacotes, lembrando de terminar as linhas não-finais em `\`.

Quando o _pull request_ for aprovado, o notaR instalará os pacotes automaticamente!