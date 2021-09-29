Quando o NotaR cai, seja por algum erro na manutenção ou algum problema no servidor, basta refazer o deploy.

Para isso, mande executar a github action clicando em "re-run jobs" e "re-run all jobs" na [página da action](https://github.com/lageIBUSP/notaR/runs/3748211899?check_suite_focus=true).

Alternativamente, faça login no servidor, navegue até a pasta do notaR, faça login com o usuário docker (usando sudo su) e execute `./deploy.sh`.