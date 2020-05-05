### Baixar e instalar SourceTree: 
- https://confluence.atlassian.com/get-started-with-sourcetree/install-sourcetree-847359094.html
- https://www.sourcetreeapp.com/

### OpenJDK
- https://openjdk.java.net/install/
- https://jdk.java.net/

Versão: 13

https://solarianprogrammer.com/2018/09/28/installing-openjdk-macos/ ([link](https://github.com/andersonbockor/treinamento/wiki/Install-JDK))

Atualizar para OpenJDK 14 (não estou usando Adopt)

https://jdk.java.net/14/

Download: macOS/x64 

* cd ~/Downloads
*  tar xf openjdk-13_osx-x64_bin.tar.gz
*  sudo mv jdk-13.jdk /Library/Java/JavaVirtualMachines/
*  java -version
*  javac -version

Ao mover para JavaVirtualMachines já instala/atualiza

Como configurar PATH (não foi feito - não funcionou): https://community.akamai.com/customers/s/article/Adding-JDK-Path-in-Mac-OS-X-Linux-or-Windows?language=en_US

### Instalar HomeBrew

/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Irá instalar o command line for xcode

https://brew.sh/index_pt-br

### Instalar Maven:

brew install maven

Check the version: mvn -version

### Instalar Postman

### Instalar IntelliJ

### Instalar o PostgreSQL

http://groselhas.maurogeorge.com.br/instalando-o-postgresql-no-mac-os-com-o-homebrew.html#sthash.38P9BL4d.dpbs

$ brew update

$ brew install postgresql

Iniciar e parar o PostgreSQL manualmente:

Iniciar: $ pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log star

Parar: $ pg_ctl -D /usr/local/var/postgres stop -s -m fast

Entrar no pSql:

$ psql postgres

Criar base:

$ createdb postgres

Criar superuser:

CREATE USER postgres SUPERUSER; -- Não funcionou no MAC. Usar o usuário do S.O (andersonbockor)

\q para sair do pSql

psql -l //lista os bancos e os usuários

### PgAdmin (desinstalado) 

Parece que estava startando um server e estava conflitando com o postgres instalado anteriormente.... ou eu apenas não soube usar. De qq forma substituí pelo DBeaver.

https://www.pgadmin.org/download/pgadmin-4-macos/

Baixar e instalar: pgadmin4-4.20.dmg

### DBeaver

https://dbeaver.io/download/

Baixar o driver do PostgreSQL - orientação e execução automática pelo próprio DBeaver