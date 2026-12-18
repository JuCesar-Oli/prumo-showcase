# Prumo — assistente pessoal para organizar o dia

> **Vitrine do projeto.** O código é privado porque o app se conecta às minhas contas pessoais. Este repositório mostra o que o Prumo faz, como foi construído e por quê.

O Prumo é um aplicativo de desktop que junta num só lugar tudo o que disputa a minha atenção no dia: **e-mails, agenda, tarefas, chamados, mensagens, vagas e sites acompanhados**. Ele lê essas fontes por **APIs oficiais**, transforma pedidos em tarefas, explica **por que** cada tarefa é prioridade e gera um relatório diário.

A ideia central é ser **explicável**: o app nunca muda a minha prioridade sozinho. Ele sugere, mostra o motivo e eu decido.

## Funcionalidades

| Tela | O que faz |
|---|---|
| **Hoje** | Prioridades do dia com o motivo de cada uma, agenda, encaixes livres, carga do dia, conflitos de horário e fechamento do dia |
| **Tarefas** | Tarefas de todas as origens, com histórico de cada alteração, recorrência, adiamento, bloqueio e ordem manual |
| **E-mails** | Leitura do Gmail (somente leitura), organização por regras e pedidos transformados em tarefa |
| **Agenda** | Google Calendar integrado ao planejamento do dia |
| **Chamados** | Chamados de suporte com orientação sob demanda e base de conhecimento com busca |
| **Monitores de sites** | Acompanha sites por RSS, HTML (seletores CSS) ou API e avisa só quando há novidade |
| **Relatório diário** | Retrato do dia gerado automaticamente, em que cada seção informa de quando são os dados |
| **Carreira** | Busca e acompanhamento de vagas |
| **Finanças, estudos e notícias** | Painéis complementares para a rotina |
| **Widget** | Janela compacta com o essencial do dia |

## Telas

> As imagens usam uma **base fictícia** montada só para a vitrine (pessoa, vagas, concursos e compromissos de exemplo). Nenhuma conta real foi lida.

| Hoje: prioridades com o motivo | Agenda da semana |
|---|---|
| ![Hoje](imagens/01-hoje.png) | ![Agenda](imagens/02-agenda.png) |

| Tarefas de todas as origens | Vagas com nota de compatibilidade |
|---|---|
| ![Tarefas](imagens/03-tarefas.png) | ![Vagas](imagens/04-vagas.png) |

| Análise da vaga: pontos fortes e lacunas | Concursos e sites acompanhados |
|---|---|
| ![Aderência](imagens/05-vaga-aderencia.png) | ![Concursos e sites](imagens/06-concursos-e-sites.png) |

| Relatório diário |
|---|
| ![Relatório diário](imagens/07-relatorio-diario.png) |

## Arquitetura

```
React + Vite + Tailwind + shadcn/ui  ──HTTP /api──►  FastAPI (Python)
          (empacotado com Electron)                    ├─ api/           rotas
                                                       ├─ integrations/  adaptadores (Gmail, Calendar, Jira…)
                                                       ├─ sync/          sincronização incremental + agendador
                                                       ├─ priority/      motor de prioridade explicável
                                                       ├─ watchers/      monitores de sites (plugins)
                                                       ├─ reports/       relatório diário (seções plugáveis)
                                                       ├─ search/        busca FTS5 na base de conhecimento
                                                       └─ ai/            análises pontuais com IA
                                                                │
                                                          SQLite (local)
```

O Prumo é uma aplicação **local e de usuário único**: um único processo Python serve a API e a interface já compilada, e roda também o agendador. Não precisa de servidor de banco, fila nem worker externo.

## Decisões técnicas e por quê

| Decisão | Por quê |
|---|---|
| **FastAPI + SQLModel** | API tipada e rápida de escrever; o SQLModel junta validação e modelo do banco |
| **SQLite com FTS5** | Sem servidor de banco, e a busca de texto completo já vem embutida |
| **Sincronização incremental com cursor** | Só lê o que mudou desde a última vez. O cursor só avança quando a execução dá certo, então uma falha no meio é relida sem duplicar nada |
| **Fonte única por `(integração, tipo, id)` + hash do conteúdo** | Detecta o que é novo, o que mudou e o que não mudou, sem reprocessar o que já foi visto |
| **Deduplicação de tarefas** | O mesmo pedido que chega por e-mail e por mensagem vira **uma** tarefa com várias fontes ligadas |
| **Motor de prioridade por regras** | Cada regra aplicada (atrasada, vence hoje, bloqueada…) gera um motivo legível. Os pesos são editáveis pela interface |
| **Plugins para monitores e relatório** | Para criar um monitor ou uma seção nova, basta adicionar um arquivo, sem mexer no resto |
| **IA só onde agrega** | Sincronização, fila, relatório e busca não usam IA. Ela entra apenas em análises pontuais, com modelo pequeno no dia a dia, modelo maior só sob demanda e resultado guardado enquanto a fonte não mudar |
| **Electron** | Transforma a interface web num app de desktop, com janela compacta (widget) |

## Segurança e privacidade

Como o app lê contas pessoais, a segurança foi tratada desde o início:

- **Somente leitura no Gmail**: o app usa o escopo `gmail.readonly`, então não envia, não apaga e não move e-mails.
- **Credenciais fora do código e do banco**: elas ficam no **Cofre de Credenciais do Windows**, e não em arquivo.
- **Login OAuth com PKCE** e `state` de uso único, com conferência de que a conta autorizada é a esperada.
- **Proteção contra vazamento**: logs e mensagens de erro mascaram tokens e chaves automaticamente. Se um token puder ter vazado, ele é revogado e apagado.
- **Retenção curta**: e-mails ficam guardados por uma janela fixa de dias e depois são apagados.
- **Acesso só local**: o servidor escuta apenas em `127.0.0.1`.
- **Ações externas com dupla trava**: enviar mensagem ou comentar num chamado exige uma permissão na integração **e** confirmação na tela.

## Testes

São **264 testes automatizados** (pytest) cobrindo:
- motor de prioridade;
- tarefas: histórico, recorrência, adiamento e bloqueio;
- deduplicação entre fontes;
- sincronização incremental com falha e recuperação;
- mascaramento de segredos;
- monitores de sites (linha de base, novidade, falha);
- relatório diário.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

## Autoria

Desenvolvido por **Juliano (JuCesar-Oli)** em coautoria com **Claude (Anthropic)**.

---

## 🇺🇸 In English

**Prumo** is a local desktop assistant that brings e-mail, calendar, tasks, support tickets, messages, job search and watched websites into one place. It reads them through official APIs, turns requests into tasks and explains **why** each task is a priority, using an explainable rule engine. The stack is FastAPI, SQLite/FTS5, React, Tailwind and Electron. Sync is incremental and resumes from a cursor, and requests that arrive from different sources become a single task. Security was built in from the start: read-only Gmail scope, credentials in the Windows Credential Manager, OAuth with PKCE, automatic secret masking in logs and access only from localhost. There are 264 automated tests. The source code is private, and this repository is a showcase. Co-authored with Claude (Anthropic).
