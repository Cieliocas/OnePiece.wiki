# 🧭 Log Pose AI — Wiki

Bem-vindo à wiki do **Log Pose AI**, chatbot guia de **One Piece** com **filtro anti-spoiler** por arco do anime.

Projeto da **2ª Avaliação (1º Protótipo)** de **Tópicos em Computação Aplicada** (2026.2), UFPI, ministrada pelo Prof. Armando Soares Sousa.

## O que o sistema faz

- Responde perguntas sobre One Piece com o LLM **Google Gemini 3.5 Flash**.
- Busca dados reais (personagens, recompensas, Akuma no Mi, navios, ilhas, tripulações) na **onepieceapi.com** via *Function Calling*.
- Mostra **cards visuais** com retrato, recompensa, fruta e afiliação.
- Usa **cache Redis** (TTL de 1 hora) para reduzir latência e chamadas externas.
- Atende vários usuários ao mesmo tempo (backend assíncrono).
- Só responde sobre One Piece e recusa outros assuntos e tentativas de *prompt injection*.

## Navegação

| Página | Conteúdo |
|---|---|
| [[Arquitetura]] | Componentes, fluxo de uma pergunta e decisões técnicas |
| [[Anti-Spoiler]] | Como o filtro funciona e quais são seus limites |
| [[Guia-de-Uso-e-API]] | Interface web, endpoint `/api/chat`, erros e testes |
| [[Deploy-na-EC2]] | Subir o projeto localmente e na AWS |
| [[Analise-e-Melhorias]] | Revisão técnica e sugestões de evolução |

## Stack resumida

Python · FastAPI · Uvicorn · google-genai · httpx · Redis · Nginx · Docker Compose · HTML + Tailwind + JavaScript puro.

## Links úteis

- Especificações do projeto: pasta [`specs/`](../tree/main/specs) do repositório (01 a 06).
- Guia técnico para continuar o trabalho: [`CLAUDE.md`](../blob/main/CLAUDE.md).
- Documentação interativa da API: `/api/docs` (Swagger) no servidor em execução.

---
*Documentação da wiki elaborada por Otávio da Conceição França.*
