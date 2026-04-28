### Prerequisites and Supported OS

Pandora Open requires a minimum of 2GB of RAM and 10GB of disk space. It can be installed in environments with fewer resources, but the environment must be carefully configured and adapted to the available resources.

Linux versions where this documentation has been tested: Ubuntu 24.04 and Rocky Linux 9.7. It will work on other Linux distributions and even on OpenBSD and derivatives, by adjusting the documentation for those environments. If you want to help us with scripts or code to port to other platforms, we are happy to welcome new members to the project.

### Using docker

```
mkdir $HOME/pandora; cd $HOME/pandora
curl -fSsL -O https://raw.githubusercontent.com/pandorafms/pandora-open/main/extra/docker/docker-compose.yml
docker compose -f docker-compose.yml up
```

By default it uses 8081/tcp port for Pandora Console

### From the GIT Repository

Traditional compilation from the source code repository on GitHub. This method must be performed on a clean operating system installation. If you already have a running MySQL server or other packages installed with working software, it is better to do a "manual" installation.

#### Install the basic development tools (make, tar and git)

**on Ubuntu 22.04**

`sudo apt install make tar git git-lfs rsync nano inetutils-ping sed -y`

**on Rocky Linux 9.7**

`sudo dnf install -y make tar git git-lfs rsync nano sed`

Clone the repository

<pre bash>
git-lfs install
git clone https://github.com/pandorafms/pandora-open.git
cd pandora-open
</pre>

From the root of the repository, run:

`make && sudo make install`

This will launch the same script used by the internet installation, displaying all steps in your console. If everything goes well and you have internet access, it will download all dependencies, perform the minimum configuration of all tools, prepare your system to run Pandora, and install Pandora Open on it.
If you want to change any default configuration of the automated installation, check the contents of the script `/extra/pandora_deploy.sh`.

### Manual Installation

#### On Ubuntu Server (tested on 22.04)

**1. Preparation and Tools**

<pre bash>
sudo apt update && sudo apt install -y net-tools vim curl wget software-properties-common apt-transport-https ca-certificates gnupg lsb-release gawk sed grep
</pre>

**2. Apache and PHP 8.2**

<pre bash>
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt install -y apache2 php8.2 php8.2-fpm libapache2-mod-fcgid php8.2-common php8.2-cli php8.2-mcrypt php8.2-gd php8.2-curl php8.2-mysql php8.2-ldap php8.2-zip php8.2-mbstring php8.2-xml
sudo a2enmod proxy_fcgi setenvif && sudo a2enconf php8.2-fpm
sudo systemctl restart apache2 php8.2-fpm
</pre>

**3. Server Dependencies**

<pre bash>
sudo apt install make tar git git-lfs rsync nano inetutils-ping sed -y
sudo apt install -y perl nmap fping snmp snmpd libio-compress-perl libdbd-mysql-perl libnetaddr-ip-perl libio-socket-ssl-perl libjson-perl libencode-perl libnet-telnet-perl geoip-database libgeoip1t64 libxml-libxml-perl libxml-namespacesupport-perl libxml-sax-base-perl libxml-sax-expat-perl libxml-sax-perl
</pre>

**4. Database (MariaDB)**

Install the database server and configure access:

`apt-get install mariadb-server`

Set the MariaDB **root** password and write it down, you will need it later.

`mysqladmin password`

**5. Console Installation**

Download the console source package (.tar.gz) and deploy it:

<pre>
tar xvzf pandora_console-*.tar.gz
sudo cp -Ra pandora_console /var/www/html/
sudo chown -R www-data:www-data /var/www/html/pandora_console
</pre>

**6. Server Installation**

<pre>
tar xvzf pandora_server-*.tar.gz
cd pandora_server
sudo ./pandora_server_installer --install
</pre>

**7. Configuration and additional dependencies.**

The following steps (configuration and dependencies) are common to both Rocky and Ubuntu. Continue reading after the Rocky installation section for the next steps.

#### on Rocky Linux (tested in 9.7)

**1. Preparation and Tools**

Enable the CRB repository (formerly PowerTools) and EPEL, essential on Rocky 9

<pre bash>
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf update -y
sudo dnf install -y wget curl net-tools vim s-nail
</pre>

**2. Apache and PHP 8.2**

<pre bash>
sudo dnf module reset php
sudo dnf module install php:8.2 -y  
sudo dnf install -y httpd php php-gd php-mysqlnd php-mbstring php-xml php-common php-zip php-curl php-snmp php-ldap
</pre>

**3. Server Dependencies**

<pre bash>
sudo dnf install -y make tar git git-lfs rsync nano sed perl-ExtUtils-MakeMaker
sudo dnf install -y nmap \
perl-threads-shared perl-Sys-Syslog perl-DBI perl-DBD-MySQL \
perl-XML-Twig perl-JSON perl-Socket6 perl-ExtUtils \
perl-Net-Telnet perl-Encode "perl-XML-Simple*" "perl-IO-Socket*" \
"perl-Time-modules*" "perl-NetAddr-IP*" "perl-DateTime*" \
perl-open perl-Tie-File perl-Thread-Semaphore perl-Net-Ping
</pre>

**4. Database (MariaDB)**

Install the database server and configure access:

<pre>
sudo dnf install -y mariadb-server
sudo systemctl enable --now mariadb
</pre>

Set the MariaDB **root** password and write it down, you will need it later.

`mysqladmin password`

**5. Console Installation**

Download the console source package (.tar.gz) and deploy it (same applies if you do a git pull)

<pre>
tar xvzf pandora_console-*.tar.gz
sudo cp -Ra pandora_console /var/www/html/
sudo chown -R apache:apache /var/www/html/pandora_console
</pre>

**6. Server Installation**

Download the server source package (.tar.gz) and deploy it (same applies if you do a git pull)

<pre>
tar xvzf pandora_server-*.tar.gz
cd pandora_server
sudo ./pandora_server_installer --install
</pre>

**7. Firewall and SELinux (Key step on Rocky)**

<pre>
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-port=41121/tcp # Tentacle port
sudo firewall-cmd --reload
sudo setenforce 0 # Or configure policies if you prefer to keep it in enforcing mode
</pre>


## Post-configuration (Ubuntu and Rocky)

**Optimized MariaDB configuration**

Add the following lines to the file `/etc/mysql/my.cnf` in the [mysqld] section

<pre>
character-set-server=utf8mb4
skip-character-set-client-handshake
# MariaDB sql optimizations for Pandora Open
max_allowed_packet = 64M
innodb_lock_wait_timeout = 90
innodb_file_per_table
innodb_flush_log_at_trx_commit = 0
innodb_flush_method = O_DIRECT
innodb_log_buffer_size = 16M
innodb_io_capacity = 300
thread_cache_size = 8
thread_stack    = 256K
max_connections = 100
key_buffer_size=4M
read_buffer_size=128K
read_rnd_buffer_size=128K
sort_buffer_size=128K
join_buffer_size=4M
skip-log-bin
sql_mode=""
log-error=/var/log/mysql/error.log
</pre>

On Ubuntu restart the service with `service mariadb restart`, on Rocky use the equivalent command.

**Initial Database Load**

After installing MySQL, create the database, the pandora user, and load the base Pandora Open database.

`mysql -u root -p`

Then from the MariaDB CLI

<pre>
CREATE DATABASE pandora;
CREATE USER 'pandora'@'127.0.0.1' IDENTIFIED BY 'Pandor4!';
GRANT ALL PRIVILEGES ON pandora.* TO 'pandora'@'127.0.0.1';
FLUSH PRIVILEGES;
SET SESSION sql_mode = '';
USE pandora;
SOURCE /var/www/html/pandora_console/pandoradb.sql;
SOURCE /var/www/html/pandora_console/pandoradb_data.sql;
QUIT;
</pre>

**Server configuration file modification**

Use the credentials of the newly created "pandora" user in the server configuration file (./etc/pandora/pandora_server.conf)

<pre>
sed -i -e "s/^dbhost.*/dbhost 127.0.0.1/g" /etc/pandora/pandora_server.conf
sed -i -e "s/^dbname.*/dbname pandora/g" /etc/pandora/pandora_server.conf
sed -i -e "s/^dbuser.*/dbuser pandora/g" /etc/pandora/pandora_server.conf
sed -i -e "s/^dbpass.*/dbpass Pandor4\!/g" /etc/pandora/pandora_server.conf
</pre>

**Creating a configuration file for the console**

Use the credentials of the newly created "pandora" user in the console configuration file (./include/config.php)

```
cat> /var/www/html/pandora_console/include/config.php <<EO_CONFIG_F
<?php
\$config["dbtype"] = "mysql";
\$config["dbname"]="pandora";
\$config["dbuser"]="pandora";
\$config["dbpass"]="Pandor4!";
\$config["dbhost"]="127.0.0.1";
\$config["homedir"]="/var/www/html/pandora_console";
\$config["homeurl"]="/pandora_console";
error_reporting(0);
\$ownDir = dirname(__FILE__) . '/';
include (\$ownDir . "config_process.php");
EO_CONFIG_F
```

Set permissions on Ubuntu

<pre>
chmod 600 /var/www/html/pandora_console/include/config.php
chown -R www-data:www-data /var/www/html/pandora_console
</pre> 

Set permissions on Rocky

<pre>
chmod 600 /var/www/html/pandora_console/include/config.php
chown -R apache:apache /var/www/html/pandora_console
</pre> 

####Installing other dependencies

**Gotty** (required for SSH/Telnet shell)

Required for shell console embedded in the console for SSH/Telnet access to remote devices. You can find the source code in our public repository. It is a modified version of a free project, and we have shared those changes. We propose here the installation using a precompiled binary to simplify installation.

<pre>
cd /opt/pandora/deploy
wget https://firefly.pandorafms.com/pandorafms/utils/gotty_linux_amd64.tar.gz
tar xvzf gotty_linux_amd64.tar.gz
mv gotty /usr/bin/
</pre>

**Chromium** 

Required for attaching graphs by email.

on Ubuntu

`apt-get install chromium-browser `

on Rocky

`yum install chromium-browser `

**Fping path adjustment**

<pre>
rm -f /usr/sbin/fping
ln -s /usr/bin/fping /usr/sbin/fping
</pre>

**PandoraWMIC** 

Required for remote WMI monitoring. You can find the source code in our public repository. It is a modified version of a free project, and we have shared those changes. We propose here the installation using a precompiled binary to simplify installation.

<pre>
curl -O https://firefly.pandorafms.com/pandorafms/utils/bin/wmic
curl -O https://firefly.pandorafms.com/pandorafms/utils/bin/pandorawmic
chmod +x pandorawmic wmic
cp -a wmic /usr/bin/
cp -a pandorawmic /usr/bin/
</pre>

**Starting services**

On Rocky

`sudo systemctl enable --now pandora_server tentacle_serverd`

On Ubuntu

`service pandora_server start`
`service tentacle_serverd start`

If everything went well, your Pandora console should now be running at the following URL:

Web access: http://IP_SERVER/pandora_console/
Credentials: admin / pandora

### Installing the Pandora Open Agent on linux/bsd/unix**

Download the package (or the Github branch)

<pre>
tar xvzf pandora_agent*.tar.gz
cd unix
./pandora_agent_installer --install 
</pre>

You can modify the configuration in /etc/pandora/pandora_agent.conf. You will need to change the address to point to your Pandora server. You can use the configuration parameter "remote_config" and set it to 1 to be able to remotely edit the agent configuration from the console. This way, once installed, the agent can be configured centrally from the console.

To manually launch the agent `/etc/init.d/pandora_agent_unix start`. On different Linux versions the startup scripts may work differently.

The agent package can run on BSD, AIX, Solaris, etc. as long as it has the basic dependencies (perl) installed.
