# Guia de Uso e API

## Pela interface web

1. Acesse `http://18.221.248.8/`.
2. Escolha no topo **"Onde você está no anime?"** (obrigatório; a escolha fica salva no navegador).
3. Digite uma pergunta ou clique em uma sugestão.
4. Cada aba do navegador é um usuário independente, com seu próprio histórico.

## Pela API

### `POST /api/chat`

```bash
curl -s http://18.221.248.8/api/chat \
  -H 'Content-Type: application/json' \
  -d '{
        "message": "Quem é o Zoro e qual a recompensa dele?",
        "current_arc": "water-7",
        "history": []
      }'
```

| Campo | Tipo | Regra |
|---|---|---|
| `message` | string | obrigatório, 1 a 500 caracteres |
| `current_arc` | string | id do arco (veja `GET /api/arcs`) ou o rótulo, sem diferenciar maiúsculas |
| `history` | array | opcional; `[{"role": "user" \| "assistant", "content": "..."}]`; só as 6 últimas mensagens são usadas |

Ids de arco: `east-blue`, `alabasta`, `skypiea`, `water-7`, `thriller-bark`, `marineford`, `fishman-island`, `dressrosa`, `whole-cake`, `wano`, `egghead`.

**Resposta `200`**

```json
{
  "reply": "Depois de Enies Lobby, **Zoro** vale ฿ 120.000.000! ...",
  "cards": [
    {
      "type": "character",
      "id": "faf3b05c-f6e6-402f-85bc-f1a707be8e8d",
      "name": "Roronoa Zoro",
      "subtitle": "ロロノア・ゾロ",
      "image_url": "https://.../roronoa-zoro.webp",
      "bounty": 120000000,
      "devil_fruit": null,
      "affiliation": "Straw Hat Pirates",
      "note": null,
      "details": []
    }
  ]
}
```

Os tipos de card são: `character`, `devil_fruit`, `ship`, `island` e `affiliation`.

### Outras rotas

| Rota | Descrição |
|---|---|
| `GET /api/health` | Estado do serviço: Redis, chave Gemini configurada e modelo |
| `GET /api/arcs` | Lista de arcos aceitos em `current_arc` |
| `GET /api/docs` | Swagger (documentação interativa) |

## Códigos de erro

Todos os erros voltam como `{ "detail": "..." }`.

| Código | Quando acontece |
|---|---|
| `413` | Corpo da requisição maior que 16 KB (barrado no Nginx) |
| `422` | Validação falhou (mensagem vazia ou longa demais, arco inválido) |
| `429` | Rate limit do Nginx (10 req/min por IP) ou cota diária da API Gemini (20 requisições por dia no plano gratuito) |
| `502` | Serviço de IA (Gemini) indisponível |
| `503` | `GEMINI_API_KEY` ausente ou inválida |

## Exemplos de perguntas

- "Quem é Monkey D. Luffy?"
- "Qual a recompensa do Zoro agora?"
- "O que a Mera Mera no Mi faz?"
- "Me fale do Going Merry"
- "Quais episódios deste arco são fillers?"

## Testes automatizados

Rodam sem rede e sem chave de API (Gemini falso e onepieceapi mockada).

```bash
cd backend
python -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
pytest -q
```

Há 14 testes, que cobrem entre outros:
- rotas de saúde e de arcos, rejeição de arco inválido e resposta 503 sem chave;
- limites de entrada (SPEC 03);
- uso apenas das 6 últimas mensagens do histórico;
- montagem de cards e descarte de recompensas que não existem na API;
- *fallback* de cards sem recompensa antes do arco mais recente;
- forçar resposta em texto na última rodada de ferramentas;
- busca local de frutas por nome em romaji e por tipo.
