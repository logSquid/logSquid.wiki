#Debug / Logs
Para fazer um debug do agente logSquid, será necessário parar o serviço, e executa-lo manualmente pela linha de comando:

Parar o serviço

Systemd:
```bash
# systemctl stop logsquid_agent.service
```

SysVinit / Upstart
```bash
# service logsquid_agent stop
```

Executar no modo Debug:
```bash
# logsquid_agent -d
```

####Visualizar os log's do modo Debug (abra outro terminal):
```bash
$ tail -f /var/logs/logSquid/debug.log
```

Visualizar os log's de erro:
```bash
$ tail -f /var/logs/logSquid/error.log
```

Tanto nos log's do modo Debug quanto os log's de erro, possuem a seguinte estrutura:
```bash
[Timestamp] [Módulo::Função] [Mensagem]
```

Ex.:
```bash
1483618275 [agent::*waitResponse] Connection closed or refused
```