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
$ ./configure CC=gcc-5 --enable-agent
ou
$ ./configure CC=gcc-6 --enable-agent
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
# cp /usr/share/logSquid/agent/logsquid_agent.conf /usr/local/etc/logSquid/logsquid_agent.conf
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
# mkdir -p /var/log/logSquid/agent/
```
###Definir o proprietário dos diretórios para o servidor:
```bash
# chown -R logsquid:logsquid /usr/local/etc/logSquid/
# chown -R logsquid:logsquid /var/log/logSquid/
```

###Copiar arquivo de inicialização:
###Systemd:
```bash
# cp /usr/share/logSquid/agent/systemd/logsquid_agent.service /lib/systemd/system/logsquid_agent.service
# systemctl enable logsquid_agent.service
```

###SysVinit / Upstart:
```bash
# cp /usr/share/logSquid/[tipo distribuição]/debian/logsquid_agent /etc/init.d/logsquid_agent
```

###Linux:
```bash
# update-rc.d logsquid_agent defaults
```

###FreeBSD:
```bash
# sysrc logsquid_agent_enable=YES
```
_*tipo distribuição_