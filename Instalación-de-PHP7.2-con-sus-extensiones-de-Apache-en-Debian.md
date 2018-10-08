**Instalación de PHP en su versión 7.2**

Se usará el DPA (Debian Package Archive) disponible en https://deb.sury.org/ , ya que la versión oficial no se encuentra tan actualizada.

`$ sudo apt install apt-transport-https lsb-release ca-certificates`

`$ sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg`

`$ sudo sh -c 'echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list'`

`$ sudo apt update`

A continuación se consultan los paquetes disponibles en este DPA

`$ sudo apt-cache search php7.2`

Para finalizar se instalan los paquetes necesarios: 

`$ sudo apt-get install -y php7.2-{common,cli,fpm,mysql,xml,curl,mbstring,zip,xls,xmlrpc,sqlite3,recode,imap,mcrypt,mbstring,gd,intl,pspell}`

Para comprobar que está instalado PHP 7.2 se ejecuta: 

`$ php -v`

**Extensiones de Apache**

`apt-get -y install php7.2 libapache2-mod-php7.2`