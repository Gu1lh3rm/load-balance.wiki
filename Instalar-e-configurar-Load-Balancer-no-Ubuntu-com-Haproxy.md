# <a href="https://devops.profitbricks.com/tutorials/install-and-configure-haproxy-load-balancer-on-ubuntu-1604/"> Install and Configure HAProxy Load Balancer on Ubuntu 16.04</a>

Instalar e Startar o HAProxy

Instale o pacote do haproxy com o comando:
<pre>
sudo apt-get -y install haproxy
</pre>

Depois verifique a versão
<pre>
haproxy -v 
</pre>

Resposta do servidor:
<pre>
HA-Proxy version 1.6.3 2015/12/25
Copyright 2000-2015 Willy Tarreau <willy@haproxy.org>
</pre>

Você pode encontrar alguns arquivos depois da instalação em:
<pre>
/etc/default/haproxy
/etc/haproxy
/etc/init.d
/etc/logrotate.d/haproxy
/run/haproxy
/usr/sbin
/usr/share/lintian/overrides/haproxy
/var/lib/haproxy
</pre>

Adicione a regra de balanceamento no arquivo haproxy.cfg
<pre>
sudo vi /etc/haproxy/haproxy.cfg
</pre>

Exemplo de utilização, nesse caso o meu backend está na porta 8090, e o meu front está no servidor principal então ele só direciona as requisições dos backend.

<pre>
frontend firstbalance
        bind *:8090
        option forwardfor
        default_backend backends

backend backends
        balance roundrobin
        server backend1 10.10.10.111:8090 check
        server backend2 10.10.10.2:8090 check
        option httpchk
</pre>