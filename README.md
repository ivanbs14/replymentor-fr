# ReplyMentor — Frontend

**AI-powered conversation assistant | Next.js · React · TypeScript**

Interface web do ReplyMentor, um MVP que usa IA generativa (LLMs) e transcrição de áudio para analisar conversas e apoiar a geração de respostas contextualizadas em interações profissionais.

Backend: [ReplyMentor API](https://github.com/ivanbs14/replymentor-bk).

## O que este projeto demonstra

- Next.js App Router e componentes React.
- Fluxos de sessão, contexto e comunicação com uma API REST.
- Gerenciamento de estado com Zustand e consultas assíncronas com TanStack Query.
- Contratos TypeScript, tratamento de erros de API e de sessão.
- Testes de componentes, contratos e fluxos críticos com Vitest, Testing Library e Playwright.
- Workflow de CI no GitHub Actions com lint, cobertura, build e testes end-to-end.

## Arquitetura

```text
Usuário → Next.js / React
          ↕ Estado (Zustand) e consultas (TanStack Query)
          ↕ API REST
          NestJS → Prisma / PostgreSQL
                 → LLM (Gemini / OpenAI / Ollama)
                 → Whisper (transcrição)
```

A interface consome a API; as integrações com os modelos são responsabilidade do backend.

## Execução local

```bash
npm ci
npm run dev
```

Acesse http://localhost:3000. Inicie também o backend e configure a variável `NEXT_PUBLIC_API_BASE_URL` caso a API esteja em um endereço diferente de `http://localhost:3001`.

## Scripts

| Comando | Finalidade |
| --- | --- |
| `npm run build` | Build |
| `npm run lint` | Análise estática |
| `npm test` | Testes Vitest |
| `npm run test:coverage` | Cobertura |
| `npm run test:e2e` | Testes Playwright |

Os testes end-to-end dependem da configuração do ambiente de teste.

## Author

[Ivan Barbosa — Full Stack Software Engineer](https://github.com/ivanbs14) · [LinkedIn](https://www.linkedin.com/in/ivanbarbosa2/)
