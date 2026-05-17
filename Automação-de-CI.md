# Automação de CI

## Automação do Ciclo de Desenvolvimento (CI)

O EnviroSense utiliza **GitHub Actions** para automatizar o ciclo de desenvolvimento, garantindo que o código enviado ao repositório esteja funcional, padronizado e pronto para entrega contínua.

Esse fluxo automatizado tem como objetivo validar erros antes mesmo da revisão de código, assegurando que apenas alterações estáveis e de qualidade avancem para a branch principal do repositório.

---

## Workflow de Integração Contínua (CI)

O workflow de Integração Contínua é executado automaticamente a cada **push** ou **pull request** realizado na branch principal do repositório.

Ele garante que o código passe por todas as validações técnicas necessárias antes de ser revisado ou integrado, mantendo o repositório sempre em estado pronto para deploy.

---

## Etapas do Workflow

**1. Instalação das Dependências**

O ambiente é configurado do zero, instalando todas as dependências do backend (Node.js + Express) e do frontend (React + Vite) via `npm install`.

Objetivo: garantir um ambiente limpo e reprodutível para execução das próximas etapas, evitando que diferenças de versão entre máquinas causem comportamentos inesperados.

**2. Build do Projeto**

O frontend React é compilado via `npm run build` para verificar se o projeto está em condições de ser implantado. O backend Node.js é verificado para garantir que não há erros de sintaxe que impeçam a inicialização do servidor.

Objetivo: assegurar que o código na branch principal esteja sempre pronto para deploy, sem falhas de compilação.

**3. Verificação de Qualidade do Código (Lint)**

O ESLint é executado sobre o código JavaScript do backend e do frontend para identificar inconsistências de estilo, variáveis não utilizadas e padrões que possam causar erros em tempo de execução.

Objetivo: manter o código padronizado e detectar problemas comuns antes que cheguem à revisão ou à produção.

**4. Validação das Rotas do Backend**

As rotas do backend são verificadas para garantir que os endpoints principais — estações, parâmetros, alertas e usuários — respondem corretamente após cada alteração. Esta etapa valida que a autenticação JWT e as permissões de admin/público continuam funcionando como esperado.

Objetivo: evitar que uma alteração no código quebre silenciosamente uma rota que estava funcionando.

---

## Benefícios

- Entrega contínua e confiável do código a cada push
- Detecção antecipada de erros antes da revisão de código
- Redução de retrabalho e falhas em produção
- Repositório principal estável e pronto para deploy a qualquer momento
- Integração mais fluida com feedback rápido e automatizado a cada alteração