<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧭 Log Pose AI — Wiki</h1>
<p>Bem-vindo à wiki do <strong>Log Pose AI</strong>, chatbot guia de <strong>One Piece</strong> com <strong>filtro anti-spoiler</strong> por arco do anime.</p>
<p>Projeto da <strong>2ª Avaliação (1º Protótipo)</strong> de <strong>Tópicos em Computação Aplicada</strong> (2026.2), UFPI, ministrada pelo Prof. Armando Soares Sousa.</p>
<h2>O que o sistema faz</h2>
<ul>
<li>Responde perguntas sobre One Piece com o LLM <strong>Google Gemini 2.5 Flash</strong>.</li>
<li>Busca dados reais (personagens, recompensas, Akuma no Mi, navios, ilhas, tripulações) na <strong>onepieceapi.com</strong> via <em>Function Calling</em>.</li>
<li>Mostra <strong>cards visuais</strong> com retrato, recompensa, fruta e afiliação.</li>
<li>Usa <strong>cache Redis</strong> (TTL de 1 hora) para reduzir latência e chamadas externas.</li>
<li>Atende vários usuários ao mesmo tempo (backend assíncrono).</li>
<li>Só responde sobre One Piece e recusa outros assuntos e tentativas de <em>prompt injection</em>.</li>
</ul>
<h2>Navegação</h2>

Página | Conteúdo
-- | --
[[Arquitetura]] | Componentes, fluxo de uma pergunta e decisões técnicas
[[Anti-Spoiler]] | Como o filtro funciona e quais são seus limites
[[Guia-de-Uso-e-API]] | Interface web, endpoint /api/chat, erros e testes
[[Deploy-na-EC2]] | Subir o projeto localmente e na AWS
[[Analise-e-Melhorias]] | Revisão técnica e sugestões de evolução


<h2>Stack resumida</h2>
<p>Python · FastAPI · Uvicorn · google-genai · httpx · Redis · Nginx · Docker Compose · HTML + Tailwind + JavaScript puro.</p>
<h2>Links úteis</h2>
<ul>
<li>Especificações do projeto: pasta <a href="https://claude.ai/tree/main/specs"><code>specs/</code></a> do repositório (01 a 06).</li>
<li>Guia técnico para continuar o trabalho: <a href="https://claude.ai/blob/main/CLAUDE.md"><code>CLAUDE.md</code></a>.</li>
<li>Documentação interativa da API: <code>/api/docs</code> (Swagger) no servidor em execução.</li>
</ul>
<hr>
<p><em>Documentação da wiki elaborada por Otávio da Conceição França.</em></p></body></html><!--EndFragment-->
</body>
</html># 🧭 Log Pose AI — Wiki

Bem-vindo à wiki do **Log Pose AI**, chatbot guia de **One Piece** com **filtro anti-spoiler** por arco do anime.

Projeto da **2ª Avaliação (1º Protótipo)** de **Tópicos em Computação Aplicada** (2026.2), UFPI, ministrada pelo Prof. Armando Soares Sousa.

## O que o sistema faz

- Responde perguntas sobre One Piece com o LLM **Google Gemini 2.5 Flash**.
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

- Especificações do projeto: pasta [`[specs/](https://claude.ai/tree/main/specs)`](../tree/main/specs) do repositório (01 a 06).
- Guia técnico para continuar o trabalho: [`[CLAUDE.md](https://claude.ai/blob/main/CLAUDE.md)`](../blob/main/CLAUDE.md).
- Documentação interativa da API: `/api/docs` (Swagger) no servidor em execução.

---
*Documentação da wiki elaborada por Otávio da Conceição França.*