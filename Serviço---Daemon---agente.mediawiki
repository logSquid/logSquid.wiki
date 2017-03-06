= Serviço / Daemon =
O agente do logSquid possui serviços tanto para o Daemon Init Systemd ou SysVinit / Upstart.

Na instalação do pacote a partir do repositório, é selecionado automaticamente o método mais adequado. 
Na instalação do pacote a partir do código fonte, é necessário indicar o serviço para o respectivo Daemon Init.

No diretório /usr/share/logSquid/agent/ se encontra todos os serviços disponíveis por distribuições.

Distribuições:
{|
|debian || Distribuições baseadas no Debian ||-
|rdht || Distribuições baseadas no RedHat ||-
|freebsd || Distribuições baseadas no FreeBSD ||-
|systemd || Para qualquer distribuição que utilize o Systemd como daemon init ||-
|}

=== Systemd ===
Copiar arquivo:
```bash
# cp /usr/share/logSquid/server/systemd/logsquid_agent.service /lib/systemd/system/logsquid_agent.service
```

Habilitar:
```bash
# systemctl enable logsquid_agent.service
```

Desabilitar:
```bash
# systemctl disable logsquid_agent.service
```

Iniciar:
```bash
# systemctl start logsquid_agent.service
```

Parar:
```bash
# systemctl stop logsquid_agent.service
```

Reiniciar:
```bash
# systemctl restart logsquid_agent.service
```

=== SysVinit / Upstart ===
Copiar arquivo:
```bash
# cp /usr/share/logSquid/agent/[distribuição]/logsquid_agent /etc/init.d/logsquid_agent
```

Habilitar:

Linux:
```bash
# update-rc.d logsquid_agent defaults
```

FreeBSD:
```bash
# sysrc logsquid_agent=YES
```

Desabilitar: 

Linux:
```bash
# update-rc.d -f logsquid_agent remove
```

FreeBSD:
```bash
# sysrc logsquid_agent=NO
```

Iniciar:
```bash
# service logsquid_agent start
```

Parar:
```bash
# service logsquid_agent stop
```

Reiniciar:
```bash
# service logsquid_agent restart
```