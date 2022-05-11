# Instalação em Linux

1. [Instale o Docker](https://docs.docker.com/engine/install/) para sua distribuição de linux.
1. Crie um usuário para o notaR, com id 1337 e pertencente ao grupo `docker` (para facilitar, esse usuário pode se chamar `docker`). Faça login com esse usuário.
```
sudo adduser -u 1337 docker
sudo su docker
```
NOTA: se você escolher outro nome de usuário, é preciso criar um grupo `docker` e colocar o usuário nesse grupo.

3. Clone o repositório no seu servidor
3. Crie o arquivo ```.env``` a partir do ```.env.example```, com as informações do seu servidor. Use ```APP_ENV=local``` para desenvolvimento e ```APP_ENV=production``` para produção. 
3. Rode o script ```deploy.sh```. Isso vai criar as imagens necessárias e o banco de dados. Pode levar algum tempo!
3. Gere uma chave e registre ela no seu ```.env```:
```
docker exec -t notar_app_1 php artisan key:generate
```


# Instalação em Windows

1. Instale e configure o [Docker Desktop](https://docs.docker.com/desktop/windows/install/), usando o backend WSL 2.
2. Teste se o Docker está funcionando corretamente abrindo um terminal e digitando `docker ps`.
3. Instale o [Git](https://gitforwindows.org/) e clone o repositório do notaR em um diretório da sua preferência.
4. Crie o arquivo ```.env``` a partir do ```.env.example```, com as informações do seu servidor. Use ```APP_ENV=local``` para desenvolvimento e ```APP_ENV=production``` para produção. 
5. Abra um terminal e digite `docker-compose up -d`; o Docker deve criar as imagens necessárias (pode levar algum tempo!!).
6. Quando os contêiners tiverem sido criados e estiverem no ar, execute `docker exec -t notar_app_1 ./docker-deploy.sh`. Isso criará o banco de dados inicial.

# Testando e configurando a instalação

- Abra um navegador e entre em http://localhost:8000.
- Crie um usuário admin com login admin@notar.br:
```
docker exec -t notar_app_1 php artisan migrate:admin novasenha
``` 
- Se você tiver um banco de dados do notaR-legacy e quiser importar os exercícios, rode o comando:
```
docker exec -t notar_app_1 php artisan migrate:legacy
```