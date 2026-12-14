<div align="center">

# Jheime Silveira

### Senior Flutter Engineer | Mobile Software Architect

Mobile architect for Flutter products: modular architecture, server-driven UI, design systems, and observability.

**Flutter e Dart · Arquitetura mobile · Server-Driven UI · Observabilidade**

Uberlândia, MG — Brasil

Aberto a oportunidades e conversas sobre engenharia mobile, arquitetura Flutter, observabilidade, Server-Driven UI e design systems.

[LinkedIn](https://www.linkedin.com/in/jheimesflutter) · [E-mail](mailto:jheimes.silveira@gmail.com)

</div>

---

## Sobre mim

Engenheiro de software mobile com mais de 10 anos de experiência e mais de 8 anos em Flutter/Dart, em produtos financeiros e corporativos de alta disponibilidade. Trabalho com arquitetura modular, Clean Architecture, Server-Driven UI, design systems e observabilidade, e com liderança técnica: padrão, revisão, mentoria, CI/CD e integração Android e iOS.

## Em destaque

Os repositórios abaixo ilustram o tipo de problema. Cada um prova o que está no código e na documentação públicos. Métricas de produção corporativa ficam no LinkedIn e na conversa.

### [schema_build — Server-Driven UI](https://github.com/jheimes-silveira/schema_build)

**Problema —** Mudar jornada, componente ou mensagem exige, com frequência, um ciclo inteiro de build e publicação nas lojas.

**Prova —** Engine Flutter que descreve o layout em JSON e separa esse contrato da implementação dos componentes, com builder visual para montar e atualizar a interface.

**Resultado —** Pacote publicado no [pub.dev](https://pub.dev/packages/schema_build), base pública para discutir versionamento, fallback e validação de contrato.

**Status —** Em evolução.

### [agent-spec — Especificação antes do código](https://github.com/jheimes-silveira/agent-spec)

**Problema —** Desenvolvimento com agentes de IA parte de requisito ambíguo, perde contexto entre sessões e deixa critério de aceite e decisão de arquitetura implícitos.

**Prova —** Framework de skills, agentes e regras. O processo muda de tamanho conforme a demanda, do ajuste pequeno à especificação completa, com artefatos versionados e gates de qualidade e de arquitetura.

**Resultado —** Critérios de aceitação, testes e decisões de arquitetura ficam em arquivos versionados.

**Status —** Ativo.

### [to_do — Observabilidade mobile](https://github.com/jheimes-silveira/to_do)

**Problema —** Log de aplicativo mobile sem contexto não diz qual operação, qual tela e qual causa produziram a falha.

**Prova —** Laboratório Flutter (tarefas, Clean Architecture, BLoC e Drift) que correlaciona trace, log e métrica com `TraceID`, `SpanID`, contexto W3C, exportação OTLP e controle de cardinalidade. O Collector e o Datadog rodam simulados por mock. Um agente lê essa telemetria por MCP.

**Resultado —** A jornada fica amarrada a um identificador, e as práticas estão cobertas por teste no repositório, sem conta de observabilidade em produção. Guia em [doc/README.md](https://github.com/jheimes-silveira/to_do/blob/main/doc/README.md).

**Status —** Laboratório público.

### [trama_ui — Design system em Flutter](https://github.com/jheimes-silveira/trama_ui)

**Problema —** Times diferentes reconstroem a mesma interface e a jornada perde consistência.

**Prova —** Biblioteca Flutter para compor interface com tokens e temas claro e escuro.

**Resultado —** Pacote publicado no [pub.dev](https://pub.dev/packages/trama_ui).

**Status —** Em evolução.

### [tagarela-rag-whatsapp — Assistente de WhatsApp com RAG](https://github.com/jheimes-silveira/tagarela-rag-whatsapp)

**Problema —** Assistente de atendimento inventa resposta quando a base não cobre a pergunta, ou só existe atrás de integração comercial.

**Prova —** Assistente didático em Node.js, Fastify e Evolution API, com busca RAG em pgvector, embeddings locais e modelo plugável (OpenRouter e Groq). A base do repositório é fictícia. Sem cobertura, a resposta é abstenção. Há transferência explícita para atendimento, proteção contra replay e modo MCP opcional.

**Resultado —** Suíte Vitest com PGlite e [runbook](https://github.com/jheimes-silveira/tagarela-rag-whatsapp/blob/master/runbook.md) para subir a demonstração.

**Status —** Demonstração pública.

## Laboratório

Explorações e pacotes fora da vitrine. O rótulo indica estudo, proposta ou pacote ainda em amadurecimento.

- [storybook_ds](https://github.com/jheimes-silveira/storybook_ds) — catálogo de componentes Flutter, no estilo Storybook. [pub.dev](https://pub.dev/packages/storybook_ds) · [demo](https://showroom-ds.web.app)
- [ft_cli](https://github.com/jheimes-silveira/ft_cli) — CLI para gerar estrutura de Clean Architecture em Flutter e Dart. [pub.dev](https://pub.dev/packages/ft_cli)
- [flutter_micro_frontend](https://github.com/jheimes-silveira/flutter_micro_frontend) — monólito, monorepo e multirepo em Flutter
- [architecture_proposal](https://github.com/jheimes-silveira/architecture_proposal) — proposta de Clean Architecture e SOLID em Flutter
- [nuvemshop_api](https://github.com/jheimes-silveira/nuvemshop_api) — cliente Dart da API Nuvemshop/Tiendanube. [pub.dev](https://pub.dev/packages/nuvemshop_api)
- [flutter_rag_context_ai](https://github.com/jheimes-silveira/flutter_rag_context_ai) — exploração de RAG em Flutter
- [android-library-filterview](https://github.com/jheimes-silveira/android-library-filterview) — biblioteca Android para filtro de listas
- [mvvm-architecture-example](https://github.com/jheimes-silveira/mvvm-architecture-example) — exemplo de MVVM

## Experiência

Engenharia mobile, liderança técnica e arquitetura em **act digital / Banco BV**, **Avenue**, **will bank**, **CondoConta**, **Sankhya**, **Algar Tech** e **Luizalabs**. O trabalho inclui migração para Flutter, design systems, arquitetura modular, jornadas financeiras, observabilidade e automação de entrega. Período e papel de cada passagem estão no [LinkedIn](https://www.linkedin.com/in/jheimesflutter).

## Stack

Flutter, Dart, Clean Architecture, Server-Driven UI, OpenTelemetry, GitHub Actions e Fastlane. Integração nativa com Kotlin e Swift quando o produto pede.

## Foco atual

Dezembro de 2026: Server-Driven UI, observabilidade mobile, design system em Flutter e especificação para desenvolvimento com agentes de IA.
