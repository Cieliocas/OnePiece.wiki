# Análise e Melhorias

Revisão técnica do protótipo, feita a partir da leitura do código e da execução da suíte de testes (14 testes passando). O objetivo é registrar o que está bem resolvido e sugerir próximos passos.

## Pontos fortes

- **Organização:** módulos pequenos, cada um com uma responsabilidade (`agent`, `tools`, `onepiece_api`, `cache`, `prompts`, `schemas`).
- **Concorrência:** todo o I/O é assíncrono e as ferramentas de uma rodada rodam em paralelo com `asyncio.gather`.
- **Isolamento entre usuários:** não há estado global; o `ToolRunner` é criado por requisição.
- **Anti-spoiler em camadas:** prompt, lembrete por mensagem e validação dos cards contra dados reais da API.
- **Resiliência:** o cache degrada com elegância se o Redis cair; erros do Gemini viram mensagens amigáveis.
- **Infraestrutura enxuta:** só o Nginx é público, há limites de memória por container, Redis com LRU e script de EC2 idempotente.
- **Documentação:** README com tabela de requisitos, `CLAUDE.md` e especificações SDD em `specs/`.
- **Frontend seguro:** Markdown sanitizado com DOMPurify e cards montados via DOM, sem `innerHTML`.

## Sugestões de melhoria

| # | Tema | Situação atual | Sugestão | Prioridade |
|---|---|---|---|---|
| 1 | Rate limit | 10 req/min por IP; uma rede com NAT (sala de aula) compartilha um IP | Subir o limite na demo (ex.: 30r/m, burst 15) ou liberar o IP da sala | Alta (demo) |
| 2 | Cota do Gemini | Em caso de 429 o erro é devolvido direto | Retry com backoff exponencial (1 a 2 tentativas) em `agent.py` | Alta |
| 3 | Dependência de CDN | Tailwind, marked e DOMPurify (jsDelivr) e as fontes do Google Fonts são carregados por CDN | Embutir os arquivos em `frontend/` (ex.: `frontend/vendor/`) ou ter plano B offline | Alta (demo) |
| 4 | Anti-spoiler | `status` e histórico completo de recompensas seguem ao modelo; a proteção é só por prompt | Filtrar no backend conforme o arco (mapa personagem → arco de estreia) | Média |
| 5 | Cache | `get_or_set` não tem lock: várias requisições simultâneas ao mesmo recurso frio repetem a carga (ex.: paginação de `devil-fruits`) | Lock por chave ou *single-flight* | Média |
| 6 | Histórico do cliente | O cliente envia o histórico e pode forjar mensagens de `assistant` | Aceitar só `user`/`assistant` com limites e tratar tudo como dado (já mitigado por prompt) | Baixa |
| 7 | HTTPS | A aplicação usa HTTP puro | Domínio + Certbot, ou ALB/CloudFront | Baixa |
| 8 | Observabilidade | Logs em texto | Métricas básicas (latência, rodadas de tools, hits de cache) | Baixa |

## Ideias de testes adicionais

- Rate limit e respostas 429 (teste de integração com o Nginx).
- Retry/backoff do Gemini com cliente falso que falha na primeira tentativa.
- Garantia de que `status` e recompensas futuras não chegam ao modelo, caso o filtro de backend seja implementado.

## Como contribuir

1. Escolha um item da tabela e avise o grupo.
2. Crie um branch (`git checkout -b melhoria/nome-curto`).
3. Rode `pytest -q` em `backend/` antes de abrir o PR.
4. Atualize a spec correspondente em `specs/` no mesmo PR, quando mudar limite, rota ou contrato.
