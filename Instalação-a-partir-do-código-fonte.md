#Instalação a partir do código fonte
Verifique as Dependências

###Download do código-fonte:
```bash
$ wget http://repo.logsquid.com/logsquid-2.0.tar.gz
$ tar -xf logsquid-2.0.tar.gz
$ cd logsquid-2.0/
```

###Preparar para compilação:
```bash
$ ./configure CC=gcc-5 --enable-server
ou
$ ./configure CC=gcc-6 --enable-server
```

###Compilar:
```bash
# make
# make install
```

###Criar diretório para o arquivo de configuração:
```bash
# mkdir -p /usr/local/etc/logSquid/
```
###Copiar arquivo de configuração para o diretório:
```bash
# cp /usr/share/logSquid/server/logsquid_server.conf /usr/local/etc/logSquid/logsquid_server.conf
```

###Criar usuário logsquid:
###Ubuntu / Debian:
```bash
# adduser --quiet --system --group --disabled-login --no-create-home --home /noneexistent logsquid
```

###Fedora / CentOS:
```bash
# adduser --system logsquid
```

###Criar diretório de log:
```bash
# mkdir -p /var/log/logSquid/server/
```
###Definir o proprietário dos diretórios para o servidor:
```bash
# chown -R logsquid:logsquid /usr/local/etc/logSquid/
# chown -R logsquid:logsquid /var/log/logSquid/
```

###Copiar arquivo de inicialização:
###Systemd:
```bash
# cp /usr/share/logSquid/server/systemd/logsquid_server.service /lib/systemd/system/logsquid_server.service
# systemctl enable logsquid_server.service
```

###SysVinit / Upstart:
```bash
# cp /usr/share/logSquid/[tipo distribuição]/debian/logsquid_server /etc/init.d/logsquid_server
```

###Linux:
```bash
# update-rc.d logsquid_server defaults
```

###FreeBSD:
```bash
# sysrc logsquid_server_enable=YES
```
_*tipo distribuição_