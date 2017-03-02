#Requisitos e dependências*
### Sistema operacionais suportados:
* Ubuntu 14.04 (Trusty)
* Ubuntu 16.04 (Xenial)
* RHEL/CentOS 7
* Fedora >= 22
* FreeBSD 10.3, 11 / pfSense® 2.3
* Debian 7 (Wheezy)
* Debian 8 (Jessie)

### Requisitos:
* mysql-server >= 5.5 / mariadb-server >= 10.0
 * Se estiver utilizando um banco de dados remoto, é necessário haver permissão no MySQL, e mudar o arquivo de configuração.
  * Permissão apenas para um endereço IP
```sql
      GRANT ALL privileges ON *.* TO ‘usuario’@’ip_do_servidor_do_logsquid’ IDENTIFIED BY ‘senha’;
```
  * Permissão para qualquer endereço IP
```sql
      GRANT ALL privileges ON *.* TO ‘usuario’@’%’ IDENTIFIED BY ‘senha’;
```
  * Editar arquivo my.cnf (Comente a linha bind-address)
```sql
      #bind-address=127.0.0.1
```
### Requisitos para compilação:
* Kit de desenvolvimento (GCC >= 5.3)

### Dependências da instalação:
* libconfuse
* libmysqlclient20 / mariadb-libs
* libgcrypt20 
 * no CentOS é necessário instalar a biblioteca libgcrypt-logsquid que se encontra no repositório do logSquid
* libgpgp-error

### Dependências da compilação:
* libconfuse-dev
* libmysqlclient-dev
* libgcrypt-dev
* libgpg-error-dev

### Hardware Mínimo: 
O servidor consome poucos recursos do Sistema Operacional
* CPU - 1GHz
* Memória RAM - 50MB

_*Em instalações via repositório, as dependências e requisitos são resolvidos automáticamente_