<h1>Procedimento de Instalação do Template Fluig Monitor (zfluigmonitor) para zabbix.<h1>

<h2>Requisitos</h2>
<ul>
<li>Sistema operacional: <b>Linux</b></li>
<li>Versão Zabbix: <b>2.0 ou superior</b></li>
<li>Comandos necessários para o script: <b>curl</b></li>
</ul>
<hr>
<h2>Configuração no Servidor Zabbix (importação de Template)</h2>
Para poder utilizar do Fluig Monitor comece importando o template <a href="https://github.com/rafaelbgil/zfluigmonitor/blob/master/zfluigmonitor-template.xml">zfluigmonitor-template.xml</a> para o servidor zabbix.
<hr>
<h2>Configuração no Cliente Zabbix (servidor a ser monitorado)</h2>
Para que os dados sejam obtidos e extraidos corretamente é necessário que o script <a href="https://github.com/rafaelbgil/zfluigmonitor/blob/master/zfluigmonitor.sh">zfluigmonitor.sh</a> esteja no diretório /bin, ou outro diretório ao qual o usuário zabbix(ou outro usuário que executa o agente do zabbix) tenha as permissões de leitura e execução, o seguinte exemplo poderia ser seguido para evitar problemas.
<ol>
<li>Crie um diretório para abrigar o script <a href="https://github.com/rafaelbgil/zfluigmonitor/blob/master/zfluigmonitor.sh">zfluigmonitor.sh</a> <br\> <code># mkdir -p /usr/loca/zabbix/bin/</code></li>
<li>Copie o script para o diretório <br\> <code># cp zfluigmonitor.sh /usr/loca/zabbix/bin/</code></li>
<li>Edite o script zfluigmonitor.sh alterando a váriavel <b>"SERVIDOR_MONITORADO"</b> para que o mesmo aponte para o seu servidor de forma adequada. <br/> Caso o Fluig esteja configurado para a conexão ser listada em todas as interfaces então o endereço padrão do script (127.0.0.1) deve funcionar normalmente.</li>
<li>Atribua as permissões corretas para o script e o diretório: <br/><code># chmod -R 750 /usr/local/zabbix/bin </code></li>
<li>Edite o arquivo de configuração do agent do zabbix (zabbix_agentd.conf) adicionando a linha:<br/><code>UserParameter=zfluigmonitor[*],/usr/local/zabbix/bin/zfluigmonitor \$1</code></li>
<li>Reinicie o agent do Zabbix no Servidor Cliente</li>
<li>Inclua o template <b>Fluig Monitor</b> no servidor monitorado via interface de administração Zabbix</li>
</ol>
