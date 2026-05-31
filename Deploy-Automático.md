<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deploy e Arquitetura Azure</h1>
<h2>1. Contexto do Projeto</h2>
<p>O EnviroSense é um sistema IoT de monitoramento meteorológico composto por seis camadas independentes: Apresentação em React, Negócio com Node.js e Express, Dados com PostgreSQL e MongoDB, Dispositivo com o simulador Python, Mensageria via MQTT e Receptor com o receptor.py. Esta arquitetura foi implantada na plataforma Microsoft Azure seguindo o princípio de baixo acoplamento entre camadas.</p>
<h2>2. Baixo Acoplamento — o Princípio Central da Arquitetura</h2>
<p>Baixo acoplamento significa que cada camada do sistema conhece o mínimo possível sobre as outras camadas. Uma camada não sabe como a outra funciona internamente, só sabe como se comunicar com ela por meio de uma interface bem definida. No EnviroSense, esse princípio aparece em cada ponto de comunicação entre as camadas:</p>
<ul>
<li>O frontend React não sabe que o backend usa Node.js. Ele só conhece as rotas da API REST como /medicoes e /alertas. Se o backend fosse trocado, o frontend continuaria funcionando sem alteração.</li>
<li>O backend Node.js não sabe que o banco é PostgreSQL. Ele chama funções como MedicaoModel.buscarRecentes() e o model cuida da query SQL. Trocar o banco exigiria mudar apenas os models.</li>
<li>O simulador Python não sabe que existe um receptor. Ele publica uma mensagem no tópico MQTT e sua responsabilidade termina aí. O receptor pode ser substituído sem que o simulador precise ser alterado.</li>
<li>O receptor não sabe como o frontend exibe os dados. Ele só salva no banco. A forma de exibição é responsabilidade exclusiva do frontend.</li>
</ul>
<p>O resultado prático é que cada camada pode ser desenvolvida, testada, escalada e substituída de forma independente. Uma falha em uma camada não derruba as demais, e uma melhoria em uma camada não exige reescrever as outras.</p>
<h2>3. As 6 Camadas e sua Relação com os Servidores</h2>
<p>A relação entre camadas e servidores é direta: camadas com responsabilidades e padrões de uso diferentes precisam de servidores diferentes. Colocar tudo no mesmo servidor criaria acoplamento de infraestrutura: um pico de uso no banco derrubaria o backend, ou um bug no simulador afetaria o receptor.</p>

Camada | Tecnologia | Serviço Azure | Por que separado
-- | -- | -- | --
Apresentação | React + Vite | App Service (dist/) | Conteúdo estático, sem processamento adicional
Negócio | Node.js + Express | Azure App Service B1 | Processa requisições HTTP e regras de negócio
Dados Relacional | PostgreSQL | Azure PostgreSQL Flexível | Banco dedicado garante isolamento e SLA
Dados Não Estruturado | MongoDB | MongoDB Atlas | Schema flexível para logs e sessões
Dispositivo | Python simulador | Execução local ou VM | Gera carga independente do backend
Mensageria | MQTT | broker.emqx.io | Broker dedicado garante entrega assíncrona
Receptor | Python receptor | Execução local ou VM | Consome fila MQTT e salva no banco


<h2>6. Como a Arquitetura Suporta a Demanda</h2>
<ul>
<li>Escalabilidade horizontal do App Service: o Azure permite adicionar instâncias automaticamente quando CPU ou memória ultrapassam um limiar, distribuindo as requisições entre múltiplas cópias do backend.</li>
<li>Pool de conexões no PostgreSQL: o backend reutiliza conexões abertas ao banco em vez de abrir uma nova a cada requisição, reduzindo o tempo de resposta sob alta carga.</li>
<li>MQTT assíncrono desacopla produção e consumo: o simulador publica medições no broker independentemente do ritmo de processamento do receptor, evitando gargalos.</li>
<li>Frontend estático em CDN: o React compilado pode ser servido por uma CDN Azure, removendo completamente a carga de arquivos estáticos do App Service.</li>
<li>Limpeza automática do histórico: a remoção de medições com mais de 5 minutos mantém o volume de dados controlado, garantindo consultas rápidas mesmo sob alta frequência de escrita.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>