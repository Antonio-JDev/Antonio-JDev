# Antonio Junior dos Santos

**Desenvolvedor Back-end e AI Engineer · Node.js · TypeScript · Go · .NET · RAG, Tool Calling e MCP**  
Itajaí, SC · Aberto a oportunidades (remoto, híbrido ou presencial)

Construo e mantenho sistemas que **rodam em produção e são usados todos os dias**: ERP corporativo, SaaS multi-tenant, cobrança bancária com emissão fiscal automática, marketplace e gestão financeira. Trabalho de ponta a ponta, da modelagem do banco ao deploy e ao suporte ao usuário final.

Meu foco atual é levar LLMs para dentro de sistemas reais **com segurança**: RAG sobre dados da empresa, tool calling que respeita as permissões do usuário e servidores MCP para observabilidade e depuração.

---

## Projetos

O nome leva ao estudo de caso no portfólio (problema, solução e telas). A última coluna leva ao repositório público com os diagramas e o porquê de cada decisão de arquitetura.

| Sistema | O que é | Destaques técnicos | Arquitetura |
|---|---|---|---|
| **[S3E System PRO](https://antonio-junior.vercel.app/projetos/s3e-system-pro)** | ERP de uma empresa de engenharia elétrica, em uso diário desde 2025 | Orçamentos, obras/OS, estoque, compras, financeiro (fluxo de caixa, DRE) e RH · NF-e/NFS-e com XML, SOAP e assinatura digital · assistente de IA com 15+ ferramentas · **~40% menos tempo para gerar orçamentos** | [diagramas e decisões](https://github.com/Antonio-JDev/s3e-system-pro-architecture) |
| **[Grappy](https://antonio-junior.vercel.app/projetos/grappy)** | SaaS de ERP + e-commerce multi-tenant e multi-filial | NestJS · PostgreSQL com Row-Level Security · filas com BullMQ/Redis · tempo real com Socket.io · NF-e/NFC-e · assinaturas via Asaas · logs e métricas do Prometheus num painel superadmin próprio · **860+ arquivos de teste no CI** | [diagramas e decisões](https://github.com/Antonio-JDev/grappy-architecture) |
| **[Contabilidade Santa Catarina](https://antonio-junior.vercel.app/projetos/honorarios-contabeis)** | Cobrança bancária com emissão automática de NFS-e para um escritório de contabilidade | Fastify · API do Itaú com mTLS e OAuth2 · Cora · webhook só como gatilho, com conferência na API · Focus NFe · assinatura de PDF com certificado A1 · deploy em VPS com Docker | [diagramas e decisões](https://github.com/Antonio-JDev/honorarios-contabeis-architecture) |
| **[PD Gesso Financy](https://antonio-junior.vercel.app/projetos/pd-gesso-financy)** | Gestão financeira e operacional de uma empreiteira de drywall | Next.js · Supabase · autorização no banco com RLS · Edge Functions para operações administrativas · operações financeiras em transação (RPC) · Vitest | [diagramas e decisões](https://github.com/Antonio-JDev/pd-gesso-financy-architecture) |
| **[GEMLink](https://antonio-junior.vercel.app/projetos/gemlink)** | Marketplace de gemas e metais preciosos | Fastify · chat via WebSocket · validação documental e prova de vida · rate limiting e Zod · Cloudflare (SSL Full Strict) | [diagramas e decisões](https://github.com/Antonio-JDev/gemlink-architecture) |
| **[TheLive](https://antonio-junior.vercel.app/projetos/thelive)** | Transmissão ao vivo para várias plataformas ao mesmo tempo (funcional, fora do ar no momento) | Back-end em **Go + gRPC** · BFF em TanStack Start · ingestão RTMP/WHIP (MediaMTX) · um processo FFmpeg por destino · OAuth 2.0 com YouTube, Twitch, Kick e Facebook | [diagramas e decisões](https://github.com/Antonio-JDev/thelive-architecture) |
| **[Gateway Fiscal 2J](https://antonio-junior.vercel.app/projetos/gateway-fiscal)** | API própria de emissão fiscal (em desenvolvimento) | **C# / .NET 10** · ACBrLib como motor · API e Worker separados · PostgreSQL · Docker | [diagramas e decisões](https://github.com/Antonio-JDev/gateway-fiscal-architecture) |

> O código desses sistemas pertence aos clientes e é privado. Os repositórios `*-architecture` documentam como cada um foi pensado: diagramas, fluxos e decisões técnicas.

---

## IA aplicada em produção

- **Assistente no ERP com tool calling** sobre dados internos (financeiro, estoque, OS, compras, agenda e WhatsApp), com LLM local via Ollama (Qwen3) e Gemini como fallback.
- **RAG com PostgreSQL + pgvector**: embeddings de 768 dimensões, índice **HNSW** por similaridade de cosseno e **busca híbrida** com full-text em português.
- **Atendente no WhatsApp** com transcrição de áudio (Whisper self-hosted) e guardrails de entrada e saída contra vazamento de dados internos.
- **Servidores MCP** para leitura de logs e depuração assistida por IA, e um agente que reinicia e escala containers.

---

## Stack

**Back-end**

<p>
<img src="https://skillicons.dev/icons?i=nodejs,ts,nestjs,express,go,cs,dotnet&perline=12" alt="nodejs, ts, nestjs, express, go, cs, dotnet" /><br/>
<img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white" alt="Fastify" /> <img src="https://img.shields.io/badge/gRPC-244c5a?style=flat-square" alt="gRPC" /> <img src="https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.io" /> <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod" /> <img src="https://img.shields.io/badge/OAuth%202.0-4f8cff?style=flat-square" alt="OAuth 2.0" /> <img src="https://img.shields.io/badge/mTLS-4f8cff?style=flat-square" alt="mTLS" /> <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=white" alt="Swagger" />
</p>

<sub>Node.js, TypeScript, NestJS, Fastify, Express, Go (gRPC, Protobuf, sqlc), C# / .NET (ASP.NET Core), REST, WebSockets, OAuth 2.0, mTLS, JWT, Zod</sub>

**IA aplicada**

<p>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" /> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" /> <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" /> <img src="https://img.shields.io/badge/RAG-4f8cff?style=flat-square" alt="RAG" /> <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square" alt="pgvector" /> <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square" alt="Whisper" /> <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
</p>

<sub>RAG com pgvector (HNSW) e busca híbrida, tool calling, servidores MCP, guardrails, LLM local com Ollama (Qwen3), Gemini, Whisper</sub>

**Dados**

<p>
<img src="https://skillicons.dev/icons?i=postgres,prisma,redis,supabase,mongodb&perline=12" alt="postgres, prisma, redis, supabase, mongodb" /><br/>
<img src="https://img.shields.io/badge/BullMQ-DC382D?style=flat-square" alt="BullMQ" /> <img src="https://img.shields.io/badge/PgBouncer-336791?style=flat-square" alt="PgBouncer" /> <img src="https://img.shields.io/badge/Row--Level%20Security-336791?style=flat-square" alt="Row-Level Security" />
</p>

<sub>PostgreSQL (RLS, migrations, PgBouncer), pgvector, Prisma, Redis, BullMQ, Supabase, MongoDB</sub>

**Infra e DevOps**

<p>
<img src="https://skillicons.dev/icons?i=docker,linux,debian,nginx,cloudflare,githubactions,prometheus&perline=12" alt="docker, linux, debian, nginx, cloudflare, githubactions, prometheus" /><br/>
<img src="https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" alt="Traefik" /> <img src="https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white" alt="FFmpeg" /> <img src="https://img.shields.io/badge/TrueNAS-0095D5?style=flat-square" alt="TrueNAS" />
</p>

<sub>Docker, Docker Compose, Traefik, Nginx, Cloudflare (SSL Full Strict), VPS Linux, TrueNAS, GitHub Actions, Prometheus, cAdvisor</sub>

**Front-end**

<p>
<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite,flutter&perline=12" alt="react, nextjs, tailwind, vite, flutter" /><br/>
<img src="https://img.shields.io/badge/TanStack-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack" /> <img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square" alt="shadcn/ui" />
</p>

<sub>React, Next.js (App Router, SSR), TanStack Start/Router/Query, Tailwind CSS, shadcn/ui, Zustand, Flutter</sub>

**Qualidade**

<p>
<img src="https://skillicons.dev/icons?i=jest,vitest&perline=12" alt="jest, vitest" /><br/>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright" /> <img src="https://img.shields.io/badge/Testing%20Library-E33332?style=flat-square" alt="Testing Library" /> <img src="https://img.shields.io/badge/xUnit-512BD4?style=flat-square" alt="xUnit" />
</p>

<sub>Jest, Vitest, Testing Library, Playwright (E2E), Supertest, xUnit</sub>

**Integrações:** NF-e/NFC-e/NFS-e, Focus NFe, ACBrLib, API do Itaú (mTLS), Cora, Asaas, BrasilAPI, APIs do YouTube, Facebook, Twitch e Kick

---

## Como eu trabalho

- **Do requisito ao suporte.** Levanto os requisitos com quem vai usar, entrego e atendo o usuário quando algo quebra.
- **Testes antes do deploy.** 250+ arquivos de teste no ERP, 860+ no Grappy, E2E com Playwright e CI no GitHub Actions.
- **IA como ferramenta de engenharia.** Uso Claude Code e Cursor no dia a dia. Eu defino a arquitetura e reviso, testo e valido cada mudança antes de ela ir para produção.

---

## Contato

[Portfólio](https://antonio-junior.vercel.app) · [Currículo (PDF)](https://antonio-junior.vercel.app/assets/cv/curriculo-antonio-junior.pdf) · [WhatsApp](https://wa.me/5547996362471) · [antoniojrtech@gmail.com](mailto:antoniojrtech@gmail.com)

Tecnólogo em Análise e Desenvolvimento de Sistemas, Univali (conclusão prevista em 2027)
