[![arckhe-aiosagi — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-aiosagi/)

# 🧠 AIOS — Curso Completo Avançado

Curso completo em português sobre **AIOS (AI Agent Operating System)** — o kernel da [AGI Research (Rutgers)](https://github.com/agiresearch) que embute LLMs no sistema operacional para gerenciar agentes como processos.

Material baseado nas docs oficiais ([docs.aios.foundation](https://docs.aios.foundation/)) e nos papers do projeto (COLM 2025, NAACL 2025, ICLR 2025).

## Estrutura

6 trilhas progressivas · 12 módulos · 72 tópicos · ~10h de conteúdo

| Trilha | Tema | Nível | Duração |
|--------|------|-------|---------|
| T1 🧠 Fundamentos | O que é AIOS, posicionamento, paper COLM | Básico | ~1h30 |
| T2 🏗️ Arquitetura | Kernel + SDK, syscalls, 6 módulos internos | Médio | ~2h |
| T3 ⚙️ Instalação | Python, requirements, providers, Terminal UI | Básico | ~1h30 |
| T4 🧰 SDK Cerebrum | Local/Remote, paper NAACL, primeiro agente | Médio | ~1h30 |
| T5 🤖 Agentes em Produção | OpenAGI, AutoGen, casos práticos | Avançado | ~2h |
| T6 🧩 Computer-Use & Extensão | LiteCUA, MCP, A-MEM, LSFS, Rust | Avançado | ~2h |

## Como rodar localmente

Site estático puro — qualquer servidor HTTP serve:

```bash
python3 -m http.server 8080
# abra http://localhost:8080
```

Ou abra direto `index.html` no navegador.

## Sobre o material

- **Independente** — não é material oficial da AGI Research, é curso comunitário em português.
- **Aberto** — fonte completa neste repo, copie/forke/melhore à vontade.
- **Baseado em fonte primária** — papers, repo oficial, docs e Discord.

Repos de referência:
- [agiresearch/AIOS](https://github.com/agiresearch/AIOS) — kernel
- [agiresearch/Cerebrum](https://github.com/agiresearch/Cerebrum) — SDK
- [agiresearch/A-mem](https://github.com/agiresearch/A-mem) — memória agêntica
- [agiresearch/LiteCUA](https://github.com/agiresearch/LiteCUA) — computer-use
- [agiresearch/openagi](https://github.com/agiresearch/openagi) — framework de agentes

## Licença

Material educacional — uso livre com atribuição. ARCKHÉ AI · 2026.
