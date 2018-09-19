# Instalar e configurar o postgresql

Instalação:
<pre>
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
</pre>

Edite o arquivo postgresql.conf em:
<pre>
/etc/postgresql/x.x/main
nano postgresql.conf
</pre>

Neste arquivo, deve ser editado e descomentada a linha listen_addresses = 'localhost' somente uma linha, procure por este parâmetro e troque por: 
<pre>
listen_addresses = '*' 
</pre>

Edite o arquivo pg_hba.conf
Adicione a seguinte linha: 
<pre>
# Allow replication connections from localhost, by a user with the
host    all             all             0.0.0.0/0               md5
</pre>

Pronto, agora é só restartar o PostgreSQL:
<pre>
/etc/init.d/postgresql-8.4 restart
</pre>