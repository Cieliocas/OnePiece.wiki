# Deploy

## Rodando localmente (Docker)

Pré-requisitos: Docker e Docker Compose.

```bash
git clone https://github.com/Cieliocas/OnePiece.git
cd OnePiece
cp .env.example .env          # edite e preencha GEMINI_API_KEY
docker compose up -d --build
```

Acesse `http://localhost`. Comandos úteis:

```bash
docker compose ps                      # estado dos serviços
docker compose logs -f backend         # logs (mostra as tools chamadas)
docker compose restart backend         # após mudar o .env
docker compose down                    # derruba tudo
curl -s localhost/api/health           # teste rápido
```

Para limpar o cache:

```bash
docker compose exec redis redis-cli FLUSHALL
```

## Variáveis de ambiente (`.env`)

| Variável | Padrão | Uso |
|---|---|---|
| `GEMINI_API_KEY` | — | Obrigatória para `/api/chat` (sem ela: 503) |
| `GEMINI_MODEL` | `gemini-3.5-flash` | Modelo usado |
| `GEMINI_THINKING_BUDGET` | `1024` | Tokens de raciocínio (0 desliga; -1 dinâmico) |
| `MAX_TOOL_ROUNDS` | `5` | Rodadas de *function calling* por pergunta |
| `HISTORY_MAX_ITEMS` | `6` | Mensagens de histórico enviadas ao modelo |
| `CACHE_TTL_SECONDS` | `3600` | TTL do cache Redis |
| `ONEPIECE_API_BASE` | `https://www.onepieceapi.com` | Base da API externa |

> Nunca faça commit do arquivo `.env`. Ele contém a chave da API.

## Rodando o backend sem Docker

```bash
cd backend
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
REDIS_URL=redis://localhost:6379/0 uvicorn app.main:app --reload
```

Sem Redis o backend funciona, só que sem cache.

## Deploy na AWS EC2

### Requisitos da instância
- Ubuntu 24.04, tipo `t3.micro` (1 GB de RAM), disco de pelo menos 16 GB.
- *Security Group*: porta **80** aberta; porta **22** apenas para o seu IP; nenhuma outra (8000 e 6379 não devem ficar expostas).

### Passos

```bash
git clone https://github.com/Cieliocas/OnePiece.git
cd OnePiece
sudo ./setup-ec2.sh
# ou, de forma não interativa:
sudo GEMINI_API_KEY=sua_chave ./setup-ec2.sh
```

O script `setup-ec2.sh`, em cerca de 5 minutos:
1. cria 2 GB de swap (o build das imagens não cabe em 1 GB de RAM);
2. instala o Docker e configura rotação de logs;
3. cria o `.env` a partir do `.env.example` e grava a chave (permissão 600);
4. roda `docker compose up -d --build`, aguarda `/api/health` e mostra o IP público.

Para atualizar depois: `git pull && sudo ./setup-ec2.sh` (é idempotente).

### Dicas de custo e segurança
- Em `t3.micro`, troque os créditos de CPU para o modo **standard**, para evitar cobrança do modo Unlimited.
- Depois da apresentação, **pare a instância** (`aws ec2 stop-instances --instance-ids <id>`). A aplicação sobe sozinha no próximo start (`restart: unless-stopped`).
- O projeto usa HTTP puro. Para produção, adicione domínio e HTTPS (Certbot) ou um balanceador na frente.

## Solução de problemas

| Sintoma | O que verificar |
|---|---|
| `/api/chat` responde 503 | `GEMINI_API_KEY` ausente ou inválida no `.env`; depois rode `docker compose up -d` |
| 429 em sequência | Rate limit do Nginx (10 req/min por IP) ou cota diária da API Gemini (20 requisições por dia por modelo e por projeto no plano gratuito; renova às 05:00 em Brasília) |
| 502 com `404` no log do backend | O `gemini-2.5-flash` não aceita chaves de projetos novos. Use `GEMINI_MODEL=gemini-3.5-flash` no `.env` e rode `docker compose up -d` |
| Build falha por falta de memória | Confirme que o swap foi criado (`swapon --show`) |
| Backend não sobe | `docker compose logs --tail=100 backend nginx` |
| Interface sem estilo | O frontend carrega Tailwind por CDN; verifique a internet |
