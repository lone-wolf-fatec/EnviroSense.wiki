# Integração Contínua — CI/CD

## 1. O que é Integração Contínua?

Segundo Martin Fowler, Integração Contínua é a prática em que cada membro da equipe integra seu código ao repositório principal — o mainline — pelo menos uma vez por dia. Cada integração é verificada por um build automatizado com testes para detectar erros rapidamente. Fowler afirma: a chave para corrigir problemas rapidamente é encontrá-los rapidamente. No EnviroSense, esta prática foi implementada com GitHub Actions, onde toda alteração no branch principal dispara automaticamente um pipeline de build e deploy para o Azure App Service.

## 2. CI em Projeto Individual — O Caso do EnviroSense

O próprio Fowler reconhece que o contexto importa. A definição clássica de CI foi pensada para equipes, onde o principal risco é o conflito entre o trabalho de desenvolvedores diferentes. Em um projeto desenvolvido individualmente, esse risco específico não existe.

No entanto, os demais benefícios do CI se mantêm integralmente em projetos individuais. O EnviroSense acumulou uma grande quantidade de commits para projetos individuais ao longo do desenvolvimento, o que demonstra uma prática consistente de integração incremental. Cada commit representa uma unidade de trabalho concluída e integrada ao mainline, ativando automaticamente o pipeline que valida o build e realiza o deploy no Azure. Fowler enfatiza que commits frequentes incentivam o desenvolvedor a dividir o trabalho em partes pequenas e gerenciáveis, reduzindo o risco de bugs e facilitando a identificação de problemas.

A ausência de commits diários em alguns períodos reflete a natureza do desenvolvimento acadêmico individual: há dias de pesquisa, planejamento e estudo que não produzem código, mas que são parte legítima do processo. O que importa, conforme Fowler, é que cada avanço significativo seja integrado rapidamente ao mainline, sem deixar trabalho acumulado por longos períodos.

## 3. O que NÃO é Integração Contínua

Fowler dedica uma seção inteira ao conceito de semi-integração, alertando que é a confusão mais comum sobre CI. Fazer pull do mainline para um branch de feature e verificar que não quebrou nada é apenas semi-integração, não CI. A integração completa exige que o desenvolvedor empurre suas mudanças de volta para o mainline. Usar um serviço de CI como GitHub Actions em branches de feature também não é CI — é apenas um build automatizado em branches isolados. Fowler é direto: CI exige que todo código seja integrado ao mainline com frequência, sem acumular trabalho em branches por semanas.

## 4. CI versus Feature Branching

Fowler explica que CI e Feature Branching são abordagens distintas e em geral mutuamente exclusivas. No Feature Branching, cada desenvolvedor trabalha em uma branch separada por dias ou semanas, integrando ao mainline apenas quando a feature está completa. No CI, a integração acontece frequentemente independentemente do estado da feature. A principal consequência prática: no Feature Branching, conflitos acumulam por dias antes de serem descobertos. No CI, o mesmo conflito é descoberto em horas. Fowler cita também a pesquisa DORA liderada por Nicole Forsgren, que confirmou que equipes de alta performance integram ao mainline pelo menos uma vez por dia e têm no máximo três branches ativos no repositório.

## 5. Conflitos Textuais e Conflitos Semânticos

Fowler distingue dois tipos de conflito de integração. Conflitos textuais são detectados automaticamente pelo controle de versão quando dois desenvolvedores editam o mesmo trecho de formas diferentes. Os perigosos são os conflitos semânticos: quando alguém muda o comportamento de uma função e outro código novo depende do comportamento antigo. O controle de versão não detecta esse tipo de conflito. Em linguagens dinâmicas como Python e JavaScript o problema só aparece em tempo de execução. Por isso Fowler afirma que testes automáticos são o pré-requisito inegociável para CI: sem eles, conflitos semânticos chegam silenciosamente à produção.

## 6. Por que usar o ci.yml?

O arquivo ci.yml é a materialização do princípio de automação do build descrito por Fowler. Ele elimina a intervenção humana no processo de integração e deploy, garantindo que nenhum código chegue ao Azure sem ter passado por validação automatizada. Fowler descreve este ponto como Automate the Build: pedir que pessoas executem comandos repetidamente é desperdício de tempo e fonte de erros. Com o ci.yml, cada commit do EnviroSense passou pelo mesmo processo de verificação, tornando o deploy previsível e confiável. O arquivo também implementa Every Push to Mainline Should Trigger a Build: cada commit no branch principal aciona automaticamente o pipeline completo.

## 7. As 11 Práticas de Fowler no EnviroSense

**1. Tudo em controle de versão**
Todo o código do EnviroSense está no GitHub: backend Node.js, frontend React, scripts Python, schema SQL e o próprio ci.yml. Qualquer pessoa pode clonar o repositório e executar o sistema do zero.

**2. Automatizar o build**
O ci.yml executa instalação de dependências e compilação do React automaticamente a cada push. Fowler cita Neal Ford: computadores foram criados para tarefas repetitivas — pedir que humanos façam isso é desperdício.

**3. Build com testes automáticos**
Os testes unitários são executados no pipeline antes do deploy. Um build com testes falhando não avança para o Azure. Fowler é enfático: sem testes automáticos não há CI.

**4. Todos fazem push para o mainline com frequência**
No EnviroSense, desenvolvido individualmente, os commits representam integrações frequentes e incrementais, cada uma acionando o pipeline automatizado.

**5. Todo push dispara um build**
O ci.yml reage a qualquer commit no branch principal. O ambiente de integração é independente da máquina local, detectando o problema clássico de funciona na minha máquina.

**6. Corrigir builds quebrados imediatamente**
Quando o pipeline falha, o GitHub Actions notifica imediatamente. Fowler: ninguém tem tarefa de maior prioridade do que consertar o build. A melhor forma geralmente é reverter o commit problemático.

**7. Manter o build rápido**
O pipeline do EnviroSense completa em menos de 3 minutos, dentro da meta de 10 minutos de Fowler. Builds lentos são inimigos do CI: se demoram demais, o desenvolvedor para de integrar com frequência.

**8. Testar em clone do ambiente de produção**
O ambiente de staging usa as mesmas variáveis de ambiente, mesma versão do Node.js e mesma string de conexão do PostgreSQL Azure do ambiente de produção.

**9. Automatizar o deploy**
O deploy para o Azure App Service é totalmente automatizado pelo ci.yml. Fowler observa que automatizar o deploy é o próximo passo natural após automatizar o build e os testes.

**10. Visibilidade total**
O GitHub Actions exibe o estado de cada etapa do pipeline em tempo real. Qualquer pessoa com acesso ao repositório sabe exatamente o que está em produção e o que falhou.

**11. Esconder trabalho em andamento**
Funcionalidades em desenvolvimento são protegidas por feature flags no frontend, permitindo que código incompleto esteja no mainline sem afetar usuários em produção.

## 8. O Custo Não Linear da Integração

Um dos pontos mais importantes do texto de Fowler é que o custo da integração não cresce linearmente com o tamanho do código. Se há o dobro de código para integrar, o tempo necessário provavelmente é quatro vezes maior. Fowler compara com conexões entre nós em um grafo: três nós precisam de três linhas, quatro nós precisam de seis. Integração é sobre conexões, e o crescimento é exponencial. Isso explica por que equipes que passam por uma integração traumática frequentemente tomam a decisão errada de integrar com menos frequência, agravando o problema no futuro. No EnviroSense, manter as integrações pequenas e frequentes evitou exatamente esse efeito.

## 9. Quando NÃO usar CI

Fowler reconhece os limites do CI. A prática é ideal para equipes dedicadas em tempo integral a um produto. Não é adequada para projetos open-source clássicos com contribuidores esporádicos, onde não há visibilidade sobre quando cada pessoa vai contribuir — contexto que originou o modelo de feature branches com pull requests. Para projetos individuais como o EnviroSense, o CI se adapta naturalmente: o risco de conflito entre desenvolvedores não existe, mas os benefícios de automação, visibilidade e deploy confiável se mantêm integralmente.

## 10. Benefícios Obtidos com CI no EnviroSense

- Integrações pequenas e seguras: manter cada integração pequena tornou problemas raros e simples de identificar.
- Menos bugs em produção: o pipeline detecta erros de compilação e testes falhando antes do deploy no Azure.
- Deploy previsível: o Azure App Service sempre recebe um build validado, nunca código enviado manualmente.
- Visibilidade total: o histórico de commits e o GitHub Actions documentam todo o processo de desenvolvimento.
- Decisão de release confiável: o mainline está sempre em estado deployável, e cada push pode ir para produção com segurança.
- Refatoração segura: com CI e testes automáticos, o código foi reorganizado continuamente sem quebrar funcionalidades existentes.