#Debug / Logs
Para fazer um debug do servidor logSquid, será necessário parar o serviço, e executa-lo manualmente pela linha de comando:

Parar o serviço

Systemd:
```bash
# systemctl stop logsquid_server.service
```

SysVinit / Upstart
```bash
# service logsquid_server stop
```

Executar no modo Debug:
```bash
# logsquid_server -d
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
1483464098 [mysql::StartSession] Username or password is invalid
```