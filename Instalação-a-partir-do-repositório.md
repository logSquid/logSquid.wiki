#Instalação a partir do repositório
O logSquid é distribuído sob a arquitetura 64-bit a partir do repositório. 

Se desejar instalar em 32-bit consulte a instalação a partir do código-fonte.

##Ubuntu / Debian
```bash
# wget -q "http://repo.logsquid.com/deb/dev/keyFile" -O- | apt-key add -
# wget http://repo.logsquid.com/deb/logSquid-dev.list -O /etc/apt/sources.list.d/logSquid-dev.list
# apt-get update
# apt-get install logsquid-server
```

##CentOS
```bash
# yum install libgcrypt-logsquid
```

##Fedora / CentOS
```bash
# wget http://repo.logsquid.com/rpm/logSquid-dev.repo -O /etc/yum.repos.d/logSquid-dev.repo
# yum clean all
# yum install logsquid-server
ou
# dnf clean all
# dnf install logsquid-server
```

##FreeBSD / pfSense®
```bash
# mkdir -p /usr/local/etc/pkg/repos
# fetch http://repo.logsquid.com/pkg/logSquid-dev.conf -o /usr/local/etc/pkg/repos/logSquid-dev.conf
# pkg update
# pkg install logsquid-server
```
