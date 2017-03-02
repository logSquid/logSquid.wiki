#Servidor
Recebe os log's do(s) agente(s) e armazena-os no banco de dados.

É possíver determinar os agentes que poderão enviar os log's para o servidor no arquivo de configuração. 
Para configurar o banco de dados e a interface gráfica utilize o binário logsquid_config.

Guia rápido
* Instalar o servidor a partir do repositório
* Configurar o servidor
* Usar o logsquid_config para:
 * Criar o banco de dados
```yaml
      $ logsquid_config --create-database logSquid
```
 * Criar as tabelas
```yaml
      $ logsquid_config --create-table all
```
 * Iniciar o servidor
```yaml
      # systemctl start logsquid_server.service
        ou
      # service logsquid_server start
```

Se instalar o servidor e agente no mesmo sistema operacional, será necessário fazer os seguintes passos:
* Criar nova pasta de log para o servidor
```yaml
      # mkdir -p /var/log/logSquid-server/server/
```
* Adicionar o caminho da nova pasta de log no arquivo de configuração do servidor (/usr/local/etc/logSquid/logsquid_server.conf):
```yaml
      PathLog = '/var/log/logSquid-server/'
```
* Definir proprietário da nova pasta de log para o usuário logsquid:
```yaml
      # chown -R logsquid:logsquid /var/log/logSquid-server/
```