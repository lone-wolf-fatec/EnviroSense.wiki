<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>O que são testes unitários</h2>
<p>Testes unitários verificam funções isoladas do sistema — sem banco de dados, sem servidor, sem frontend. Cada teste chama uma função com um valor de entrada e verifica se o resultado é o esperado.</p>
<p>No EnviroSense, os testes verificam as <strong>regras de negócio</strong> — as decisões que o código toma para garantir que os dados das estações meteorológicas sejam válidos e consistentes.</p>
<hr>
<h2>Por que testar regras de negócio</h2>
<p>Imagine que a Defesa Civil recebe um alerta com severidade inválida, ou que um sensor envia uma leitura com fator zero — o sistema calcularia valores incorretos e poderia gerar alertas falsos em situações críticas.</p>
<p>Os testes garantem que essas situações são bloqueadas antes de chegar ao banco de dados — e que qualquer alteração futura no código que quebre essas regras seja detectada automaticamente pelo CI.</p>
<hr>
<h2>Estrutura dos arquivos</h2>
<pre><code>backend/
├── regras/
│   ├── calculos.js     ← regra de cálculo das medições
│   ├── tipos.js        ← regras de validação dos tipos de parâmetro
│   ├── parametros.js   ← regras de vinculação de tipos às estações
│   ├── alertas.js      ← regras de disparo e validação de alertas
│   ├── usuarios.js     ← regras de controle de acesso de usuários
│   └── auth.js         ← regras de autenticação JWT
└── tests/
    ├── task01_login.test.js
    ├── task02_usuarios.test.js
    ├── task04_estacoes.test.js
    └── task12_alertas.test.js
</code></pre>
<p>A pasta <code>regras/</code> contém as funções com as regras de negócio. A pasta <code>tests/</code> contém os testes organizados por história de usuário do backlog.</p>
<hr>
<h2>Como rodar os testes</h2>
<pre><code class="language-bash">cd backend
npm install
npm test
</code></pre>
<p>O resultado esperado:</p>
<pre><code>PASS tests/task01_login.test.js
PASS tests/task02_usuarios.test.js
PASS tests/task04_estacoes.test.js
PASS tests/task12_alertas.test.js

Tests: 20 passed, 20 total
</code></pre>
<hr>
<h2>Os 20 testes organizados por task</h2>
<h3>Task 01 — Login com JWT</h3>
<p><em>Como administrador, quero fazer login com e-mail e senha</em></p>

# | Teste | O que verifica
-- | -- | --
18 | token expirado lança erro | token inválido retorna 401
19 | público não pode fazer ação de admin | nível público bloqueado
20 | senha errada lança erro | autenticação incorreta bloqueada


<hr>
<h2>Por que esses testes foram escolhidos</h2>
<p><strong>Cálculo de medição (testes 1 a 4)</strong> — é a regra mais crítica do sistema. Se o fator for zero ou o resultado for inválido, todos os dados das estações ficam comprometidos. A Defesa Civil tomaria decisões com base em valores errados.</p>
<p><strong>Tipos e Parâmetros (testes 5 a 10)</strong> — garantem que os tipos de parâmetro cadastrados são válidos antes de chegarem ao banco, e que a mesma combinação de estação e tipo não seja duplicada.</p>
<p><strong>Alertas (testes 11 a 13)</strong> — garantem que alertas só sejam criados com severidade válida, sempre vinculados a uma estação, e que alertas já resolvidos não continuem disparando.</p>
<p><strong>Usuários e Auth (testes 14 a 20)</strong> — protegem o controle de acesso: nível inválido, exclusão do próprio usuário e do admin principal são bloqueados, e tokens inválidos ou expirados são rejeitados.</p>
<hr>
<h2>Integração com o CI</h2>
<p>Os testes rodam automaticamente a cada push na branch <code>main</code> via <strong>GitHub Actions</strong>. O arquivo <code>.github/workflows/ci.yml</code> executa <code>npm test</code> no backend antes de fazer o deploy no Azure.</p>
<p>Se qualquer regra de negócio for quebrada por uma alteração no código, o CI falha e bloqueia o deploy — o site em produção nunca recebe código com regras violadas.</p>
<pre><code>push na main
    ↓
GitHub Actions
    ↓
npm test → 20 testes passam ✅
    ↓
deploy no Azure ✅
</code></pre>
<hr>
<p><em>EnviroSense · Fatec São José dos Campos · DSM 4º Semestre · 2026-1</em></p></body></html><!--EndFragment-->
</body>
</html>