# Como trocar o nome de uma máquina linux Ubuntu ou derivados

Troque os nomes dos arquivos hosts como nome desejado
<pre>
sudo nano /etc/hostname
</pre>

No arquivo hosts etc acrescente a seguinte linha: 127.0.0.1	seu_host.lan seu_host
<pre>
sudo nano /etc/hosts
127.0.0.1	seu_host.lan seu_host
</pre>

Você também pode precisar usar a maneira systemd de alterar o nome do host:
<pre>
sudo hostnamectl --static set-hostname seu_host
</pre>

O Ubuntu também incluiu o cloud-init em suas distribuições posteriores, que fornece controle para configurar instâncias de nuvem - incluindo a configuração do nome do host -, mesmo quando você usa todas as opções acima para alterar o nome do host e ele não permanece após uma reinicialização Vale a pena investigar se o cloud-init está instalado. Se é você tem duas opções - ou você pode desativá-lo (depois de fazer o nome do host mudar como acima)
<pre>
sudo touch /etc/cloud/cloud-init.disabled
</pre>