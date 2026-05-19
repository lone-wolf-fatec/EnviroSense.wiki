<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deploy Automático — EnviroSense</h1>
<h2>Infraestrutura e Deploy na Microsoft Azure</h2>
<hr>
<h2>Por que Azure?</h2>
<h3>Órgão Público — Defesa Civil</h3>
<p>A escolha do Microsoft Azure como plataforma de nuvem para o EnviroSense não é por acaso. Para um cliente como a Defesa Civil, órgão público de escala nacional, o Azure oferece vantagens que outras plataformas não entregam com a mesma naturalidade no contexto brasileiro.</p>
<p>O Azure possui datacenter próprio no Brasil, na região Brazil South (São Paulo), o que garante que os dados das estações meteorológicas permanecem em território nacional. Isso é um requisito importante para órgãos públicos brasileiros que precisam cumprir a LGPD (Lei Geral de Proteção de Dados) e normas de soberania de dados governamentais.</p>
<p>Além disso, a Microsoft já possui acordos institucionais consolidados com o governo brasileiro. A maioria dos órgãos públicos já utiliza o ecossistema Microsoft no dia a dia — Windows, Office 365, Teams — o que torna a adoção do Azure uma extensão natural dessa infraestrutura, sem a necessidade de treinamento em uma plataforma completamente nova.</p>
<hr>
<h2>Infraestrutura Utilizada</h2>
<p>Os serviços Azure utilizados no EnviroSense são:</p>
<p><strong>Azure App Service</strong> — hospeda a aplicação backend (Node.js + Express) e serve o frontend (React) como arquivos estáticos. Plano B1 para desenvolvimento, com possibilidade de escalar para B4ms em produção.</p>
<p><strong>Azure Database for PostgreSQL</strong> — armazena todos os dados estruturados do sistema: estações, parâmetros, alertas e usuários. Configurado com backups automáticos e conexão SSL obrigatória.</p>
<p><strong>GitHub Actions</strong> — pipeline de CI/CD que executa testes, build e deploy automaticamente a cada push na branch <code>main</code>.</p>
<hr>
<h2>Passo a Passo — Do Zero ao Deploy</h2>
<h3>ETAPA 1 — Criar a Conta Azure</h3>
<ol>
<li>Acesse <a href="https://portal.azure.com/">portal.azure.com</a></li>
<li>Clique em <strong>"Criar conta gratuita"</strong></li>
<li>Preencha com email e dados pessoais</li>
<li>Informe cartão de crédito (não é cobrado — serve apenas para verificação)</li>
<li>Você recebe <strong>$200 de crédito gratuito</strong> válidos por 30 dias</li>
</ol>
<blockquote>
<p>Não é necessário CNPJ — pessoa física pode usar normalmente.</p>
</blockquote>
<hr>
<h3>ETAPA 2 — Criar o Resource Group</h3>
<p>O Resource Group é uma pasta que agrupa todos os recursos do projeto.</p>
<ol>
<li>No portal Azure, clique em <strong>"Criar um recurso"</strong></li>
<li>Pesquise por <strong>"Resource Group"</strong></li>
<li>Clique em <strong>"Criar"</strong></li>
<li>Preencha:
<ul>
<li><strong>Assinatura:</strong> Azure subscription 1</li>
<li><strong>Nome:</strong> <code>envirosense-rg</code></li>
<li><strong>Região:</strong> Central US (ou Brazil South)</li>
</ul>
</li>
<li>Clique em <strong>"Revisar + criar"</strong> → <strong>"Criar"</strong></li>
</ol>
<hr>
<h3>ETAPA 3 — Criar o Banco de Dados PostgreSQL</h3>
<ol>
<li>No portal Azure, clique em <strong>"Criar um recurso"</strong></li>
<li>Pesquise por <strong>"Azure Database for PostgreSQL"</strong></li>
<li>Selecione <strong>"Servidor Flexível"</strong> → <strong>"Criar"</strong></li>
<li>Preencha:
<ul>
<li><strong>Grupo de recursos:</strong> <code>envirosense-rg</code></li>
<li><strong>Nome do servidor:</strong> <code>envirosense-db</code></li>
<li><strong>Região:</strong> Central US</li>
<li><strong>Versão do PostgreSQL:</strong> 16</li>
<li><strong>Tipo de carga de trabalho:</strong> Desenvolvimento</li>
<li><strong>Nome de usuário admin:</strong> <code>postgres</code></li>
<li><strong>Senha:</strong> sua senha segura</li>
</ul>
</li>
<li>Em <strong>"Rede"</strong>, marque <strong>"Permitir acesso público"</strong></li>
<li>Clique em <strong>"Revisar + criar"</strong> → <strong>"Criar"</strong></li>
</ol>
<p>Aguarde o deploy (cerca de 5 minutos).</p>
<hr>
<h3>ETAPA 4 — Configurar o Firewall do Banco</h3>
<p>Após o banco ser criado:</p>
<ol>
<li>Acesse o recurso <code>envirosense-db</code></li>
<li>No menu esquerdo, clique em <strong>"Rede"</strong> (dentro de Configurações)</li>
<li>Clique em <strong>"Adicionar endereço IP atual do cliente"</strong></li>
<li>Dê o nome <code>MeuPC</code> (ou qualquer nome)</li>
<li>Clique em <strong>"Salvar"</strong></li>
</ol>
<blockquote>
<p>Esta regra permite que sua máquina local acesse o banco durante o desenvolvimento.</p>
</blockquote>
<hr>
<h3>ETAPA 5 — Criar o Banco <code>enviro</code></h3>
<p>Com o banco criado e o firewall configurado, crie o banco de dados da aplicação.</p>
<p><strong>Opção A — Via VS Code (extensão PostgreSQL):</strong></p>
<ol>
<li>Instale a extensão <strong>PostgreSQL</strong> da Microsoft no VS Code</li>
<li>Conecte ao servidor com os dados:
<ul>
<li><strong>Server:</strong> <code>envirosense-db.postgres.database.azure.com</code></li>
<li><strong>User:</strong> <code>postgres</code></li>
<li><strong>Password:</strong> sua senha</li>
<li><strong>Database:</strong> <code>postgres</code></li>
</ul>
</li>
<li>Clique com botão direito no banco <code>postgres</code> → <strong>"New Query"</strong></li>
<li>Execute:</li>
</ol>
<pre><code class="language-sql">CREATE DATABASE enviro;
</code></pre>
<p><strong>Opção B — Via terminal local:</strong></p>
<pre><code class="language-bash">cd backend
node setup.js
</code></pre>
<p>O <code>setup.js</code> cria o banco, todas as tabelas e os usuários padrão automaticamente.</p>
<hr>
<h3>ETAPA 6 — Configurar o <code>.env</code> Local</h3>
<p>Crie ou atualize o arquivo <code>backend/.env</code>:</p>
<pre><code class="language-dotenv">PG_HOST=envirosense-db.postgres.database.azure.com
PG_PORT=5432
PG_USER=postgres
PG_PASSWORD=sua_senha_aqui
PG_DATABASE=enviro

MONGO_URL=mongodb://localhost:27017/enviro

JWT_SECRET=chave_secreta_qualquer

PORT=3001
</code></pre>
<blockquote>
<p>O arquivo <code>.env</code> nunca vai para o GitHub — está no <code>.gitignore</code>.</p>
</blockquote>
<hr>
<h3>ETAPA 7 — Configurar SSL na Conexão com o Banco</h3>
<p>O Azure exige conexão SSL com o PostgreSQL. No arquivo <code>backend/conexao.js</code>, adicione <code>ssl</code>:</p>
<pre><code class="language-javascript">const pool = new Pool({
  host:     process.env.PG_HOST,
  port:     process.env.PG_PORT,
  user:     process.env.PG_USER,
  password: process.env.PG_PASSWORD,
  database: process.env.PG_DATABASE,
  ssl:      { rejectUnauthorized: false }
})
</code></pre>
<hr>
<h3>ETAPA 8 — Criar o App Service</h3>
<ol>
<li>No portal Azure, clique em <strong>"Criar um recurso"</strong></li>
<li>Pesquise por <strong>"Aplicativo Web"</strong> (Web App)</li>
<li>Clique em <strong>"Criar"</strong></li>
<li>Preencha:
<ul>
<li><strong>Grupo de recursos:</strong> <code>envirosense-rg</code></li>
<li><strong>Nome:</strong> <code>envirosense-api</code></li>
<li><strong>Publicar:</strong> Código</li>
<li><strong>Pilha de runtime:</strong> Node 20 LTS</li>
<li><strong>Sistema operacional:</strong> Linux</li>
<li><strong>Região:</strong> Central US</li>
<li><strong>Plano:</strong> B1 Basic (recomendado — evita limite de cota do plano gratuito F1)</li>
</ul>
</li>
<li>Clique em <strong>"Revisar + criar"</strong> → <strong>"Criar"</strong></li>
</ol>
<hr>
<h3>ETAPA 9 — Configurar as Variáveis de Ambiente no App Service</h3>
<ol>
<li>Acesse o recurso <code>envirosense-api</code></li>
<li>No menu esquerdo, clique em <strong>"Configurações"</strong> → <strong>"Variáveis de ambiente"</strong></li>
<li>Clique em <strong>"+ Adicionar"</strong> para cada variável abaixo:</li>
</ol>

Nome | Valor
-- | --
PG_HOST | envirosense-db.postgres.database.azure.com
PG_PORT | 5432
PG_USER | postgres
PG_PASSWORD | sua senha do banco
PG_DATABASE | enviro
JWT_SECRET | chave_secreta_qualquer


<ol start="4">
<li>Clique em <strong>"Aplicar"</strong></li>
</ol>
<blockquote>
<p>Não adicione a variável <code>PORT</code> — o Azure injeta automaticamente.</p>
</blockquote>
<hr>
<h3>ETAPA 10 — Configurar o Comando de Inicialização</h3>
<ol>
<li>No menu esquerdo do <code>envirosense-api</code>, clique em <strong>"Configuração"</strong> → <strong>"Configurações de pilha"</strong></li>
<li>No campo <strong>"Comando de inicialização"</strong>, insira:</li>
</ol>
<pre><code>cd backend &amp;&amp; node server.js
</code></pre>
<ol start="3">
<li>Clique em <strong>"Salvar"</strong></li>
</ol>
<hr>
<h3>ETAPA 11 — Preparar o Código para Produção</h3>
<p><strong><code>backend/server.js</code></strong> — sirva o frontend e use a porta correta:</p>
<pre><code class="language-javascript">require('dotenv').config()
const express           = require('express')
const path              = require('path')
const { conectarMongo } = require('./conexao')

const app   = express()
const PORTA = process.env.PORT || 8080

app.use(require('cors')())
app.use(express.json())

conectarMongo()
  .then(() =&gt; console.log('MongoDB conectado'))
  .catch(erro =&gt; console.log('MongoDB offline:', erro.message))

app.use('/auth',       require('./rotas/auth'))
app.use('/estacoes',   require('./rotas/estacoes'))
app.use('/tipos',      require('./rotas/tipos'))
app.use('/parametros', require('./rotas/parametros'))
app.use('/alertas',    require('./rotas/alertas'))
app.use('/usuarios',   require('./rotas/usuarios'))

// serve o frontend React em produção
app.use(express.static(path.join(__dirname, '../frontend/dist')))
app.get('/{*path}', (req, res) =&gt; {
  res.sendFile(path.join(__dirname, '../frontend/dist/index.html'))
})

app.listen(PORTA, () =&gt; console.log('Servidor rodando na porta ' + PORTA))
</code></pre>
<p><strong><code>backend/package.json</code></strong> — adicione o script <code>start</code>:</p>
<pre><code class="language-json">{
  "name": "envirosense-backend",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js",
    "test": "jest --verbose"
  }
}
</code></pre>
<p><strong><code>frontend/src/App.jsx</code></strong> — use variável de ambiente para a URL da API:</p>
<pre><code class="language-javascript">const BASE = import.meta.env.VITE_API_URL || 'http://localhost:3001'

async function api(rota, metodo, dados) {
  const cabecalho = { 'Authorization': 'Bearer ' + localStorage.getItem('token') }
  if (dados) cabecalho['Content-Type'] = 'application/json'
  const resposta = await fetch(BASE + rota, {
    method:  metodo || 'GET',
    headers: cabecalho,
    body:    dados ? JSON.stringify(dados) : undefined
  })
  return resposta.json()
}
</code></pre>
<hr>
<h3>ETAPA 12 — Configurar o GitHub Actions (CI/CD)</h3>
<p>Crie o arquivo <code>.github/workflows/ci.yml</code> no repositório:</p>
<pre><code class="language-yaml">name: CI — EnviroSense
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  backend:
    name: Backend (Node.js + Express)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do código
        uses: actions/checkout@v4
      - name: Instalar dependências
        working-directory: ./backend
        run: npm install
      - name: Verificar sintaxe
        working-directory: ./backend
        run: node --check server.js
      - name: Testes unitários
        working-directory: ./backend
        run: npm test

  frontend:
    name: Frontend (React + Vite)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do código
        uses: actions/checkout@v4
      - name: Instalar dependências
        working-directory: ./frontend
        run: npm install
      - name: Build do projeto
        working-directory: ./frontend
        env:
          VITE_API_URL: https://envirosense-api-fnaqcgh2gaf4fhcg.centralus-01.azurewebsites.net
        run: npm run build

  deploy:
    name: Deploy no Azure
    runs-on: ubuntu-latest
    needs: [backend, frontend]
    if: github.ref == 'refs/heads/main' &amp;&amp; github.event_name == 'push'
    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Instalar dependências do backend
        working-directory: ./backend
        run: npm install --omit=dev

      - name: Build do frontend
        working-directory: ./frontend
        env:
          VITE_API_URL: https://envirosense-api-fnaqcgh2gaf4fhcg.centralus-01.azurewebsites.net
        run: npm install &amp;&amp; npm run build

      - name: Deploy no Azure Web App
        uses: azure/webapps-deploy@v2
        with:
          app-name: envirosense-api
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: .
</code></pre>
<hr>
<h3>ETAPA 13 — Configurar o Secret do GitHub</h3>
<p>O <code>ci.yml</code> usa <code>secrets.AZURE_WEBAPP_PUBLISH_PROFILE</code> para autenticar com o Azure. Para configurar:</p>
<p><strong>No portal Azure:</strong></p>
<ol>
<li>Acesse <code>envirosense-api</code> → <strong>Visão geral</strong></li>
<li>Clique em <strong>"Baixar o perfil de publicação"</strong></li>
<li>Um arquivo <code>.PublishSettings</code> será baixado — abra no bloco de notas e copie todo o conteúdo</li>
</ol>
<p><strong>No GitHub:</strong></p>
<ol>
<li>Acesse o repositório → <strong>Settings</strong> → <strong>Secrets and variables</strong> → <strong>Actions</strong></li>
<li>Clique em <strong>"New repository secret"</strong></li>
<li>Nome: <code>AZURE_WEBAPP_PUBLISH_PROFILE</code></li>
<li>Valor: cole o conteúdo do arquivo <code>.PublishSettings</code></li>
<li>Clique em <strong>"Add secret"</strong></li>
</ol>
<hr>
<h3>ETAPA 14 — Primeiro Deploy</h3>
<p>Com tudo configurado, faça o primeiro push para a branch <code>main</code>:</p>
<pre><code class="language-bash">git add .
git commit -m "deploy: configuração inicial Azure"
git push origin main
</code></pre>
<p>O GitHub Actions vai executar automaticamente:</p>
<pre><code>✅ Backend (Node.js + Express)   — testes e verificação de sintaxe
✅ Frontend (React + Vite)       — build do React
✅ Deploy no Azure               — envio do código para o App Service
</code></pre>
<p>Acompanhe em: <code>github.com/seu-usuario/EnviroSense/actions</code></p>
<hr>
<h3>ETAPA 15 — Rodar o Setup no Servidor</h3>
<p>Após o primeiro deploy, as tabelas do banco precisam ser criadas no ambiente de produção.</p>
<p>Via <strong>Kudu SSH</strong> (Ferramentas de Desenvolvimento → Ferramentas Avançadas → Ir → SSH):</p>
<pre><code class="language-bash">cd /home/site/wwwroot/backend
node setup.js
</code></pre>
<p>Saída esperada:</p>
<pre><code>Setup concluído!
admin@enviro.com / admin123
publico@enviro.com / publico123
</code></pre>
<hr>
<h2>Resultado Final</h2>
<p>Após todos os passos, o sistema estará disponível em:</p>
<pre><code>https://envirosense-api-fnaqcgh2gaf4fhcg.centralus-01.azurewebsites.net
</code></pre>
<p>Credenciais padrão:</p>
<ul>
<li><strong>Admin:</strong> <code>admin@enviro.com</code> / <code>admin123</code></li>
<li><strong>Público:</strong> <code>publico@enviro.com</code> / <code>publico123</code></li>
</ul>
<p>A cada novo <code>git push</code> na branch <code>main</code>, o deploy acontece automaticamente — sem acesso manual ao servidor, sem downtime, com testes executados antes de cada publicação.</p>
<hr>
<h2>Por que Azure para IoT — Estações Meteorológicas</h2>
<p>As placas físicas instaladas nas estações meteorológicas precisam enviar dados continuamente para o servidor. O Azure oferece dois serviços dedicados para isso:</p>
<p><strong>Azure IoT Hub</strong> — ponto central de comunicação entre as placas físicas e o sistema. Recebe os dados enviados pelos sensores em tempo real, com suporte nativo ao protocolo MQTT, padrão utilizado por dispositivos IoT de baixo consumo. Gerencia milhares de dispositivos simultaneamente, garantindo que nenhuma leitura seja perdida.</p>
<p><strong>Azure IoT Central</strong> — plataforma que permite monitorar e gerenciar todos os dispositivos IoT em um painel unificado. Possibilita visualizar quais estações estão ativas, quais enviaram dados recentemente e configurar alertas automáticos quando um sensor ultrapassa um limite definido.</p>
<p>A integração entre o IoT Hub e o banco de dados PostgreSQL no Azure é nativa — os dados chegam da placa, passam pelo IoT Hub e são armazenados no banco automaticamente.</p>
<hr>
<h2>Como o Azure Dribla a Lotação da Página</h2>
<p>Quando muitos usuários acessam o sistema ao mesmo tempo, três mecanismos trabalham juntos:</p>
<p><strong>1. Escala automática — mais servidores quando precisa</strong></p>
<p>Pense num restaurante. Se chegarem 10 clientes, um garçom dá conta. Se chegarem 200, você chama mais garçons. O Azure detecta que o tráfego aumentou e sobe novas instâncias automaticamente em segundos. Quando o movimento cai, as instâncias extras são desligadas.</p>
<p><strong>2. Load Balancer — distribui o fluxo</strong></p>
<p>Imagine uma fila de banco com 300 pessoas e só um caixa aberto — tudo trava. O Load Balancer é o gerente que abre vários caixas e distribui as pessoas entre eles. Cada servidor recebe só uma fatia do tráfego total.</p>
<p><strong>3. CPU mais potente — resolve o gargalo identificado</strong></p>
<p>O Azure App Service B4ms tem 4 vCPUs e 16 GB de RAM — capacidade suficiente para absorver picos de acesso durante eventos climáticos extremos, justamente quando o sistema mais precisa estar no ar para a Defesa Civil.</p>
<hr>
<h2>Rede e Segurança</h2>
<p><strong>Sub-rede pública</strong> — onde ficam as instâncias do frontend e do backend expostas à internet. Todo tráfego passa pelo Azure Load Balancer, que filtra e distribui as requisições.</p>
<p><strong>Sub-rede privada</strong> — onde ficam os bancos de dados. Nenhum banco é acessível diretamente pela internet. Somente o backend se comunica com o banco, por rotas internas da rede Azure.</p>
<p><strong>HTTPS obrigatório</strong> — todo tráfego HTTP é redirecionado para HTTPS com certificado SSL gerenciado automaticamente pelo Azure App Service.</p>
<p><strong>Controle de acesso</strong> — credenciais sensíveis (senhas de banco, tokens de API, chave JWT) são armazenadas como variáveis de ambiente no App Service, nunca no código ou no repositório.</p></body></html><!--EndFragment-->
</body>
</html># Deploy Automático — EnviroSense
## Infraestrutura e Deploy na Microsoft Azure

---

## Por que Azure?

### Órgão Público — Defesa Civil

A escolha do Microsoft Azure como plataforma de nuvem para o EnviroSense não é por acaso. Para um cliente como a Defesa Civil, órgão público de escala nacional, o Azure oferece vantagens que outras plataformas não entregam com a mesma naturalidade no contexto brasileiro.

O Azure possui datacenter próprio no Brasil, na região Brazil South (São Paulo), o que garante que os dados das estações meteorológicas permanecem em território nacional. Isso é um requisito importante para órgãos públicos brasileiros que precisam cumprir a LGPD (Lei Geral de Proteção de Dados) e normas de soberania de dados governamentais.

Além disso, a Microsoft já possui acordos institucionais consolidados com o governo brasileiro. A maioria dos órgãos públicos já utiliza o ecossistema Microsoft no dia a dia — Windows, Office 365, Teams — o que torna a adoção do Azure uma extensão natural dessa infraestrutura, sem a necessidade de treinamento em uma plataforma completamente nova.

---

## Infraestrutura Utilizada

Os serviços Azure utilizados no EnviroSense são:

**Azure App Service** — hospeda a aplicação backend (Node.js + Express) e serve o frontend (React) como arquivos estáticos. Plano B1 para desenvolvimento, com possibilidade de escalar para B4ms em produção.

**Azure Database for PostgreSQL** — armazena todos os dados estruturados do sistema: estações, parâmetros, alertas e usuários. Configurado com backups automáticos e conexão SSL obrigatória.

**GitHub Actions** — pipeline de CI/CD que executa testes, build e deploy automaticamente a cada push na branch `main`.

---

## Passo a Passo — Do Zero ao Deploy

### ETAPA 1 — Criar a Conta Azure

1. Acesse [[portal.azure.com](https://portal.azure.com/)](https://portal.azure.com)
2. Clique em **"Criar conta gratuita"**
3. Preencha com email e dados pessoais
4. Informe cartão de crédito (não é cobrado — serve apenas para verificação)
5. Você recebe **$200 de crédito gratuito** válidos por 30 dias

> Não é necessário CNPJ — pessoa física pode usar normalmente.

---

### ETAPA 2 — Criar o Resource Group

O Resource Group é uma pasta que agrupa todos os recursos do projeto.

1. No portal Azure, clique em **"Criar um recurso"**
2. Pesquise por **"Resource Group"**
3. Clique em **"Criar"**
4. Preencha:
   - **Assinatura:** Azure subscription 1
   - **Nome:** `envirosense-rg`
   - **Região:** Central US (ou Brazil South)
5. Clique em **"Revisar + criar"** → **"Criar"**

---

### ETAPA 3 — Criar o Banco de Dados PostgreSQL

1. No portal Azure, clique em **"Criar um recurso"**
2. Pesquise por **"Azure Database for PostgreSQL"**
3. Selecione **"Servidor Flexível"** → **"Criar"**
4. Preencha:
   - **Grupo de recursos:** `envirosense-rg`
   - **Nome do servidor:** `envirosense-db`
   - **Região:** Central US
   - **Versão do PostgreSQL:** 16
   - **Tipo de carga de trabalho:** Desenvolvimento
   - **Nome de usuário admin:** `postgres`
   - **Senha:** sua senha segura
5. Em **"Rede"**, marque **"Permitir acesso público"**
6. Clique em **"Revisar + criar"** → **"Criar"**

Aguarde o deploy (cerca de 5 minutos).

---

### ETAPA 4 — Configurar o Firewall do Banco

Após o banco ser criado:

1. Acesse o recurso `envirosense-db`
2. No menu esquerdo, clique em **"Rede"** (dentro de Configurações)
3. Clique em **"Adicionar endereço IP atual do cliente"**
4. Dê o nome `MeuPC` (ou qualquer nome)
5. Clique em **"Salvar"**

> Esta regra permite que sua máquina local acesse o banco durante o desenvolvimento.

---

### ETAPA 5 — Criar o Banco `enviro`

Com o banco criado e o firewall configurado, crie o banco de dados da aplicação.

**Opção A — Via VS Code (extensão PostgreSQL):**

1. Instale a extensão **PostgreSQL** da Microsoft no VS Code
2. Conecte ao servidor com os dados:
   - **Server:** `envirosense-db.postgres.database.azure.com`
   - **User:** `postgres`
   - **Password:** sua senha
   - **Database:** `postgres`
3. Clique com botão direito no banco `postgres` → **"New Query"**
4. Execute:

```sql
CREATE DATABASE enviro;
```

**Opção B — Via terminal local:**

```bash
cd backend
node setup.js
```

O `setup.js` cria o banco, todas as tabelas e os usuários padrão automaticamente.

---

### ETAPA 6 — Configurar o `.env` Local

Crie ou atualize o arquivo `backend/.env`:

```dotenv
PG_HOST=envirosense-db.postgres.database.azure.com
PG_PORT=5432
PG_USER=postgres
PG_PASSWORD=sua_senha_aqui
PG_DATABASE=enviro

MONGO_URL=mongodb://localhost:27017/enviro

JWT_SECRET=chave_secreta_qualquer

PORT=3001
```

> O arquivo `.env` nunca vai para o GitHub — está no `.gitignore`.

---

### ETAPA 7 — Configurar SSL na Conexão com o Banco

O Azure exige conexão SSL com o PostgreSQL. No arquivo `backend/conexao.js`, adicione `ssl`:

```javascript
const pool = new Pool({
  host:     process.env.PG_HOST,
  port:     process.env.PG_PORT,
  user:     process.env.PG_USER,
  password: process.env.PG_PASSWORD,
  database: process.env.PG_DATABASE,
  ssl:      { rejectUnauthorized: false }
})
```

---

### ETAPA 8 — Criar o App Service

1. No portal Azure, clique em **"Criar um recurso"**
2. Pesquise por **"Aplicativo Web"** (Web App)
3. Clique em **"Criar"**
4. Preencha:
   - **Grupo de recursos:** `envirosense-rg`
   - **Nome:** `envirosense-api`
   - **Publicar:** Código
   - **Pilha de runtime:** Node 20 LTS
   - **Sistema operacional:** Linux
   - **Região:** Central US
   - **Plano:** B1 Basic (recomendado — evita limite de cota do plano gratuito F1)
5. Clique em **"Revisar + criar"** → **"Criar"**

---

### ETAPA 9 — Configurar as Variáveis de Ambiente no App Service

1. Acesse o recurso `envirosense-api`
2. No menu esquerdo, clique em **"Configurações"** → **"Variáveis de ambiente"**
3. Clique em **"+ Adicionar"** para cada variável abaixo:

| Nome | Valor |
|------|-------|
| `PG_HOST` | `envirosense-db.postgres.database.azure.com` |
| `PG_PORT` | `5432` |
| `PG_USER` | `postgres` |
| `PG_PASSWORD` | sua senha do banco |
| `PG_DATABASE` | `enviro` |
| `JWT_SECRET` | `chave_secreta_qualquer` |

4. Clique em **"Aplicar"**

> Não adicione a variável `PORT` — o Azure injeta automaticamente.

---

### ETAPA 10 — Configurar o Comando de Inicialização

1. No menu esquerdo do `envirosense-api`, clique em **"Configuração"** → **"Configurações de pilha"**
2. No campo **"Comando de inicialização"**, insira:

```
cd backend && node server.js
```

3. Clique em **"Salvar"**

---

### ETAPA 11 — Preparar o Código para Produção

**`backend/server.js`** — sirva o frontend e use a porta correta:

```javascript
require('dotenv').config()
const express           = require('express')
const path              = require('path')
const { conectarMongo } = require('./conexao')

const app   = express()
const PORTA = process.env.PORT || 8080

app.use(require('cors')())
app.use(express.json())

conectarMongo()
  .then(() => console.log('MongoDB conectado'))
  .catch(erro => console.log('MongoDB offline:', erro.message))

app.use('/auth',       require('./rotas/auth'))
app.use('/estacoes',   require('./rotas/estacoes'))
app.use('/tipos',      require('./rotas/tipos'))
app.use('/parametros', require('./rotas/parametros'))
app.use('/alertas',    require('./rotas/alertas'))
app.use('/usuarios',   require('./rotas/usuarios'))

// serve o frontend React em produção
app.use(express.static(path.join(__dirname, '../frontend/dist')))
app.get('/{*path}', (req, res) => {
  res.sendFile(path.join(__dirname, '../frontend/dist/index.html'))
})

app.listen(PORTA, () => console.log('Servidor rodando na porta ' + PORTA))
```

**`backend/package.json`** — adicione o script `start`:

```json
{
  "name": "envirosense-backend",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js",
    "test": "jest --verbose"
  }
}
```

**`frontend/src/App.jsx`** — use variável de ambiente para a URL da API:

```javascript
const BASE = import.meta.env.VITE_API_URL || 'http://localhost:3001'

async function api(rota, metodo, dados) {
  const cabecalho = { 'Authorization': 'Bearer ' + localStorage.getItem('token') }
  if (dados) cabecalho['Content-Type'] = 'application/json'
  const resposta = await fetch(BASE + rota, {
    method:  metodo || 'GET',
    headers: cabecalho,
    body:    dados ? JSON.stringify(dados) : undefined
  })
  return resposta.json()
}
```

---

### ETAPA 12 — Configurar o GitHub Actions (CI/CD)

Crie o arquivo `.github/workflows/ci.yml` no repositório:

```yaml
name: CI — EnviroSense
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  backend:
    name: Backend (Node.js + Express)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do código
        uses: actions/checkout@v4
      - name: Instalar dependências
        working-directory: ./backend
        run: npm install
      - name: Verificar sintaxe
        working-directory: ./backend
        run: node --check server.js
      - name: Testes unitários
        working-directory: ./backend
        run: npm test

  frontend:
    name: Frontend (React + Vite)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do código
        uses: actions/checkout@v4
      - name: Instalar dependências
        working-directory: ./frontend
        run: npm install
      - name: Build do projeto
        working-directory: ./frontend
        env:
          VITE_API_URL: https://envirosense-api-fnaqcgh2gaf4fhcg.centralus-01.azurewebsites.net
        run: npm run build

  deploy:
    name: Deploy no Azure
    runs-on: ubuntu-latest
    needs: [backend, frontend]
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Instalar dependências do backend
        working-directory: ./backend
        run: npm install --omit=dev

      - name: Build do frontend
        working-directory: ./frontend
        env:
          VITE_API_URL: https://envirosense-api-fnaqcgh2gaf4fhcg.centralus-01.azurewebsites.net
        run: npm install && npm run build

      - name: Deploy no Azure Web App
        uses: azure/webapps-deploy@v2
        with:
          app-name: envirosense-api
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: .
```

---

### ETAPA 13 — Configurar o Secret do GitHub

O `ci.yml` usa `secrets.AZURE_WEBAPP_PUBLISH_PROFILE` para autenticar com o Azure. Para configurar:

**No portal Azure:**
1. Acesse `envirosense-api` → **Visão geral**
2. Clique em **"Baixar o perfil de publicação"**
3. Um arquivo `.PublishSettings` será baixado — abra no bloco de notas e copie todo o conteúdo

**No GitHub:**
1. Acesse o repositório → **Settings** → **Secrets and variables** → **Actions**
2. Clique em **"New repository secret"**
3. Nome: `AZURE_WEBAPP_PUBLISH_PROFILE`
4. Valor: cole o conteúdo do arquivo `.PublishSettings`
5. Clique em **"Add secret"**

---

### ETAPA 14 — Primeiro Deploy

Com tudo configurado, faça o primeiro push para a branch `main`:

```bash
git add .
git commit -m "deploy: configuração inicial Azure"
git push origin main
```

O GitHub Actions vai executar automaticamente:

```
✅ Backend (Node.js + Express)   — testes e verificação de sintaxe
✅ Frontend (React + Vite)       — build do React
✅ Deploy no Azure               — envio do código para o App Service
```

Acompanhe em: `github.com/seu-usuario/EnviroSense/actions`

---

### ETAPA 15 — Rodar o Setup no Servidor

Após o primeiro deploy, as tabelas do banco precisam ser criadas no ambiente de produção.

Via **Kudu SSH** (Ferramentas de Desenvolvimento → Ferramentas Avançadas → Ir → SSH):

```bash
cd /home/site/wwwroot/backend
node setup.js
```

Saída esperada:
```
Setup concluído!
admin@enviro.com / admin123
publico@enviro.com / publico123
```

---

## Resultado Final

Após todos os passos, o sistema estará disponível em:

```
https://envirosense-api-fnaqcgh2gaf4fhcg.centralus-01.azurewebsites.net
```

Credenciais padrão:
- **Admin:** `admin@enviro.com` / `admin123`
- **Público:** `publico@enviro.com` / `publico123`

A cada novo `git push` na branch `main`, o deploy acontece automaticamente — sem acesso manual ao servidor, sem downtime, com testes executados antes de cada publicação.

---

## Por que Azure para IoT — Estações Meteorológicas

As placas físicas instaladas nas estações meteorológicas precisam enviar dados continuamente para o servidor. O Azure oferece dois serviços dedicados para isso:

**Azure IoT Hub** — ponto central de comunicação entre as placas físicas e o sistema. Recebe os dados enviados pelos sensores em tempo real, com suporte nativo ao protocolo MQTT, padrão utilizado por dispositivos IoT de baixo consumo. Gerencia milhares de dispositivos simultaneamente, garantindo que nenhuma leitura seja perdida.

**Azure IoT Central** — plataforma que permite monitorar e gerenciar todos os dispositivos IoT em um painel unificado. Possibilita visualizar quais estações estão ativas, quais enviaram dados recentemente e configurar alertas automáticos quando um sensor ultrapassa um limite definido.

A integração entre o IoT Hub e o banco de dados PostgreSQL no Azure é nativa — os dados chegam da placa, passam pelo IoT Hub e são armazenados no banco automaticamente.

---

## Como o Azure Dribla a Lotação da Página

Quando muitos usuários acessam o sistema ao mesmo tempo, três mecanismos trabalham juntos:

**1. Escala automática — mais servidores quando precisa**

Pense num restaurante. Se chegarem 10 clientes, um garçom dá conta. Se chegarem 200, você chama mais garçons. O Azure detecta que o tráfego aumentou e sobe novas instâncias automaticamente em segundos. Quando o movimento cai, as instâncias extras são desligadas.

**2. Load Balancer — distribui o fluxo**

Imagine uma fila de banco com 300 pessoas e só um caixa aberto — tudo trava. O Load Balancer é o gerente que abre vários caixas e distribui as pessoas entre eles. Cada servidor recebe só uma fatia do tráfego total.

**3. CPU mais potente — resolve o gargalo identificado**

O Azure App Service B4ms tem 4 vCPUs e 16 GB de RAM — capacidade suficiente para absorver picos de acesso durante eventos climáticos extremos, justamente quando o sistema mais precisa estar no ar para a Defesa Civil.

---

## Rede e Segurança

**Sub-rede pública** — onde ficam as instâncias do frontend e do backend expostas à internet. Todo tráfego passa pelo Azure Load Balancer, que filtra e distribui as requisições.

**Sub-rede privada** — onde ficam os bancos de dados. Nenhum banco é acessível diretamente pela internet. Somente o backend se comunica com o banco, por rotas internas da rede Azure.

**HTTPS obrigatório** — todo tráfego HTTP é redirecionado para HTTPS com certificado SSL gerenciado automaticamente pelo Azure App Service.

**Controle de acesso** — credenciais sensíveis (senhas de banco, tokens de API, chave JWT) são armazenadas como variáveis de ambiente no App Service, nunca no código ou no repositório.