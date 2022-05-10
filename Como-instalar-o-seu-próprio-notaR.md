# Instalação em Linux

TO DO

# Instalação em Windows

- Instale e configure o [Docker Desktop](https://docs.docker.com/desktop/windows/install/), usando o backend WSL 2.
- Teste se o Docker está funcionando corretamente abrindo um terminal e digitando `docker ps`.
- Instale o [Git](https://gitforwindows.org/) e clone o repositório do notaR em um diretório da sua preferência.
- Abra um terminal e digite `docker-compose up -d`; o Docker deve criar as imagens necessárias (pode levar algum tempo!!).
- Quando os contêiners tiverem sido criados e estiverem no ar, execute `docker exec -t notar_app_1 ./docker-deploy.sh`. Isso criará o banco de dados inicial.
- Abra um navegador e entre em http://localhost:8000.