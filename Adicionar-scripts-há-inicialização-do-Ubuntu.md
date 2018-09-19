# Adicionar scripts há inicialização do Ubuntu

Crie um script shell, o mesmo deve conter alguns comentários nas primeiras linhas:
<pre>
#!/bin/bash
### BEGIN INIT INFO
# Provides: start-angularjs-backendd
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: My start backend script 
# Description: Enable service provided by daemon.
### END INIT INFO

/home/server/servidores/angularjs-backend/startup.sh -l
</pre>

Ubuntu e outras distribuições baseadas no Debian. Para adicionar um script na inicialização do sistema, basta criar o script e copiá-lo para a pasta /etc/init.d/:
<pre>
sudo cp seu_script.sh /etc/init.d
</pre>

Após isto, é necessário dar permissões de execução para o script:
<pre>
sudo chmod +x /etc/init.d/seu_script.sh
</pre>

Por fim, basta digitar o comando:
<pre>
sudo update-rc.d seu_script.sh defaults
</pre>

Pronto! Agora toda vez que seu sistema iniciar, seu script será executado.