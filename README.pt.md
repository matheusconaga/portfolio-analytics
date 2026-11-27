<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/Lang-English-blue?style=for-the-badge" alt="English"></a>
  <a href="README.pt.md"><img src="https://img.shields.io/badge/Lang-Português-green?style=for-the-badge" alt="Português"></a>
</p>

<p align="center">
  Confira o estudo de caso completo, com uma visão da arquitetura do projeto, decisões técnicas, desafios enfrentados e soluções desenvolvidas durante a implementação.
</p>

<p align="center">
  <a href="https://matheusconaga.dev/en/projects/portfolio-analytics"><img src="https://img.shields.io/badge/🇺🇸%20Case%20Study-View%20Portfolio-0A192F?style=for-the-badge" alt="View case study in English"></a>
  <a href="https://matheusconaga.dev/projects/portfolio-analytics"><img src="https://img.shields.io/badge/🇧🇷%20Estudo%20de%20Caso-Ver%20no%20Portfólio-0A192F?style=for-the-badge" alt="Ver estudo de caso em português"></a>
</p>

<h1 align="center">📊 Portfolio Analytics</h1>

<p align="center">
  Uma plataforma pessoal de analytics projetada para entender o tráfego do portfólio, o engajamento dos visitantes e os padrões de interação.
</p>

<p align="center">
  <img src="https://github.com/matheusconaga/portfolio-analytics/blob/main/assets/analytics.png?raw=true" width="800"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white" alt="Prisma"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat" alt="Recharts"/>
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white" alt="n8n"/>
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white" alt="Cloudflare"/>
  <img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat&logo=telegram&logoColor=white" alt="Telegram"/>
</p>

<p align="center">
  <a href="https://analytics-portfolio-s8pd.onrender.com/" target="_blank">
    <img src="https://img.shields.io/badge/🌐%20Live%20Dashboard-000000?style=for-the-badge"/>
  </a>
</p>

---

## 📌 Visão Geral do Projeto

O Portfolio Analytics é uma plataforma pessoal de analytics desenvolvida para oferecer uma visão mais clara de como os visitantes interagem com o meu portfólio de desenvolvedor.

O projeto coleta eventos de navegação e os organiza em sessões, permitindo analisar padrões de tráfego, engajamento por seção e interações com recursos importantes do portfólio.

Em vez de depender apenas de contagem de page views, a plataforma rastreia ações relevantes como visitar seções, abrir links de projetos, acessar o GitHub e baixar um currículo.

As informações coletadas são apresentadas em um dashboard de analytics e também podem acionar notificações automatizadas no Telegram via n8n.

O sistema foi construído com React, TypeScript, Node.js, Express e PostgreSQL, com foco em desenvolvimento de backend, event tracking, organização de dados e integração de serviços.

## 🎯 O Problema

Um portfólio de desenvolvedor é uma parte importante da presença online profissional, mas estatísticas básicas de tráfego nem sempre dão informações suficientes para entender como os visitantes o utilizam.

Eu queria responder a perguntas práticas:

- Quais seções do portfólio atraem mais atenção?
- Quanto tempo os visitantes passam explorando diferentes seções?
- Os visitantes estão acessando páginas de projetos, demos, GitHub ou LinkedIn?
- Os visitantes estão baixando o meu currículo?
- Como as interações dos visitantes mudam ao longo do tempo?
- O portfólio está gerando engajamento suficiente para justificar melhorias?

O objetivo foi construir uma solução leve de analytics focada nas informações que pudessem me ajudar a avaliar e melhorar o meu próprio portfólio.

## 💡 A Solução

O Portfolio Analytics fornece um sistema de event tracking que coleta interações dos visitantes e as organiza em sessões.

Cada visitante recebe um identificador aleatório gerado e armazenado no navegador, reutilizado em visitas seguintes enquanto os dados armazenados permanecerem disponíveis. Cada sessão de navegação é rastreada separadamente, permitindo que o sistema diferencie visitantes recorrentes de novos visitantes.

O backend armazena os eventos coletados no PostgreSQL e fornece informações agregadas para o dashboard.

Uma camada adicional de automação usa o n8n para monitorar a atividade da sessão e enviar resumos relevantes para o Telegram quando uma sessão é considerada encerrada.

Essa abordagem reúne coleta de dados, processamento no backend, visualização e automação em um único projeto pessoal de analytics.

## ✨ Principais Funcionalidades

### Rastreamento de Visitantes e Sessões

- Gerar um identificador aleatório único para cada visitante.
- Reutilizar o identificador do visitante entre visitas enquanto o armazenamento do navegador permanecer disponível.
- Criar sessões separadas para diferentes visitas.
- Diferenciar novos visitantes de visitantes recorrentes.
- Registrar informações da sessão, como timestamps, referrer e detalhes do navegador.

Os identificadores de visitante representam reconhecimento no nível do navegador, e não identidades reais verificadas. Limpar os dados do navegador pode fazer com que a mesma pessoa seja registrada como um novo visitante.

### Event Tracking

A aplicação registra interações relevantes com o portfólio, incluindo:

- Page views.
- Visualizações de seção.
- Cliques em links do GitHub.
- Cliques em links de demo.
- Downloads de currículo.
- Outras interações rastreadas do portfólio.

Um limite mínimo de tempo é aplicado ao rastreamento de seções para reduzir visitas acidentais ou muito curtas. O tempo exato não é especificado aqui.

### Dashboard de Analytics

- Exibir informações de visitantes e sessões.
- Apresentar indicadores de tráfego e engajamento.
- Organizar interações por tipo de evento.
- Analisar seções visitadas e interações com projetos.
- Visualizar atividades por meio de gráficos.
- Fornecer uma visão geral dos dados de analytics coletados do portfólio.

### Resumos de Sessão

- Recuperar informações associadas a uma sessão.
- Organizar eventos registrados em um resumo de sessão.
- Incluir classificação do visitante e duração da sessão.
- Fornecer detalhes relevantes de interação para notificações automatizadas.

### Notificações no Telegram

- Integrar o backend ao n8n por meio de um webhook.
- Monitorar a atividade da sessão pelo workflow de automação.
- Enviar resumos de sessão para o Telegram.
- Destacar se o visitante é novo ou recorrente.
- Incluir informações relevantes, como duração, seções visitadas, downloads de currículo e interações com links externos.

### Administração e Autenticação

- Proteger funcionalidades administrativas por meio de autenticação.
- Usar autenticação baseada em JWT.
- Aplicar hash de senhas com bcrypt.
- Usar HTTP-only cookies para gerenciar sessões ligadas à autenticação.

## 🏗️ Arquitetura do Sistema

O projeto é organizado em responsabilidades separadas de frontend, backend e automação.

A aplicação em React apresenta o dashboard de analytics, enquanto o backend em Node.js e Express cuida da coleta de eventos, gerenciamento de sessões, persistência e consulta de dados.

Bancos PostgreSQL hospedados no Neon armazenam os dados da aplicação. O serviço de automação n8n opera de forma independente do backend e usa um banco de dados separado.

O Cloudflare Tunnel faz a conexão entre os serviços self-hosted e a rede externa por meio de um domínio customizado.

```mermaid
flowchart TD
    VISITOR[Visitante do Portfólio] --> PORTFOLIO[Portfólio de Desenvolvedor]
    PORTFOLIO --> CF[Cloudflare Tunnel]

    CF --> API[API Node.js / Express]

    API --> DB[(Neon PostgreSQL<br/>Banco do Backend)]
    API --> WEBHOOK[Webhook do n8n]

    WEBHOOK --> N8N[Serviço de Automação n8n]
    N8N --> N8NDB[(Neon PostgreSQL<br/>Banco do n8n)]

    N8N --> SUMMARY[Monitoramento de Sessão]
    SUMMARY --> API
    SUMMARY --> TELEGRAM[Notificação no Telegram]

    ADMIN[Dono do Portfólio] --> DASHBOARD[Dashboard de Analytics em React]
    DASHBOARD --> CF
    CF --> API
```

### Camadas da Aplicação

| Camada             | Responsabilidade                                      |
| ------------------ | ----------------------------------------------------- |
| Presentation       | Dashboard em React e visualizações de analytics       |
| API                | Endpoints em Node.js e Express                        |
| Event Tracking     | Coleta e processamento de interações dos visitantes   |
| Session Management | Identificação de visitantes e ciclo de vida da sessão |
| Authentication     | JWT, bcrypt e HTTP-only cookies                       |
| ORM                | Prisma para acesso ao banco de dados                  |
| Database           | PostgreSQL hospedado no Neon                          |
| Automation         | Workflows do n8n para monitoramento de sessão         |
| Notifications      | Integração com Telegram                               |
| Network Access     | Cloudflare Tunnel e domínio customizado               |

O backend e o n8n são serviços independentes. Embora rodem no mesmo dispositivo físico, o backend pode continuar coletando e processando analytics se o serviço de automação ficar indisponível.

## 🧩 Modelagem de Banco de Dados

O backend usa PostgreSQL com Prisma ORM.

As principais entidades de dados são organizadas em torno de visitantes, sessões e eventos.

### Visitors

Armazena o identificador no nível do navegador associado a um visitante.

| Campo     | Descrição                          |
| --------- | ---------------------------------- |
| id        | Identificador único do visitante   |
| createdAt | Timestamp de cadastro do visitante |

### Sessions

Armazena informações sobre cada sessão de navegação.

| Campo          | Descrição                              |
| -------------- | -------------------------------------- |
| id             | Identificador da sessão                |
| visitorId      | Referência ao visitante associado      |
| startedAt      | Timestamp de início da sessão          |
| lastActivityAt | Atividade registrada mais recente      |
| referrer       | Informação de origem do tráfego        |
| userAgent      | Informações de navegador e dispositivo |

### Events

Armazena interações individuais registradas durante uma sessão.

| Campo       | Descrição                             |
| ----------- | ------------------------------------- |
| id          | Identificador do evento               |
| sessionId   | Referência à sessão associada         |
| type        | Tipo de evento                        |
| page        | Página ou seção relacionada           |
| projectSlug | Projeto relacionado, quando aplicável |
| metadata    | Informações adicionais do evento      |
| createdAt   | Timestamp do evento                   |

### Relacionamento Lógico

```mermaid
erDiagram
    VISITOR ||--o{ SESSION : possui
    SESSION ||--o{ EVENT : registra

    VISITOR {
        string id PK
        timestamp createdAt
    }

    SESSION {
        string id PK
        string visitorId FK
        timestamp startedAt
        timestamp lastActivityAt
        string referrer
        string userAgent
    }

    EVENT {
        string id PK
        string sessionId FK
        string type
        string page
        string projectSlug
        json metadata
        timestamp createdAt
    }
```

Essa estrutura separa identidade do visitante, sessões de navegação e interações individuais.

Um visitante pode ter várias sessões, e cada sessão pode conter vários eventos. Isso permite analisar tanto interações individuais quanto o comportamento de navegação de forma mais ampla.

---

## 🔄 Fluxo de Event Tracking

O processo de coleta de eventos começa quando um visitante interage com o portfólio.

```mermaid
flowchart TD
    A[Visitante Abre o Portfólio] --> B{ID de Visitante Existe?}
    B -->|Sim| C[Reutilizar ID de Visitante]
    B -->|Não| D[Gerar ID de Visitante Aleatório]

    C --> E[Criar Nova Sessão]
    D --> E

    E --> F[Enviar Dados da Sessão para o Backend]
    F --> G[Armazenar Sessão no PostgreSQL]

    G --> H[Visitante Interage com o Portfólio]
    H --> I[Registrar Evento de Interação]
    I --> J[Validar e Processar Evento]
    J --> K[Armazenar Evento no PostgreSQL]

    K --> L[Atualizar Atividade da Sessão]
    L --> M[Disponibilizar Dados no Dashboard]
```

O sistema distingue entre um visitante e uma sessão. Isso é importante porque um visitante recorrente pode gerar várias sessões ao longo do tempo.

### Filtragem de Engajamento por Seção

O rastreamento de seções inclui um limite mínimo de tempo para reduzir ruído causado por visitas acidentais ou muito curtas.

Isso torna as informações de engajamento coletadas mais úteis do que simplesmente registrar cada entrada em uma seção.

O limite exato é um detalhe de implementação que pode ser ajustado e documentado junto à lógica de rastreamento.

---

## 🤖 Automação com n8n e Integração com Telegram

Um dos componentes adicionais do projeto é um workflow de automação que monitora a atividade da sessão e envia notificações quando uma sessão é considerada encerrada.

O backend dispara um webhook do n8n com o identificador da sessão. Em seguida, a automação consulta as informações da sessão por meio do backend.

Com base no status de atividade da sessão, o workflow continua monitorando ou prepara um resumo para o Telegram.

```mermaid
flowchart TD
    A[Backend Cria Sessão] --> B[Disparar Webhook do n8n]
    B --> C[Enviar ID da Sessão]
    C --> D[Consultar Informações da Sessão]

    D --> E{Sessão Ainda Ativa?}

    E -->|Sim| F[Aguardar Próxima Verificação]
    F --> D

    E -->|Não| G[Recuperar Resumo da Sessão]
    G --> H[Formatar Notificação]
    H --> I[Enviar Mensagem no Telegram]
```

### Informações da Notificação

A mensagem do Telegram pode incluir:

- Se o visitante é novo ou recorrente.
- Duração da sessão.
- Seções visitadas do portfólio.
- Atividade de download de currículo.
- Interações com LinkedIn e GitHub.
- Outros eventos relevantes registrados durante a sessão.

O backend considera uma sessão ativa quando há atividade registrada nos últimos 90 segundos. O workflow do n8n verifica o status da sessão periodicamente, aproximadamente a cada dois minutos de acordo com a configuração atual do workflow.

Essa distinção é importante: o limite de atividade do backend e o intervalo de polling da automação são mecanismos separados.

### Independência de Serviços

O backend e o n8n rodam como serviços independentes.

Essa separação significa que uma falha no serviço de automação não impede automaticamente o backend de receber e armazenar eventos de analytics.

Porém, como ambos os serviços compartilham o mesmo host físico, uma queda no dispositivo pode afetar os dois.

---

## ☁️ Infraestrutura e Deploy

Um dos aspectos mais interessantes do projeto é a abordagem de deploy.

Em vez de pagar por um servidor tradicional desde o início, escolhi reutilizar um dispositivo móvel disponível como host para os serviços de backend e n8n.

O dispositivo fica alimentado continuamente por um carregador, permitindo que os serviços rodem sem exigir um servidor dedicado na nuvem.

### Visão Geral da Infraestrutura

| Componente        | Finalidade                                                 |
| ----------------- | ---------------------------------------------------------- |
| Mobile Device     | Hospeda os serviços de backend e n8n                       |
| Node.js / Express | Gerencia operações da API de analytics                     |
| n8n               | Executa workflows de monitoramento de sessão e notificação |
| Neon Database 1   | Armazena dados de analytics do backend                     |
| Neon Database 2   | Armazena dados do n8n                                      |
| Cloudflare Tunnel | Fornece acesso externo à rede                              |
| Custom Domain     | Fornece um ponto público estável de entrada                |
| Telegram          | Recebe notificações automatizadas de sessão                |

O Cloudflare atua como a ponte de rede entre a aplicação acessível externamente e os serviços self-hosted. O backend e o n8n continuam sendo processos separados com responsabilidades independentes.

### Considerações sobre Deploy

Essa arquitetura foi escolhida principalmente para reduzir custos de hospedagem e aproveitar recursos existentes.

Ela também trouxe limitações práticas:

- A disponibilidade depende do dispositivo móvel e da conexão de rede dele.
- A conectividade entre os serviços self-hosted e o Cloudflare pode falhar ocasionalmente.
- A instabilidade da infraestrutura pode afetar o timing de eventos e medições de sessão.
- O workflow de automação depende da disponibilidade e dos limites de uso dos serviços envolvidos.
- A cota mensal gratuita atual do n8n foi esgotada, afetando temporariamente a automação de notificações.

O backend e a coleta de analytics são separados do workflow do n8n, então a limitação da automação não impede necessariamente o backend de continuar operando.

---

## 🛠️ Stack Tecnológica

| Categoria              | Tecnologias                    |
| ---------------------- | ------------------------------ |
| Frontend               | React, TypeScript              |
| Styling                | Tailwind CSS                   |
| Data Visualization     | Recharts                       |
| Backend                | Node.js, Express               |
| Language               | TypeScript                     |
| ORM                    | Prisma                         |
| Database               | PostgreSQL                     |
| Database Hosting       | Neon                           |
| Authentication         | JWT, bcrypt, HTTP-only cookies |
| Workflow Automation    | n8n                            |
| Notifications          | Telegram                       |
| Network and Access     | Cloudflare Tunnel              |
| Development Assistance | Claude, Windsurf               |

---

## ⚙️ Decisões Técnicas e Desafios

### 1. Separar Visitors, Sessions e Events

Uma decisão central foi evitar tratar toda interação como um page view isolado.

Em vez disso, o sistema uses três entidades relacionadas:

- Visitors representam identificadores no nível do navegador.
- Sessions representam visitas individuais de navegação.
- Events representam interações registradas durante essas visitas.

Essa estrutura oferece uma base mais útil para analisar o engajamento e entender como os visitantes navegam pelo portfólio.

### 2. Diferenciar Visitors de Identidades Reais

O identificador de visitante é gerado aleatoriamente e armazenado no navegador.

Isso permite que a aplicação reconheça um navegador recorrente enquanto o identificador armazenado permanecer disponível.

No entanto, isso não identifica uma pessoa real nem determina qual empresa está visitando o portfólio. É um identificador técnico para fins de analytics, e não uma identidade verificada.

### 3. Monitoramento de Atividade da Sessão

Uma sessão precisa ser tratada como um processo contínuo, e não como um registro que termina logo após a primeira interação.

O backend atualiza o timestamp da última atividade, e o workflow de automação verifica periodicamente se a sessão ainda está ativa.

Isso permite gerar resumos de sessão depois que o visitante para de interagir com o portfólio.

### 4. Integrar o Backend ao n8n

O projeto usa um webhook para conectar eventos do backend a um workflow externo de automação.

O backend continua responsável por coletar e armazenar dados de analytics, enquanto o n8n cuida das verificações periódicas e das notificações no Telegram.

Manter essas responsabilidades separadas reduz o acoplamento entre a API principal e o workflow de notificação.

### 5. Self-Hosting com Recursos Limitados

A decisão de usar um dispositivo móvel existente em vez de um servidor pago foi motivada pela otimização de custos.

Isso exigiu trabalhar com um ambiente de deploy menos convencional e lidar com problemas de conectividade, disponibilidade e timing.

A experiência destacou a diferença entre tornar um serviço acessível e garantir que ele seja confiável de forma consistente.

### 6. Desenvolvimento Assistido por IA

Ferramentas de IA como Claude e Windsurf were usadas durante o desenvolvimento para apoiar a implementação e a resolução de problemas.

O processo de desenvolvimento ainda envolveu revisar sugestões geradas, tomar decisões técnicas, adaptar a implementação e modificar o código de acordo com os requisitos do projeto.

Essa abordagem proporcionou experiência prática usando ferramentas de desenvolvimento assistido por IA mantendo a responsabilidade sobre a aplicação resultante.

---

## 🧪 Testes e Confiabilidade

O projeto está atualmente em produção e coletando dados reais de analytics do portfólio.

Porém, a infraestrutura atual tem limitações que podem afetar ocasionalmente a disponibilidade do serviço e a precisão das informações de timing.

O snapshot inspecionado do projeto não incluía uma suíte de testes automatizados nem um pipeline de CI/CD configurado.

Esses são pontos importantes de melhoria, especialmente conforme a aplicação evolui além do escopo original de uso pessoal.

---

## ⚠️ Limitações e Melhorias Futuras

Algumas melhorias identificadas para o desenvolvimento futuro incluem:

- Mover os serviços de backend e automação para uma hospedagem mais confiável.
- Melhorar a disponibilidade do serviço e a recuperação após falhas de conectividade.
- Adicionar tratamento de erros mais robusto e mecanismos de retry para a comunicação via webhook.
- Expandir testes automatizados unitários e de integração.
- Adicionar rate limiting e stronger validation nos endpoints de ingestão de eventos.
- Revisar controles de acesso nos endpoints de resumo de sessão.
- Melhorar monitoramento e logging estruturado.
- Refinar cálculos de duração de sessão e engajamento.
- Adicionar opções mais detalhadas de analytics e filtragem.
- Melhorar a confiabilidade das notificações automatizadas no Telegram.

Essas melhorias tornariam a plataforma mais confiável e dariam uma base mais forte para análises mais avançadas.

---

## 📚 Principais Aprendizados Técnicos

Desenvolver o Portfolio Analytics proporcionou experiência prática em:

- Projetar uma aplicação orientada a backend com Node.js e TypeScript.
- Construir APIs REST com Express.
- Modelar dados relacionais com PostgreSQL e Prisma.
- Projetar relacionamentos de visitor, session e event.
- Implementar reconhecimento de visitantes no nível do navegador.
- Coletar e processar eventos comportamentais.
- Construir dashboards e visualizações de dados com React e Recharts.
- Integrar serviços de backend ao n8n por meio de webhooks.
- Automatizar workflows e enviar notificações no Telegram.
- Fazer deploy de serviços self-hosted via Cloudflare Tunnel.
- Trabalhar com bancos de dados separados e serviços independentes.
- Entender trade-offs de infraestrutura ao operar com recursos limitados.

O projeto reforçou a importância de estruturar a coleta de dados em torno de perguntas reais, separar responsabilidades da aplicação e considerar a confiabilidade operacional junto à implementação.

---

## 👨‍💻 Sobre o Desenvolvedor

<p align="center">
  <img src="https://avatars.githubusercontent.com/matheusconaga" width="110px;" />
</p>

<h3 align="center">Matheus Lula</h3>

<p align="center"><strong>Software Engineer • Python • FastAPI • TypeScript • Node.js • PostgreSQL</strong></p>

Desenvolvo aplicações web, serviços de backend e integrações de API, com interesse em arquitetura de software, automação e soluções baseadas em IA.

O Portfolio Analytics é um projeto pessoal criado para entender como os visitantes interagem com o meu portfólio de desenvolvedor. Ele combina event tracking, gerenciamento de sessões, visualização de dados, desenvolvimento de backend e automação de workflows para transformar atividades de navegação em insights úteis.

<p align="center">
  <a href="mailto:matheusphillip170@gmail.com"><img src="https://img.shields.io/badge/Gmail-FF0000?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/matheusconaga/"><img src="https://img.shields.io/badge/💼%20LinkedIn-0e76a8?style=for-the-badge&logo=linkedin"/></a>
  <a href="https://matheusconaga.dev/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=render&logoColor=white"/></a>
</p>
