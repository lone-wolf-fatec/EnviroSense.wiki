# EnviroSense — Wiki Oficial

Bem-vindo à documentação oficial do **EnviroSense**, um sistema de monitoramento meteorológico desenvolvido para a **Tecsus** como projeto integrador do 4º semestre de Desenvolvimento de Software Multiplataforma da Fatec São José dos Campos.

Este Wiki reúne toda a documentação técnica e de processo do projeto — da arquitetura do sistema às práticas de entrega.

---

## Navegação Rápida

- [Processo](https://github.com/lone-wolf-fatec/EnviroSense/wiki/Processo) — metodologia de trabalho, DoR e DoD
- [DevOps](https://github.com/lone-wolf-fatec/EnviroSense/wiki/Deploy-Automático) — infraestrutura, CI e deploy automático

---

## 1. O Problema

A Tecsus atua na coleta e processamento de dados via redes de sensores IoT, monitorando utilidades como água, energia e gás. Para expandir seu portfólio ao monitoramento ambiental, a empresa precisava de uma solução que fosse:

- **Acessível:** estações meteorológicas de baixo custo instaláveis em campo
- **Confiável:** dados coletados continuamente sem perda de leitura
- **Útil para gestão pública:** informações disponíveis para tomada de decisão em tempo real

O cliente escolhido para validar a solução é a **Defesa Civil** — órgão que depende de dados meteorológicos precisos para emitir alertas e coordenar ações de prevenção a desastres climáticos em escala nacional.

---

## 2. A Solução

O EnviroSense é um sistema web completo que conecta estações físicas de medição a um portal de monitoramento. A solução se organiza em três camadas:

**Camada de coleta — Hardware**
Placas físicas instaladas nas estações meteorológicas coletam dados de temperatura, umidade, pressão atmosférica, índice pluviométrico e velocidade do vento, enviando as leituras continuamente via protocolo MQTT.

**Camada de integração — IoT e Backend**
O **Azure IoT Hub** recebe os dados das placas em tempo real e os encaminha para o backend desenvolvido em **Node.js com Express**. Os dados são armazenados no **PostgreSQL** para consultas estruturadas e no **MongoDB** para logs e histórico de leituras.

**Camada de visualização — Frontend**
Um portal web desenvolvido em **React com Vite e Bootstrap** permite que administradores cadastrem estações, configurem tipos de parâmetros e alertas, e visualizem os dados em tempo real. O acesso é protegido por autenticação **JWT** com níveis admin e público.

---

## 3. Diferenciais

**Foco em órgão público:** a solução foi desenhada para atender as exigências de conformidade com LGPD e soberania de dados do governo brasileiro, rodando na infraestrutura do **Microsoft Azure** com datacenter no Brasil.

**IoT nativo:** a integração com Azure IoT Hub permite gerenciar centenas de estações simultaneamente, sem perda de leitura mesmo em picos de envio durante eventos climáticos extremos.

**Entrega contínua:** o projeto conta com pipeline de CI/CD automatizado via **GitHub Actions e Azure DevOps**, garantindo que cada atualização seja validada e publicada sem intervenção manual.

**Rastreabilidade:** todo o histórico de código segue o padrão de commits convencionais (`feat:`, `fix:`, `refactor:`), com versionamento claro e documentação centralizada neste Wiki.

---

## 4. Informações Gerais

| | |
|---|---|
| **Projeto** | EnviroSense |
| **Equipe** | Lone Wolf |
| **Instituição** | Fatec São José dos Campos |
| **Curso** | DSM — 4º Semestre — 2026-1 |
| **Cliente** | Tecsus / Defesa Civil |
| **Repositório** | github.com/lone-wolf-fatec/EnviroSense |

**Tecnologias:**

- *Backend:* Node.js, Express, JWT
- *Frontend:* React 18, Vite, Bootstrap 5
- *Banco de Dados:* PostgreSQL, MongoDB
- *IoT:* Azure IoT Hub, protocolo MQTT
- *Infraestrutura:* Microsoft Azure (App Service, Database, Blob Storage)
- *CI/CD:* GitHub Actions, Azure DevOps Pipelines