# Gerenciando arquivos

Os exercícios podem fazer uso de arquivos de dados, normalmente em formato .txt, .csv ou .Rdata. Para fazer o upload de um novo arquivo de dados, use o menu "Upload de Arquivos". Para ver e baixar os arquivos existentes no notaR, acesse o menu "Arquivos".

Todos os arquivos registrados no notaR são copiados para a área de trabalho do R, portando não é necessário se preocupar com o local do arquivo. Por exemplo, se eu subir o arquivo `meus_dados.csv` para o notaR, depois posso usá-los nas pré-condições ou no script de resposta de qualquer exercício com um comando como `read.csv("meus_dados.csv")`.

Como esses arquivos são copiados para uma área de trabalho nova a cada execução do R, é possível modificar ou até mesmo deletar arquivos nas pré-condições ou respostas, sem risco para os arquivos originais.