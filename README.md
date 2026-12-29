# Antonio Junior dos Santos

**Desenvolvedor Full-Stack · Node.js · TypeScript · Go · .NET · IA aplicada (RAG, Tool Calling, MCP)**  
Itajaí, SC · Aberto a oportunidades (remoto, híbrido ou presencial)

Construo e mantenho sistemas que **rodam em produção e são usados todos os dias**: ERP corporativo, SaaS multi-tenant, cobrança bancária com emissão fiscal automática, marketplace e gestão financeira. Trabalho de ponta a ponta, da modelagem do banco ao deploy e ao suporte ao usuário final.

Meu foco atual é levar LLMs para dentro de sistemas reais **com segurança**: RAG sobre dados da empresa, tool calling que respeita as permissões do usuário e servidores MCP para observabilidade e depuração.

---

## Projetos

Cada nome leva ao estudo de caso: problema, arquitetura, decisões técnicas e telas.

| Sistema | O que é | Destaques técnicos |
|---|---|---|
| **[S3E System PRO](https://antonio-junior.vercel.app/projetos/s3e-system-pro)** | ERP de uma empresa de engenharia elétrica, em uso diário desde 2025 | Orçamentos, obras/OS, estoque, compras, financeiro (fluxo de caixa, DRE) e RH · NF-e/NFS-e com XML, SOAP e assinatura digital · assistente de IA com 15+ ferramentas · **~40% menos tempo para gerar orçamentos** |
| **[Grappy](https://antonio-junior.vercel.app/projetos/grappy)** | SaaS de ERP + e-commerce multi-tenant e multi-filial | NestJS · PostgreSQL com Row-Level Security · filas com BullMQ/Redis · tempo real com Socket.io · NF-e/NFC-e · assinaturas via Asaas · logs e métricas do Prometheus num painel superadmin próprio · **800+ arquivos de teste no CI** |
| **[Contabilidade Santa Catarina](https://antonio-junior.vercel.app/projetos/honorarios-contabeis)** | Cobrança bancária com emissão automática de NFS-e para um escritório de contabilidade | Fastify · API do Itaú com mTLS e OAuth2 · Cora · webhook só como gatilho, com conferência na API · Focus NFe · assinatura de PDF com certificado A1 · deploy em VPS com Docker |
| **[PD Gesso Financy](https://antonio-junior.vercel.app/projetos/pd-gesso-financy)** | Gestão financeira e operacional de uma empreiteira de drywall | Next.js · Supabase · autorização no banco com RLS · Edge Functions para operações administrativas · operações financeiras em transação (RPC) · Vitest |
| **[GEMLink](https://antonio-junior.vercel.app/projetos/gemlink)** | Marketplace de gemas e metais preciosos | Fastify · chat via WebSocket · validação documental e prova de vida · rate limiting e Zod · Cloudflare (SSL Full Strict) |
| **[TheLive](https://antonio-junior.vercel.app/projetos/thelive)** | Transmissão ao vivo para várias plataformas ao mesmo tempo (funcional, fora do ar no momento) | Back-end em **Go + gRPC** · BFF em TanStack Start · ingestão RTMP/WHIP (MediaMTX) · um processo FFmpeg por destino · OAuth 2.0 com YouTube, Twitch, Kick e Facebook |
| **[Gateway Fiscal 2J](https://antonio-junior.vercel.app/projetos/gateway-fiscal)** | API própria de emissão fiscal (em desenvolvimento) | **C# / .NET 10** · ACBrLib como motor · API e Worker separados · PostgreSQL · Docker |

> O código desses sistemas pertence aos clientes e é privado. O [portfólio](https://antonio-junior.vercel.app) mostra o que dá para mostrar.

---

## IA aplicada em produção

- **Assistente no ERP com tool calling** sobre dados internos (financeiro, estoque, OS, compras, agenda e WhatsApp), com LLM local via Ollama (Qwen3) e Gemini como fallback.
- **RAG com PostgreSQL + pgvector**: embeddings de 768 dimensões, índice **HNSW** por similaridade de cosseno e **busca híbrida** com full-text em português.
- **Atendente no WhatsApp** com transcrição de áudio (Whisper self-hosted) e guardrails de entrada e saída contra vazamento de dados internos.
- **Servidores MCP** para leitura de logs e depuração assistida por IA, e um agente que reinicia e escala containers.

---

## Stack

- **Back-end:** Node.js, TypeScript, NestJS, Fastify, Express, Go (gRPC), C# / .NET, REST, WebSockets, OAuth 2.0, JWT, Zod
- **Front-end:** React, Next.js (App Router, SSR), TanStack Start/Router/Query, Tailwind CSS, shadcn/ui, Zustand
- **Dados:** PostgreSQL (RLS, migrations), pgvector, Prisma, Redis, BullMQ, Supabase, MongoDB
- **Infra:** Docker, Docker Compose, Traefik, Cloudflare, VPS Linux, TrueNAS (self-hosted), GitHub Actions, Prometheus
- **Qualidade:** Jest, Vitest, Testing Library, Playwright (E2E), Supertest
- **Integrações:** NF-e/NFC-e/NFS-e, Focus NFe, ACBrLib, API do Itaú (mTLS), Cora, Asaas, BrasilAPI, APIs do YouTube, Facebook, Twitch e Kick

---

## Como eu trabalho

- **Do requisito ao suporte.** Levanto os requisitos com quem vai usar, entrego e atendo o usuário quando algo quebra.
- **Testes antes do deploy.** 200+ arquivos de teste no ERP, 800+ no Grappy, E2E com Playwright e CI no GitHub Actions.
- **IA como ferramenta de engenharia.** Uso Claude Code e Cursor no dia a dia. Eu defino a arquitetura e reviso, testo e valido cada mudança antes de ela ir para produção.

---

## Contato

[Portfólio](https://antonio-junior.vercel.app) · [WhatsApp](https://wa.me/5547996362471) · [antoniojrtech@gmail.com](mailto:antoniojrtech@gmail.com)

Tecnólogo em Análise e Desenvolvimento de Sistemas, Univali (conclusão prevista em 2027)
