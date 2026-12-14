<div align="center">

# Jheime Silveira

### Senior Flutter Engineer | Mobile Software Architect

**Flutter & Dart · Arquitetura Mobile · Server-Driven UI · Observabilidade**

[LinkedIn](https://www.linkedin.com/in/jheimesflutter) · [E-mail](mailto:jheimes.silveira@gmail.com) · Uberlândia, MG — Brasil

</div>

---

## Sobre mim

Engenheiro de Software Mobile com mais de 10 anos de experiência e mais de 8 anos atuando com Flutter/Dart em aplicações financeiras e corporativas de alta disponibilidade. Especialista em arquitetura modular, Clean Architecture, Server-Driven UI, Design Systems e observabilidade.

Experiência em liderança técnica, mentoria, CI/CD, testes automatizados e integração com Android e iOS. Também atuo na padronização de decisões técnicas e na evolução de plataformas mobile escaláveis, priorizando estabilidade, performance e produtividade das equipes.

## Especialidades

- **Flutter e Dart:** aplicações Android e iOS, integração com código nativo e performance
- **Arquitetura mobile:** Clean Architecture, SOLID, MVVM, modularização e monorepo/multirepo
- **Server-Driven UI:** construção de interfaces configuráveis e evolução de jornadas sem releases frequentes
- **Design Systems:** componentes reutilizáveis, design tokens e padronização de interfaces
- **Observabilidade:** traces, métricas, logs correlacionados, OpenTelemetry e Datadog
- **Qualidade e entrega:** testes unitários, de widget e integração, BDD, Mocktail, GitHub Actions e Fastlane
- **Liderança técnica:** padrões arquiteturais, code review, mentoria e alinhamento entre engenharia e produto

## Projetos em destaque e casos reais de aplicação

Os projetos abaixo transformam desafios comuns em demonstrações públicas verificáveis. Cada situação descreve um problema representativo que a solução ajuda a resolver, sem atribuir a projetos open source entregas ou métricas corporativas não realizadas.

### [agent-spec — Desenvolvimento orientado a especificações com IA](https://github.com/jheimes-silveira/agent-spec)

**Situação —** O desenvolvimento assistido por IA pode partir de requisitos ambíguos, perder contexto entre sessões e deixar critérios de validação e decisões arquiteturais implícitos.

**Ação —** Desenvolvi o AgentSpec, um framework de skills, agentes especializados e regras de governança que oferece caminhos proporcionais à complexidade — conversa direta, TaskCard, miniSpec e SDD — com artefatos versionáveis e Quality Gates de QA e revisão arquitetural.

**Transição —** O projeto demonstra como estruturar o desenvolvimento com agentes de IA em etapas verificáveis, mantendo critérios de aceitação, testes e decisões rastreáveis sem exigir o mesmo nível de processo para toda demanda.

### [tagarela-rag-whatsapp — Assistente RAG para WhatsApp](https://github.com/jheimes-silveira/tagarela-rag-whatsapp)

**Situação —** Assistentes de atendimento podem inventar respostas quando não encontram conteúdo suficiente ou exigir integrações comerciais apenas para demonstrar uma jornada completa.

**Ação —** Desenvolvi um assistente open-source em Node.js, Fastify e Evolution API que usa pgvector no Supabase para busca RAG, embeddings locais, respostas fundamentadas por OpenRouter/Groq e transferência explícita para atendimento. O projeto inclui modo MCP opcional, memória de conversa, proteção contra replay e testes com PGlite.

**Transição —** A solução demonstra uma arquitetura didática de atendimento pelo WhatsApp com degradação segura, abstenção honesta sem cobertura e zero dependência de dados reais, servindo como base para estudo, avaliação técnica e evolução para cenários produtivos.

### [trama_ui — Interface modular para Flutter](https://github.com/jheimes-silveira/trama_ui)

**Situação —** Aplicações podem exigir interfaces consistentes, reutilizáveis e fáceis de evoluir, mesmo quando possuem jornadas diferentes e equipes independentes.

**Ação —** Desenvolvi o `trama_ui`, publicado no pub.dev, como uma biblioteca Flutter voltada à criação e composição de interfaces modulares.

**Transição —** O projeto demonstra a aplicação prática de componentes reutilizáveis e pode servir como base para padronização visual, integração com Design Systems e aceleração da entrega de telas.

- [Pacote no pub.dev](https://pub.dev/packages/trama_ui)
- [Código-fonte no GitHub](https://github.com/jheimes-silveira/trama_ui)

### [to_do — Observabilidade com OpenTelemetry e Datadog](https://github.com/jheimes-silveira/to_do)

**Situação —** Aplicações mobile podem gerar logs sem contexto, dificultando a identificação da operação, da tela e da causa de uma falha em produção.

**Ação —** Desenvolvi um laboratório Flutter que correlaciona traces, logs e métricas. O projeto demonstra `TraceID`, `SpanID`, atributos de recurso, propagação W3C Trace Context, exportação OTLP, controle de cardinalidade e conceitos de pipeline com OpenTelemetry Collector e Datadog.

**Transição —** A telemetria fica vinculada a uma jornada completa, criando uma base técnica para investigação de incidentes, análise de latência e diagnóstico automatizado. O Collector e o exportador Datadog são simulados localmente por mocks, documentando uma arquitetura segura sem representar uma conta ou telemetria ativa em produção.

### [schema_build — Server-Driven UI](https://github.com/jheimes-silveira/schema_build)

**Situação —** Empresas que precisam atualizar jornadas, componentes ou mensagens com frequência podem depender de ciclos completos de build e publicação nas lojas.

**Ação —** Desenvolvi uma engine Flutter capaz de criar e atualizar layouts por JSON, separando a descrição da interface da implementação dos componentes.

**Transição —** A solução demonstra como SDUI pode acelerar a evolução de interfaces e facilitar mudanças controladas por configuração. O projeto serve como referência para discutir versionamento, fallback, validação e evolução segura de contratos.

- [Pacote no pub.dev](https://pub.dev/packages/schema_build)
- [Código-fonte no GitHub](https://github.com/jheimes-silveira/schema_build)

### [storybook_ds — Design System](https://github.com/jheimes-silveira/storybook_ds)

**Situação —** Múltiplos times podem implementar a mesma interface de formas diferentes, gerando inconsistências visuais e retrabalho.

**Ação —** Organizei um projeto para catalogar componentes Flutter e demonstrar seu uso em um ambiente próximo ao Storybook.

**Transição —** O repositório oferece uma base para padronização visual, documentação de componentes e reutilização entre funcionalidades ou squads.

- [Pacote no pub.dev](https://pub.dev/packages/storybook_ds)
- [Código-fonte no GitHub](https://github.com/jheimes-silveira/storybook_ds)

### [ft_cli — Automação de desenvolvimento](https://github.com/jheimes-silveira/ft_cli)

**Situação —** A criação manual de estruturas repetitivas pode aumentar o tempo de desenvolvimento e favorecer inconsistências arquiteturais.

**Ação —** Desenvolvi uma CLI para auxiliar na geração de código e na aplicação de padrões do ecossistema Flutter.

**Transição —** A ferramenta demonstra como automatizar tarefas recorrentes e elevar a consistência dos projetos, reduzindo a dependência de conhecimento tácito da equipe.

- [Pacote no pub.dev](https://pub.dev/packages/ft_cli)
- [Código-fonte no GitHub](https://github.com/jheimes-silveira/ft_cli)

### [flutter_micro_frontend — Modularização](https://github.com/jheimes-silveira/flutter_micro_frontend)

**Situação —** Aplicações crescentes podem concentrar regras, navegação e dependências em módulos acoplados.

**Ação —** Criei uma proposta para explorar monorepo, multirepo e microfrontends em Flutter.

**Transição —** O repositório serve como referência para avaliar limites de módulos, contratos entre equipes e estratégias de composição antes da adoção em sistemas reais.

### [architecture_proposal — Arquitetura Flutter](https://github.com/jheimes-silveira/architecture_proposal)

**Situação —** Projetos Flutter podem perder previsibilidade quando responsabilidades da apresentação, domínio e dados são distribuídas sem regras claras.

**Ação —** Organizei uma proposta de arquitetura baseada em Clean Architecture, separação de responsabilidades e princípios SOLID.

**Transição —** O projeto demonstra como estruturar decisões técnicas de forma verificável e cria uma base para comparar alternativas arquiteturais.

## Pacotes publicados no pub.dev

- [ft_cli](https://pub.dev/packages/ft_cli) · [Código-fonte](https://github.com/jheimes-silveira/ft_cli)
- [nuvemshop_api](https://pub.dev/packages/nuvemshop_api) · [Código-fonte](https://github.com/jheimes-silveira/nuvemshop_api)
- [schema_build](https://pub.dev/packages/schema_build) · [Código-fonte](https://github.com/jheimes-silveira/schema_build)
- [storybook_ds](https://pub.dev/packages/storybook_ds) · [Código-fonte](https://github.com/jheimes-silveira/storybook_ds)
- [trama_ui](https://pub.dev/packages/trama_ui) · [Código-fonte](https://github.com/jheimes-silveira/trama_ui)

## Projetos complementares

- [flutter_rag_context_ai](https://github.com/jheimes-silveira/flutter_rag_context_ai) — exploração de RAG e inteligência artificial em Flutter
- [android-library-filterview](https://github.com/jheimes-silveira/android-library-filterview) — biblioteca Android para filtros em listas
- [mvvm-architecture-example](https://github.com/jheimes-silveira/mvvm-architecture-example) — exemplo prático de arquitetura MVVM

## Experiência

Atuei em equipes e produtos de **act digital / Banco BV, Avenue, will bank, CondoConta, Sankhya, Algar Tech e Luizalabs**, em funções de engenharia mobile, liderança técnica e arquitetura. Minha trajetória inclui migração de aplicações para Flutter, evolução de Design Systems, arquitetura modular, jornadas financeiras, observabilidade e automação de entrega.

## Tecnologias principais

`Flutter` · `Dart` · `Dart 3` · `Clean Architecture` · `Server-Driven UI` · `OpenTelemetry` · `OTLP` · `Datadog` · `OpenTelemetry Collector` · `GitHub Actions` · `Fastlane`

## Tecnologias complementares

`BLoC/Cubit` · `Riverpod` · `MobX` · `GetIt` · `Drift` · `Firebase` · `Crashlytics` · `Sentry` · `Kotlin` · `Java` · `Swift` · `Platform Channels` · `BDD` · `Mocktail`

## Contato

- **LinkedIn:** [linkedin.com/in/jheimesflutter](https://www.linkedin.com/in/jheimesflutter)
- **E-mail:** [jheimes.silveira@gmail.com](mailto:jheimes.silveira@gmail.com)

---

<sub>Aberto a oportunidades e conversas sobre engenharia mobile, Flutter, arquitetura de software, observabilidade, SDUI e Design Systems.</sub>
