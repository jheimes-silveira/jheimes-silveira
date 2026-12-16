<div align="center">

# Jheime Silveira

### Senior/Staff Flutter Engineer | Mobile Platform Architect

Flutter mobile platforms for financial products: modular architecture, server-driven UI, design systems, and observability.

**Flutter e Dart · Arquitetura mobile · Server-Driven UI · Observabilidade**

Uberlândia, MG, Brasil

Aberto a oportunidades remotas no Brasil ou híbridas em Uberlândia.

</div>

---

## Sobre mim

Engenheiro de software mobile com mais de 10 anos de experiência, incluindo mais de 8 anos com Flutter e Dart em produtos financeiros, de investimentos e corporativos. Trabalho com arquitetura modular, Clean Architecture, Server-Driven UI, design systems e observabilidade. Também atuo em liderança técnica, definição de padrões, revisão de código, mentoria, CI/CD e integração com Android e iOS.

Minha trajetória inclui a liderança de uma migração de React Native para Flutter e a formação de um time mobile de até 13 profissionais. Busco posições Senior ou Staff em engenharia mobile Flutter, com foco em arquitetura e evolução de plataformas.

## Em destaque

Os repositórios abaixo ilustram o tipo de problema. Cada um prova o que está no código e na documentação públicos. Métricas de produção corporativa ficam no LinkedIn e na conversa.

### [schema_build: Server-Driven UI](https://github.com/jheimes-silveira/schema_build)

**Problema:** Mudar jornada, componente ou mensagem exige, com frequência, um ciclo inteiro de build e publicação nas lojas.

**Prova:** Engine Flutter que descreve o layout em JSON e separa esse contrato da implementação dos componentes, com builder visual para montar e atualizar a interface.

**Resultado:** Pacote publicado no [pub.dev](https://pub.dev/packages/schema_build), base pública para discutir versionamento, fallback e validação de contrato.

**Status:** Em evolução.

### [agent-spec: Especificação antes do código](https://github.com/jheimes-silveira/agent-spec)

**Problema:** Desenvolvimento com agentes de IA parte de requisito ambíguo, perde contexto entre sessões e deixa critério de aceite e decisão de arquitetura implícitos.

**Prova:** Framework de skills, agentes e regras. O processo muda de tamanho conforme a demanda, do ajuste pequeno à especificação completa, com artefatos versionados e gates de qualidade e de arquitetura.

**Resultado:** Critérios de aceitação, testes e decisões de arquitetura ficam em arquivos versionados.

**Status:** Ativo.

### [to_do: Observabilidade mobile](https://github.com/jheimes-silveira/to_do)

**Problema:** Log de aplicativo mobile sem contexto não diz qual operação, qual tela e qual causa produziram a falha.

**Prova:** Laboratório Flutter (tarefas, Clean Architecture, BLoC e Drift) que correlaciona trace, log e métrica com `TraceID`, `SpanID`, contexto W3C, exportação OTLP e controle de cardinalidade. O Collector e o Datadog rodam simulados por mock. Um agente lê essa telemetria por MCP.

**Resultado:** A jornada fica amarrada a um identificador, e as práticas estão cobertas por teste no repositório, sem conta de observabilidade em produção. Guia em [doc/README.md](https://github.com/jheimes-silveira/to_do/blob/main/doc/README.md).

**Status:** Laboratório público.

### [trama_ui: Design system em Flutter](https://github.com/jheimes-silveira/trama_ui)

**Problema:** Times diferentes reconstroem a mesma interface e a jornada perde consistência.

**Prova:** Biblioteca Flutter para compor interface com tokens e temas claro e escuro.

**Resultado:** Pacote publicado no [pub.dev](https://pub.dev/packages/trama_ui).

**Status:** Em evolução.

### [tagarela-rag-whatsapp: Assistente de WhatsApp com RAG](https://github.com/jheimes-silveira/tagarela-rag-whatsapp)

**Problema:** Assistente de atendimento inventa resposta quando a base não cobre a pergunta, ou só existe atrás de integração comercial.

**Prova:** Assistente didático em Node.js, Fastify e Evolution API, com busca RAG em pgvector, embeddings locais e modelo plugável (OpenRouter e Groq). A base do repositório é fictícia. Sem cobertura, a resposta é abstenção. Há transferência explícita para atendimento, proteção contra replay e modo MCP opcional.

**Resultado:** Suíte Vitest com PGlite e [runbook](https://github.com/jheimes-silveira/tagarela-rag-whatsapp/blob/master/runbook.md) para subir a demonstração.

**Status:** Demonstração pública.

## Projetos secundários

Estudos, propostas e pacotes em diferentes estágios de maturidade. Os projetos em destaque acima são a melhor entrada para conhecer meu trabalho.

- [storybook_ds](https://github.com/jheimes-silveira/storybook_ds): catálogo de componentes Flutter, no estilo Storybook. [pub.dev](https://pub.dev/packages/storybook_ds) · [demo](https://showroom-ds.web.app)
- [ft_cli](https://github.com/jheimes-silveira/ft_cli): CLI para gerar estrutura de Clean Architecture em Flutter e Dart. [pub.dev](https://pub.dev/packages/ft_cli)
- [flutter_micro_frontend](https://github.com/jheimes-silveira/flutter_micro_frontend): monólito, monorepo e multirepo em Flutter
- [architecture_proposal](https://github.com/jheimes-silveira/architecture_proposal): proposta de Clean Architecture e SOLID em Flutter
- [nuvemshop_api](https://github.com/jheimes-silveira/nuvemshop_api): cliente Dart da API Nuvemshop/Tiendanube. [pub.dev](https://pub.dev/packages/nuvemshop_api)
- [flutter_rag_context_ai](https://github.com/jheimes-silveira/flutter_rag_context_ai): exploração de RAG em Flutter
- [android-library-filterview](https://github.com/jheimes-silveira/android-library-filterview): biblioteca Android para filtro de listas
- [mvvm-architecture-example](https://github.com/jheimes-silveira/mvvm-architecture-example): exemplo de MVVM

## Experiência

O detalhe de cada passagem, com entregas e competências, está no [currículo](curriculo.md).

- **act digital**: Engenheiro de Software Mobile Sênior · jan 2026 a atual · Uberlândia. Alocado no Banco BV, em pagamentos e mobilidade: microapps Flutter, jornadas transacionais e observabilidade em produção.
- **Avenue**: Mobile Engineer · mai 2024 a dez 2025. Framework de Server-Driven UI, SDK isolado de componentes e push notifications.
- **will bank**: Staff Engineer · set 2023 a abr 2024. Liderança de 7 desenvolvedores no Design System, Storybook e acessibilidade WCAG.
- **CondoConta**: Tech Lead Flutter · set 2021 a ago 2023 · Florianópolis. Migração de React Native para Flutter e formação de um time de 10 a 13 pessoas.
- **Banco BV**: Senior Flutter Developer · mar 2020 a ago 2021. Pagamentos PJ, modularização e Server-Driven UI. Contratação direta, anterior à alocação pela act digital.
- **Sankhya**: Mobile Developer Flutter · mai 2018 a mar 2020 · Uberlândia. ERP offline-first e transição de Android nativo para Flutter.
- **Algar Tech**: Desenvolvedor React Native · jun 2016 a mai 2018 · Uberlândia.
- **Luizalabs**: Desenvolvedor · jan 2014 a jun 2016 · Uberlândia. Android nativo e sistemas corporativos.

## 🛠️ Ferramentas e Tecnologias

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Fastlane](https://img.shields.io/badge/Fastlane-00F200?style=for-the-badge&logo=fastlane&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## 🌐 Minhas Redes

<p align="left">
  Sinta-se à vontade para entrar em contato:
</p>

<a href="https://www.linkedin.com/in/jheimesflutter" title="LinkedIn" target="_blank">
<img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://wa.me/5534992263418" title="WhatsApp" target="_blank">
<img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"/></a>
<a href="mailto:jheimes.silveira@gmail.com" title="E-mail" target="_blank">
<img src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"/></a>
<a href="https://github.com/jheimes-silveira" title="GitHub" target="_blank">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

## Foco atual

Dezembro de 2026: Server-Driven UI, observabilidade mobile, design system em Flutter e especificação para desenvolvimento com agentes de IA.
