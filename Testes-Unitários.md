<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testes Unitários</h1>
<h2>1. O que é um Teste Unitário?</h2>
<p>Um teste unitário é um código que verifica automaticamente se uma unidade isolada do sistema, como uma função ou módulo, se comporta exatamente como esperado. O teste chama a função com entradas conhecidas e verifica se a saída é a esperada, sem depender de banco de dados, rede ou qualquer serviço externo. Martin Fowler descreve com a metáfora do duende malicioso: um bom conjunto de testes nunca permitiria que um duende causasse algum dano sem que um teste ficasse vermelho. Qualquer modificação incorreta no código é detectada imediatamente pelos testes antes de chegar à produção no Azure.</p>
<h2>2. Por que Usar Testes Unitários?</h2>
<ul>
<li>Detectar bugs cedo: erros encontrados durante o desenvolvimento custam muito menos para corrigir do que erros encontrados em produção no Azure App Service.</li>
<li>Documentação viva: os testes descrevem exatamente o que cada função deve fazer, servindo como documentação sempre atualizada e executável.</li>
<li>Refatoração segura: com testes cobrindo o código, é possível reorganizar e melhorar o código sem medo de quebrar funcionalidades existentes.</li>
<li>Pré-requisito para CI: testes automatizados são a base da Integração Contínua. Sem eles, o pipeline ci.yml não tem como verificar a saúde do código a cada commit.</li>
<li>Confiança no deploy: um pipeline que passa nos testes antes do deploy garante que o Azure App Service receba sempre código funcional.</li>
</ul>
<h2>3. Problemas Reais que Podem Surgir em Cada Camada</h2>
<p>Todas as seis camadas do EnviroSense têm problemas reais que testes unitários podem detectar antes de chegarem à produção.</p>

Camada | Problemas que podem surgir | O que o teste verifica
-- | -- | --
Apresentação — React + Vite | Componente renderiza com dados errados. Gráfico Chart.js não aparece quando deveria. Select de estação não filtra as medições corretamente. | Renderização correta dos componentes, eventos de clique, atualização de estado e exibição condicional de elementos.
Negócio — Node.js + Express | Autenticação falha silenciosamente. Usuário sem permissão acessa rota de admin. Alerta não é disparado mesmo com valor extremo. | Rotas da API, autenticação JWT, validação de dados e controle de acesso por nível de usuário.
Dados Relacional — PostgreSQL | Query retorna campos errados. INSERT salva valor nulo sem avisar. JOIN entre tabelas traz dados de estação errada. | Queries SQL com mocks verificando que os comandos corretos são chamados com os parâmetros esperados.
Dados Não Estruturado — MongoDB | Log salvo com formato incorreto. Sessão não encontrada por erro de chave. Documento retornado sem os campos esperados. | Operações no MongoDB com mocks verificando formato dos documentos salvos e buscas por chave.
Dispositivo — Python simulador | Gera valor fora da faixa do sensor. Publica payload com campo faltando. Não renova o token corretamente ao fazer login. | Geração de valores dentro das faixas corretas por parâmetro, formato do payload MQTT e renovação de token.
Mensageria — MQTT | Payload publicado com uid errado. Parâmetro com nome diferente do esperado pelo receptor. Mensagem perdida sem confirmação. | Publicação com mock do broker verificando uid, nome do parâmetro, valor numérico e confirmação de entrega.
Receptor — Python receptor.py | Valor salvo errado no PostgreSQL. Alerta não escalado para crítico. Estação não encontrada pelo uid. Histórico não registrado. | Detecção do tipo de parâmetro, lógica de escalamento de alertas, verificação dos limites e salvamento no histórico permanente.


<h2>6. Camadas de Maior Impacto quando Falham</h2>
<p>Todas as camadas têm riscos reais, mas duas têm impacto maior quando falham:</p>
<ul>
<li>Negócio (Node.js + Express): concentra autenticação, controle de acesso e lógica de alertas. Um bug aqui afeta todos os usuários do sistema hospedado no Azure App Service simultaneamente.</li>
<li>Receptor (receptor.py): é o coração do fluxo IoT. Um erro no processamento das mensagens MQTT significa medições perdidas ou alertas não disparados no Azure PostgreSQL, comprometendo diretamente a missão do sistema de monitoramento.</li>
</ul>
<p>As demais camadas também devem ser testadas: um bug no simulador pode inundar o banco com valores inválidos, um erro no frontend pode exibir dados de estação errada no Dashboard, e uma falha na camada de dados pode retornar medições de outra estação para o usuário. Testar todas as camadas é a única forma de garantir que o sistema funcione corretamente de ponta a ponta, do sensor ao gráfico no navegador.</p></body></html><!--EndFragment-->
</body>
</html>