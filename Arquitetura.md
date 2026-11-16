# Arquitetura

## Visão geral

```
                          Internet
                             │ HTTP :80 (única porta pública)
                 ┌───────────▼────────────┐
  Usuários ────▶ │ Nginx                  │  /       → frontend (HTML + Tailwind + JS)
 (navegadores)   │ rate limit · headers   │  /api/*  → backend:8000
                 └───────────┬────────────┘
         rede Docker interna │ (logpose-net)
                 ┌───────────▼────────────┐         HTTPS
                 │ Backend FastAPI        │ ──────────────▶ Google Gemini API
                 │ async · non-root       │ ──────────────▶ onepieceapi.com (só em cache miss)
                 └───────────┬────────────┘
                 ┌───────────▼────────────┐
                 │ Redis (cache, TTL 1h)  │
                 └────────────────────────┘
```

Apenas o **Nginx** publica porta (80). Backend e Redis ficam na rede interna do Docker.

## Módulos do backend (`backend/app/`)

| Arquivo | Responsabilidade |
|---|---|
| `main.py` | Rotas: `POST /api/chat`, `GET /api/health`, `GET /api/arcs`, Swagger em `/api/docs` |
| `agent.py` | Loop de *Function Calling* com o Gemini (até `MAX_TOOL_ROUNDS` rodadas) |
| `tools.py` | Declaração das ferramentas, execução (`ToolRunner`) e montagem/validação dos cards |
| `onepiece_api.py` | Cliente `httpx` da onepieceapi.com com cache e busca local normalizada |
| `cache.py` | Cache JSON no Redis; se o Redis cair, o app continua sem cache |
| `prompts.py` | Lista de arcos (cronologia) e *system instruction* |
| `schemas.py` | Contratos Pydantic de entrada e saída |
| `config.py` | Variáveis de ambiente |

## Fluxo de uma pergunta

1. O navegador envia `POST /api/chat` com `message`, `current_arc` e as últimas mensagens de `history`.
2. O backend valida o arco e monta um *system instruction* específico para ele.
3. O Gemini decide se precisa de dados e pede ferramentas (ex.: `search_characters("Zoro")`).
4. O `ToolRunner` executa as ferramentas em paralelo, consultando o Redis e, em *cache miss*, a onepieceapi.com.
5. O modelo escolhe o que mostrar nos cards (`show_cards`) e escreve a resposta.
6. O backend devolve `{ "reply": "...", "cards": [...] }` na mesma conexão.

Na última rodada de ferramentas, o backend desliga o *function calling* (`mode=NONE`) para forçar uma resposta em texto.

## Ferramentas disponíveis ao modelo

`search_characters`, `get_character`, `list_top_bounties`, `search_devil_fruits`, `search_ships`, `search_islands`, `search_affiliations` e `show_cards`.

## Concorrência e isolamento entre usuários

- Backend **assíncrono**: `client.aio` (Gemini), `httpx.AsyncClient` e `redis.asyncio`. Enquanto um usuário espera o LLM, outros são atendidos.
- O servidor **não guarda estado compartilhado** entre requisições. O histórico vem do cliente a cada pergunta.
- O estado de cada pergunta (entidades consultadas para os cards) vive em um `ToolRunner` criado por requisição.
- Resultado: o histórico de um usuário não vaza para outro e cada resposta volta na conexão que a pediu.

## Decisões técnicas

| Escolha | Motivo |
|---|---|
| Gemini 3.5 Flash | Baixa latência e custo, cota gratuita, *Function Calling* nativo e controle do orçamento de raciocínio (`thinking_budget`) |
| SDK `google-genai` | SDK oficial, com cliente assíncrono e suporte direto a *tools*; dispensa camadas extras |
| FastAPI + Uvicorn | `async/await` nativo, validação com Pydantic e Swagger automático |
| Function Calling + API externa | Dados reais reduzem alucinações e permitem os cards |
| Redis | Menos latência e menos chamadas externas; resiliência se a API oscilar |
| Nginx | Entrada única: serve o frontend, faz proxy da API, rate limit e headers de segurança |
| Docker Compose | Três serviços com um comando e limites de memória para caber em 1 GB de RAM |
| Frontend sem build | HTML + Tailwind (CDN) + JS puro: leve e sem Node.js no servidor |

## Limites de infraestrutura

- Nginx: 10 requisições por minuto por IP (burst 5), respostas 429 em JSON.
- Corpo máximo de requisição: 16 KB.
- Mensagem do usuário: até 500 caracteres; histórico usado: 6 mensagens.
- Memória por container: nginx 64 MB, backend 512 MB, Redis 128 MB (com `maxmemory` de 64 MB e política LRU).
- Logs rotacionados: 3 arquivos de 10 MB por container.
