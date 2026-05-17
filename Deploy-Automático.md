# Infraestrutura e Deploy — EnviroSense

## Por que Azure?

### Órgão Público — Defesa Civil

A escolha do Microsoft Azure como plataforma de nuvem para o EnviroSense não é por acaso. Para um cliente como a Defesa Civil, órgão público de escala nacional, o Azure oferece vantagens que outras plataformas não entregam com a mesma naturalidade no contexto brasileiro.

O Azure possui datacenter próprio no Brasil, na região **Brazil South (São Paulo)**, o que garante que os dados das estações meteorológicas permanecem em território nacional. Isso é um requisito importante para órgãos públicos brasileiros que precisam cumprir a **LGPD (Lei Geral de Proteção de Dados)** e normas de soberania de dados governamentais.

Além disso, a Microsoft já possui acordos institucionais consolidados com o governo brasileiro. A maioria dos órgãos públicos já utiliza o ecossistema Microsoft no dia a dia — Windows, Office 365, Teams — o que torna a adoção do Azure uma extensão natural dessa infraestrutura, sem a necessidade de treinamento em uma plataforma completamente nova.

---

### Azure para IoT — Estações Meteorológicas

O Azure é reconhecido mundialmente como uma das plataformas mais completas para projetos de **IoT (Internet das Coisas)**, e o EnviroSense se beneficia diretamente disso.

As placas físicas instaladas nas estações meteorológicas precisam enviar dados de temperatura, umidade, pressão, chuva e vento continuamente para o servidor. O Azure oferece dois serviços dedicados para isso:

**Azure IoT Hub** — é o ponto central de comunicação entre as placas físicas e o sistema. Ele recebe os dados enviados pelos sensores em tempo real, com suporte nativo ao protocolo **MQTT**, que é o padrão utilizado por dispositivos IoT de baixo consumo como as placas das estações. O IoT Hub consegue gerenciar milhares de dispositivos simultaneamente, garantindo que nenhuma leitura seja perdida mesmo em picos de envio.

**Azure IoT Central** — plataforma que permite monitorar e gerenciar todos os dispositivos IoT em um painel unificado, sem necessidade de código adicional. É possível visualizar quais estações estão ativas, quais enviaram dados recentemente e configurar alertas automáticos quando um sensor ultrapassa um limite definido — exatamente o que o sistema de alertas do EnviroSense precisa.

A integração entre o IoT Hub e o banco de dados (PostgreSQL no Azure Database) é nativa, o que significa que os dados chegam da placa, passam pelo IoT Hub e são armazenados no banco automaticamente, sem etapas manuais.

---

### Infraestrutura de Deploy

O sistema EnviroSense roda em containers no **Azure App Service**. O App Service oferece escala automática — quando mais estações forem adicionadas e o volume de dados aumentar, a plataforma escala os recursos sem intervenção manual.

Para o deploy automático, o projeto usa **Azure DevOps Pipelines** integrado ao repositório GitHub. A cada push na branch principal, o pipeline executa automaticamente os testes, constrói a nova versão da aplicação e faz o deploy em produção sem necessidade de acesso manual ao servidor.

Os serviços Azure utilizados na infraestrutura são:

O **Azure App Service** é responsável por hospedar a aplicação backend em containers, nas instâncias B2s e B4ms, que oferecem 2 e 4 vCPUs respectivamente com memória adequada para o volume de dados das estações.

O **Azure Database for PostgreSQL** armazena todos os dados estruturados do sistema — estações, parâmetros, alertas e usuários — com backups automáticos e alta disponibilidade.

O **Azure Blob Storage** guarda arquivos estáticos e logs gerados pelo sistema, como relatórios exportados e histórico de leituras.

O **Azure Load Balancer** distribui o tráfego de entrada entre as instâncias da aplicação, garantindo que nenhuma instância fique sobrecarregada em momentos de pico — como durante eventos climáticos extremos que geram muitos acessos simultâneos ao portal da Defesa Civil.

O **Azure Monitor** coleta métricas de desempenho em tempo real, como uso de CPU, memória e latência, permitindo identificar gargalos antes que afetem os usuários.

O **Azure DevOps Pipelines** automatiza todo o processo de entrega — do código ao servidor — sem intervenção manual, garantindo que cada atualização do sistema seja testada e publicada de forma segura e rastreável.

---

### Como o Azure Dribla a Lotação da Página

Quando muitos usuários acessam o sistema ao mesmo tempo, três mecanismos do Azure trabalham juntos para evitar que a página trave ou caia.

**1. Escala automática — mais servidores quando precisa**

Pense num restaurante. Se chegarem 10 clientes, um garçom dá conta. Se chegarem 200, você chama mais garçons. O Azure faz exatamente isso com servidores — detecta que o tráfego aumentou e sobe novas instâncias automaticamente em segundos, sem ninguém precisar intervir. Quando o movimento cai, as instâncias extras são desligadas.

**2. Load Balancer — distribui o fluxo**

Imagine uma fila de banco com 300 pessoas e só um caixa aberto — tudo trava. O Load Balancer é o gerente que abre vários caixas e distribui as pessoas entre eles. Cada servidor recebe só uma fatia do tráfego total, então nenhum fica sobrecarregado enquanto os outros ficam parados.

**3. CPU mais potente — resolve o gargalo identificado**

O teste mostrou que com 320 usuários simultâneos a CPU travou e começou a errar. O Azure App Service B4ms tem o dobro de processamento disponível. É como trocar um carro de 1.0 por um 2.0 — o motor não engasga mais nas subidas.

Num dia de tempestade severa, centenas de pessoas acessam o portal ao mesmo tempo para ver os dados das estações. Com essas três camadas juntas — mais servidores, tráfego distribuído e CPU potente — o sistema absorve o pico sem travar, justamente quando mais precisa estar no ar para a Defesa Civil.

---

### Teste de Carga e Gargalos

Teste de carga é simular muitos usuários acessando o sistema ao mesmo tempo para descobrir até onde ele aguenta antes de começar a falhar. É como testar uma ponte colocando caminhões pesados para saber o limite antes de ela ceder.

Gargalo é o ponto fraco que aparece durante esse teste — o componente que fica sobrecarregado primeiro e começa a atrasar ou derrubar tudo.

No caso do EnviroSense, o cenário mais crítico é exatamente um dia de alerta climático — tempestade, enchente, vendaval. Nesse momento a Defesa Civil precisa que o portal esteja no ar e respondendo rápido, pois centenas de agentes e cidadãos acessam simultaneamente para consultar os dados das estações. É justamente nesse pico que um sistema mal dimensionado trava.

Para garantir que isso não aconteça, o EnviroSense passa por testes de carga antes de cada entrega. O teste simula um volume crescente de usuários acessando o sistema ao mesmo tempo, medindo quanto tempo cada requisição leva e quantas falham. Com base nos resultados, é possível identificar qual parte do sistema cede primeiro — geralmente CPU ou memória do servidor — e dimensionar a infraestrutura Azure corretamente antes de ir para produção.

O **Azure App Service B4ms**, com 4 vCPUs e 16 GB de RAM, foi escolhido justamente para ter folga suficiente nesses momentos de pico, sem que o sistema precise escalar emergencialmente no momento em que mais é exigido.

---

### Pipeline de Deploy Automático — Azure DevOps

O deploy automático do EnviroSense é feito através do **Azure DevOps Pipelines** integrado ao repositório GitHub. A cada push na branch principal, a pipeline executa as seguintes etapas automaticamente:

**1. Checkout do código**
O runner baixa o repositório para ter acesso ao código mais recente que será publicado.

**2. Geração da tag da imagem**
É gerada uma tag única baseada no hash do commit, garantindo rastreabilidade — cada versão publicada pode ser identificada e revertida se necessário.

**3. Build da imagem Docker**
A aplicação é empacotada em uma imagem Docker com a tag gerada. A imagem também recebe a tag `latest` para facilitar referências.

**4. Push para o Azure Container Registry**
A imagem é enviada para o **Azure Container Registry (ACR)**, que é o repositório privado de imagens do projeto. Somente pipelines autorizadas conseguem fazer push, garantindo que nenhuma imagem não validada entre em produção.

**5. Deploy no Azure App Service**
O App Service é atualizado para usar a nova imagem. O Azure faz a troca sem derrubar o serviço — as instâncias antigas continuam respondendo enquanto as novas sobem, garantindo zero downtime durante o deploy.

**6. Validação pós-deploy**
A pipeline executa verificações automáticas para confirmar que a nova versão subiu corretamente antes de encerrar. Se algo falhar, o deploy é revertido automaticamente para a versão anterior.

---

### Separação de Ambientes

O EnviroSense opera em dois ambientes isolados dentro do Azure:

**Staging** — ambiente de homologação onde cada nova versão é publicada primeiro. É uma réplica do ambiente de produção, usada para executar testes de sistema, validar integrações e garantir que nenhuma mudança quebra o comportamento esperado antes de chegar ao usuário final. A Defesa Civil pode validar novas funcionalidades nesse ambiente sem risco.

**Production** — ambiente de produção acessado pelos usuários reais. Só recebe uma nova versão após ela ter sido aprovada no staging. Tem recursos dimensionados para o volume real de acesso, com escala automática ativada para absorver picos.

Os dois ambientes são gerenciados por workspaces separados no Azure DevOps, com variáveis e segredos específicos para cada um, garantindo que uma configuração de staging nunca vaze para produção.

---

### Rede e Segurança

A infraestrutura do EnviroSense no Azure é organizada em camadas de rede para proteger os dados das estações meteorológicas:

**Sub-rede pública** — onde ficam as instâncias do frontend e do backend expostas à internet. Todo tráfego passa pelo **Azure Load Balancer**, que filtra e distribui as requisições antes de chegarem às aplicações. Apenas as portas necessárias ficam abertas.

**Sub-rede privada** — onde ficam os bancos de dados (PostgreSQL e MongoDB). Nenhuma instância de banco de dados é acessível diretamente pela internet. Somente o backend consegue se comunicar com o banco, por rotas internas da rede Azure, reduzindo a superfície de ataque.

**HTTPS obrigatório** — todo tráfego HTTP é redirecionado para HTTPS com certificado SSL gerenciado pelo **Azure App Service**. Os certificados são renovados automaticamente, sem intervenção manual.

**Controle de acesso** — as credenciais sensíveis (senhas de banco, tokens de API, chave JWT) são armazenadas no **Azure Key Vault** e injetadas nas aplicações em tempo de execução. Nenhuma variável sensível fica no código ou na imagem Docker.

**Azure Active Directory** — controla quem tem acesso ao painel de gerenciamento da infraestrutura. Cada membro da equipe tem permissões mínimas necessárias para sua função, seguindo o princípio de least privilege.