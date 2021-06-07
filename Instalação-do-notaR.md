# Instalação

O notaR foi desenvolvido para ser executado em um servidor Linux. Não há planos de dar suporte para ambientes Windows ou OS X. No entanto, os alunos podem submeter respostas usando qualquer sistema operacional, desde que tenham um navegador de internet.

A versão atual do código foi testada usando
  * Debian 6.0.8 (Squeeze)
  * Apache 2.2.16
  * PHP 5.3.3-7
  * MySQL 5.1.73
  * R 3.2.2
  * Rserve 1.7.3
  * RMySQL 0.10.6

Outras versões desses programas e bibliotecas podem apresentar problemas inesperados. Entre em contato caso você encontre um bug.

É altamente recomendável rodar o notaR em um servidor que use [NTP](http://www.ntp.org/|NTP), para evitar problemas com horário limite de submissão de arquivos.

## Instalação do software de suporte

Essas instruções supõe que todo o software necessário vai ser executado em um único servidor. Embora seja possível separar o notaR em três servidores (executando banco, Rserve e as páginas php), isso envolve uma instalação mais difícil, que não será coberta aqui.

Em sistemas Debian-based, a instalação de todos os programas de suporte pode ser feita facilmente pelo apt-get. Se você está rodando outra distribuição de Linux, a adaptação dos comandos abaixo é simples.

Palavras entre {chaves} devem ser substituídas de acordo com as suas preferências.

  * MySQL e bibliotecas relacionadas

```
  sudo apt-get install mysql-server libdbd-mysql libmysqlclient-dev
  mysql --user=root -p mysql
  >  create database notaR;
  >  create user notaR identified by '{segredo}';
  >  grant all on notaR.* to notaR@'%';
```
  * R:
```
  sudo apt-get install r-base
  R
  >  install.packages("RMySQL")
  >  install.packages("Rserve")    
```
  * Apache/PHP:
```
  sudo apt-get install apache2 php5 php5-mysql
```
  
**Nota:** se você instalar o php5-mysql depois do apache estar instalado, lembre-se de reinicar o servidor apache.
## Instalação do notaR 

**Importante**: O notaR exige que códigos em R sejam executados pelo servidor, o que pode levar a vulnerabilidades de segurança. Não utilize o sistema se você não compreender perfeitamente os riscos envolvidos!

  * [Baixe](https://github.com/lageIBUSP/notaR/releases) o pacote mais recente com os arquivos do notaR e descompacte os arquivos com
```
  tar xvf notaR-{versão}.tar.gz
  cd notaR-{versão}
```

* Criando as tabelas no MySQL:
```
  mysql --user=notaR -p notaR < tables.sql 
``` 

* Crie um usuário de sistema operacional exclusivo para a execução do Rserve:
```
  groupadd rserve
  useradd -M -g rserve rserve
```

* Crie uma jail de [chroot](http://en.wikipedia.org/wiki/Chroot) exclusiva para a a execução do Rserve.

* O servidor do Rserve deve ser iniciado toda vez que a máquina for reiniciada. Para facilitar isso, um script de **exemplo** de inicialização é fornecido. Você **deve** adaptar esse script para as configurações de segurança do seu sistema. Você pode instalar o script com:

```
  cp rserve /etc/init.d/
  update-rc.d rserve defaults
```

* Certifique-se de que a configuração do Rserve e do MySQL só aceitam conexões feitas pelo localhost.

* Páginas de acesso: Faça upload do código-fonte do notaR para o diretório /var/www/{notaR} do servidor. **Garanta** que os arquivos não são propriedade do usuário root:
```
  cp -r html/ /var/www/{notaR}
  chown -R www-data:www-data /var/www/{notaR}
```

* Edite as informações de segurança e configuração no arquivo config.php.

## Cadastrando os exercícios no notaR 

Teste o acesso ao seu servidor na página inicial do notaR. O script de criação de tabelas cria um usuário "admin" com senha "segredo", que pode ser usado para gerenciar suas turmas, cadastrar alunos e criar exercícios. Lembre-se de mudar a senha do usuário "admin".

Leia a página de [[cadastro]] de exercícios.
