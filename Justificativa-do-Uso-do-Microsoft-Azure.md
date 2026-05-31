<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>1. Os Três Problemas que o Azure Resolve</h2>
<p>Rodar o EnviroSense localmente é inviável em produção. Três problemas concretos tornam o Azure necessário.</p>
<p><strong>Backend sempre acessível</strong></p>
<p>Quando o backend roda na máquina local, ele só existe enquanto o computador está ligado e o terminal aberto. Fechar o terminal, reiniciar a máquina ou cair a internet derruba o sistema. O Azure App Service é um servidor independente: tem energia própria, conexão própria e reinicia automaticamente se travar. O EnviroSense fica acessível 24 horas por dia sem nenhuma intervenção.</p>
<p><strong>Banco de dados confiável</strong></p>
<p>O PostgreSQL local fica nos arquivos do computador. Se o HD falhar ou a máquina for formatada, todos os dados somem. O Azure PostgreSQL Flexível é um banco gerenciado: faz backup automático diário, replica os dados internamente para sobreviver a falhas de hardware, exige SSL em todas as conexões e garante que escritas simultâneas — como o receptor.py salvando medições enquanto o frontend busca dados — sejam tratadas corretamente sem corromper nada.</p>
<p><strong>Endereço fixo para o GitHub Actions</strong></p>
<p>O ci.yml termina com uma etapa de deploy: pega o código validado e envia para o servidor. Para isso funcionar, o GitHub Actions precisa de um endereço fixo e de uma chave de autenticação. Na máquina local, o IP muda a cada conexão com a internet. O Azure App Service tem uma URL permanente como envirosense-api.azurewebsites.net que nunca muda, e um publish profile que o GitHub Actions usa para autenticar o deploy automaticamente.</p>
<h2>2. Por que o Azure no Contexto do Deploy</h2>
<p>A arquitetura do EnviroSense é construída sobre baixo acoplamento: cada camada é independente e escalável separadamente. O Azure App Service e o PostgreSQL Flexível respeitam esse princípio na infraestrutura — são serviços separados que escalam de forma independente. Escalar o banco não afeta o backend e vice-versa. O App Service também serve o frontend React compilado como arquivos estáticos diretamente pelo Express, simplificando a infraestrutura sem abrir mão da separação entre camadas.</p>

Necessidade do Deploy | Solução Azure | Por que essa escolha
-- | -- | --
Backend sempre acessível | App Service B1 | Serviço gerenciado com uptime garantido, sem manter servidor físico ligado.
Banco de dados confiável | PostgreSQL Flexível Standard_B2s | Backups automáticos, SSL obrigatório e proteção contra perda de dados.
Separação entre camadas | Serviços independentes | App Service e PostgreSQL escalam de forma independente sem afetar um ao outro.
Endereço fixo para CI/CD | URL pública do App Service | Endereço permanente acessível pelo GitHub Actions para deploy automatizado.


<h2>5. Conclusão</h2>
<p>O Azure foi escolhido porque resolve de forma direta os três problemas concretos do EnviroSense: disponibilidade contínua do backend sem depender de máquina local, banco de dados confiável com proteção contra perda de dados, e endereço fixo para que o pipeline de CI/CD funcione de forma totalmente automatizada. Não é uma escolha de preferência de plataforma — é uma resposta técnica às exigências do deploy em camadas, da Integração Contínua e dos testes em ambiente de produção real.</p></body></html><!--EndFragment-->
</body>
</html>