<div align="center">

<img src="docs/marca/logo.svg" alt="Logo: Supabase Cron" width="120" />

# Supabase Cron: skill do Claude Code

**Agenda rotinas no Supabase com pg_cron, com registro de cada tarefa e de cada execução.**

Cria a tabela de tarefas (`cron_job_registry`), a de execuções (`cron_log`) e agenda tudo pela Management API. Funciona por conversa com o Claude ou direto pelos scripts, sem dependências.

🔗 **Skill:** [SKILL.md](SKILL.md) · **Modelos de tarefas:** [jobs/](jobs/)

> 🤝 **Vai continuar o projeto (você ou outro agente/dev)?** O `config.json`, com o token de acesso, está no `.gitignore`. O token de gerenciamento do Supabase alcança todos os seus projetos: revogue-o quando terminar.

<br/>

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pg_cron](https://img.shields.io/badge/pg__cron-0E2A22?style=for-the-badge&logoColor=white)
![Node.js 18+](https://img.shields.io/badge/Node.js_18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

</div>

---

## 📑 Sumário

1. [O que é](#-o-que-é)
2. [É um SaaS ou Micro-SaaS?](#-é-um-saas-ou-micro-saas)
3. [Visão geral em números](#-visão-geral-em-números)
4. [Instalação](#-instalação)
5. [Uso pelo Claude](#-uso-pelo-claude)
6. [Uso manual (CLI)](#-uso-manual-cli)
7. [Formato de um job (`jobs/*.json`)](#-formato-de-um-job-jobsjson)
8. [Segurança](#-segurança)
9. [Perguntas frequentes](#-perguntas-frequentes)
10. [Licença](#-licença)

---

## 🎯 O que é

Skill do Claude Code que configura cron jobs (pg_cron) num projeto Supabase pela Management API, com registro das tarefas e log de execuções. Agenda backups, limpezas e agregações; os scripts também rodam sozinhos.

---

## 🏷 É um SaaS ou Micro-SaaS?

Ferramenta de código aberto para desenvolvedores. Não é um serviço.

---

## 📊 Visão geral em números

| Item | Quantidade |
|---|---|
| Arquivos no repositório | 10 |
| Linhas de código | 260 |
| Linguagens principais | JavaScript (módulos) |

Contagem de 25/12/2026, sem dependências nem arquivos gerados pela instalação.

---

## 💻 Instalação

**Já instalada** se este diretório está em `~/.claude/skills/supabase-cron/`.

Para instalar a partir do GitHub:
```bash
git clone https://github.com/estevam5s/claude-skill-supabase-cron.git \
  ~/.claude/skills/supabase-cron
```
Reinicie o Claude Code (ou rode `/skills`) e a skill **supabase-cron** aparece.

Requisitos: Node 18+ (usa `fetch` nativo). Sem dependências externas.

---

## 💻 Uso pelo Claude

Peça em linguagem natural, ex.:
- "Usa a skill supabase-cron pra agendar os crons nesse projeto" (e aponte o diretório)
- "Lista os cron jobs do Supabase"
- "Remove o job meuapp_daily_backup"

O Claude vai pedir o **PAT** (token `sbp_...`), a **URL** do projeto, a **anon key** e a
**service_role**, ou detectar URL/anon/service a partir do `.env` do diretório que você indicar.

---

## 💻 Uso manual (CLI)

```bash
# detectar credenciais a partir de um projeto
node scripts/detect-project.mjs /caminho/do/projeto

# configurar (cria tabelas + agenda os 10 jobs padrão)
node scripts/setup.mjs --token sbp_xxx --url https://REF.supabase.co \
  --anon eyJ... --service eyJ... --prefix meuapp_

# usar um conjunto próprio de jobs
node scripts/setup.mjs --jobs ./meus-jobs.json

# verificar
node scripts/list.mjs

# remover
node scripts/remove.mjs meuapp_daily_backup
node scripts/remove.mjs --all
```

---

## 📌 Formato de um job (`jobs/*.json`)

```json
{
  "jobs": [
    {
      "num": 1,
      "name": "daily_backup",
      "schedule": "0 4 * * *",
      "description": "backup automático",
      "sql": "insert into {{LOG}}(num, job_name, description) values (8, '{{PREFIX}}daily_backup', 'backup')"
    }
  ]
}
```
- `{{LOG}}` é substituído pela tabela de log (`public.cron_log`).
- `{{PREFIX}}` é o prefixo passado em `--prefix`.
- `schedule` é uma expressão cron padrão (5 campos).
- O `sql` pode ser qualquer SQL (chamar funções, `net.http_post`, etc.).

---

## 🔒 Segurança

`config.json` (com seus tokens) é **gitignorado**. Nunca faça commit dele.

---

## ❓ Perguntas frequentes

**O job "backup" copia meu banco?**
O modelo padrão só registra a execução no log. Para copiar de verdade, troque o SQL pela sua rotina.

**Remover um job apaga o histórico?**
O agendamento é removido; confira `cron_log` para ver o que já rodou.

---

## 📄 Licença

Sem arquivo de licença neste repositório: até que uma seja incluída, valem os direitos do autor. Fale com [Estevam Souza](https://www.estevamsouza.com.br/contact) antes de reutilizar.

---

<div align="center">

Feito por [Estevam Souza](https://www.estevamsouza.com.br)

</div>
