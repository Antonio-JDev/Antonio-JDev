# Antonio Junior dos Santos

**Desenvolvedor Full-Stack · Node.js · TypeScript · Go · IA aplicada (RAG, Tool Calling, MCP)**  
Itajaí, SC · Aberto a oportunidades (remoto, híbrido ou presencial)

Construo e mantenho sistemas que **rodam em produção e são usados todos os dias**: ERP corporativo, SaaS multi-tenant, marketplace e plataforma de transmissão ao vivo. Trabalho de ponta a ponta, da modelagem do banco ao deploy e ao suporte ao usuário final.

Meu foco atual é levar LLMs para dentro de sistemas reais **com segurança**: RAG sobre dados da empresa, tool calling que respeita as permissões do usuário e servidores MCP para observabilidade e depuração.

---

## Em produção

| Sistema | O que é | Destaques técnicos |
|---|---|---|
| **S3E System PRO** | ERP de uma empresa de engenharia elétrica, em uso diário desde 2025 | Orçamentos, obras/OS, estoque, compras, financeiro (fluxo de caixa, DRE) e RH · NF-e/NFS-e com XML, SOAP e assinatura digital · assistente de IA com 15+ ferramentas · **~40% menos tempo para gerar orçamentos** |
| **[Grappy](https://grappy.com.br)** | SaaS de ERP + e-commerce multi-tenant e multi-filial | NestJS · PostgreSQL com Row-Level Security · filas com BullMQ/Redis · tempo real com Socket.io · NF-e/NFC-e · assinaturas via Asaas · **800+ arquivos de teste no CI** |
| **[TheLive](https://thelive.com.br)** | Transmissão ao vivo para várias plataformas ao mesmo tempo | Back-end em **Go + gRPC** · BFF em TanStack Start · ingestão RTMP/WHIP (MediaMTX) · FFmpeg retransmitindo para YouTube, Facebook, Twitch e Kick · OAuth 2.0 |
| **[GEMLink](https://gemlink.com.br)** | Marketplace de gemas e metais preciosos | Fastify · chat via WebSocket · validação documental e prova de vida · rate limiting e Zod · Cloudflare (SSL Full Strict) |

> O código desses sistemas pertence aos clientes e é privado. Arquitetura, decisões técnicas e telas estão no [portfólio](https://antonio-junior.vercel.app).

---

## IA aplicada em produção

- **Assistente no ERP com tool calling** sobre dados internos (financeiro, estoque, OS, compras, agenda e WhatsApp), com LLM local via Ollama (Qwen3) e Gemini como fallback.
- **RAG com PostgreSQL + pgvector**: embeddings de 768 dimensões, índice **HNSW** por similaridade de cosseno e **busca híbrida** com full-text em português.
- **Atendente no WhatsApp** com transcrição de áudio (Whisper self-hosted) e guardrails de entrada e saída contra vazamento de dados internos.
- **Servidores MCP** para leitura de logs e depuração assistida por IA, e um agente que reinicia e escala containers.

---

## Stack

- **Back-end:** Node.js, TypeScript, NestJS, Fastify, Express, Go (gRPC), REST, WebSockets, OAuth 2.0, JWT, Zod
- **Front-end:** React, Next.js (App Router, SSR), TanStack Start/Router/Query, Tailwind CSS, shadcn/ui, Zustand
- **Dados:** PostgreSQL (RLS, migrations), pgvector, Prisma, Redis, BullMQ, Supabase, MongoDB
- **Infra:** Docker, Docker Compose, Traefik, Cloudflare, VPS Linux, TrueNAS (self-hosted), GitHub Actions, Sentry, Prometheus
- **Qualidade:** Jest, Vitest, Testing Library, Playwright (E2E), Supertest
- **Integrações:** NF-e/NFC-e/NFS-e, Focus NFe, Asaas, BrasilAPI, APIs do YouTube, Facebook, Twitch e Kick

---

## Como eu trabalho

- **Do requisito ao suporte.** Levanto os requisitos com quem vai usar, entrego e atendo o usuário quando algo quebra.
- **Testes antes do deploy.** 200+ arquivos de teste no ERP, 800+ no Grappy, E2E com Playwright e CI no GitHub Actions.
- **IA como ferramenta de engenharia.** Uso Claude Code e Cursor no dia a dia. Eu defino a arquitetura e reviso, testo e valido cada mudança antes de ela ir para produção.

---

## Contato

[Portfólio](https://antonio-junior.vercel.app) · [LinkedIn](https://www.linkedin.com/in/antonio-jdev) · [antoniojrtech@gmail.com](mailto:antoniojrtech@gmail.com)

Tecnólogo em Análise e Desenvolvimento de Sistemas, Univali (conclusão prevista em 2027)
