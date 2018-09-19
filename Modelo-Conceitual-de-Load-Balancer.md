No caso desse modelo foram utilizados 4 servidores.

1 Servidor de Balancemanto de carga com o Front end:
<pre>
Nesse servidor está instalado o Haproxy e o Front End.
Quando é feito alguma requisição é na porta 8080 pelo usuário o Front end é acessado normalmente. 
Caso o Front requisita na porta 8090 o servidor Distribui as requisições entre os servidores configurados no Haproxy.
</pre>

2 Servidores de Backend responsáveis pela comunicação com o banco de dados
<pre>
Esses servidores recebem as requisições do front e fazem o tratamento apontando para o servidor de dados
</pre>
1 Servidor de dados com Postgresql instalado nele
<pre>
Servidor dedicado para o banco de dados
</pre>
![Modelo Conceitual](https://github.com/Gu1lh3rm/load-balance/blob/master/doc/modelo-conceitual.png)