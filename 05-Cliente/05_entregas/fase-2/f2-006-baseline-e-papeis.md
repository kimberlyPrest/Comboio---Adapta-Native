# F2-006 — Linha de base do schema e papéis da fase 2

**Data:** 15/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.56 · **ref:** `dc6edae`
**SPEC:** [F2-02](../04_fase-atual/specs/spec-f2-02-perfis-fabricas-triagem.md) · **Critério:** CA-F2-02-01 · **Cenários:** S603, S604
**Status:** ◐ — papéis, funções e RLS aplicados e provados; baseline gerado e provado, **falta versionar**.

## 1. O que a task fechou

### 1.1 Linha de base do schema (gerada e provada, não versionada)

O schema da fase 1 só existia dentro do Supabase: o repositório de código tinha apenas a migração de seed. O histórico `supabase_migrations.schema_migrations` guarda os nomes das 33 migrações, mas **1 statement por migração** — não serve para reconstruir.

Linha de base gerada da estrutura real por introspecção (`pg_proc`, `pg_constraint`, `pg_trigger`, `pg_policies`, `pg_attribute`), não escrita à mão:

- arquivo: `baseline_fase1.sql` — 83 KB, 2.063 linhas
- conteúdo: 12 enums, 13 tabelas, 49 restrições, 26 funções, 17 gatilhos, 39 políticas, RLS em 13 tabelas, `audit_events.id` como identity, grants de `anon`/`authenticated`/`service_role`
- **idempotente**: todo objeto em bloco condicional, sem `DROP` — reaplicar sobre o banco montado não altera nada

Provas, em Postgres local (PGlite 0.6.1, custo zero):

| Prova | Resultado |
| --- | --- |
| Recriar banco vazio e comparar item por item | **73/73 PASSOU** |
| Aplicar duas vezes sobre o banco montado | **IDEMPOTENTE** — 12 enums, 13 tabelas, 49 restrições, 26 funções, 17 gatilhos, 39 políticas, iguais antes e depois |

Três armadilhas encontradas e corrigidas no gerador: `pg_get_functiondef` devolve a função sem `;` final; chaves estrangeiras precisam vir **depois** de primárias e únicas; `DROP CONSTRAINT` do arquivo quebrava ao reaplicar num banco já montado.

**Pendente:** o arquivo ainda não está em `supabase/migrations/` do repositório de código. É o que falta para fechar a task — sem isso, o schema continua sem cópia versionada.

### 1.2 Papéis da fase 2 (aplicado e provado)

`user_role` passou de `admin | operator | company | driver` para incluir `logistics | cashier | factory | display`. Aplicado em **duas migrações**, porque `ALTER TYPE ... ADD VALUE` não deixa usar o valor novo na mesma transação.

**Regra de desenho decidida pelo Jean em 15/12:** logística e caixa são **time da casa**, não perfil externo. Entram em `is_internal_active()` — veem empresa, motorista e veículo, porque sem isso a tela de triagem fica cega. A diferença entre eles não é o que podem **ler**, é o que podem **fazer**; essas travas ficam nas funções de ação (F2-008 em diante).

Uma correção de premissa no caminho: a primeira proposta restringia logística e caixa aos cadastros e foi recusada — "acredito que logística é administração?".

Funções criadas: `is_logistics_active()`, `is_cashier_active()`, `is_factory_active()`, `is_display_active()`. `is_internal_active()` redefinida. `admin_register_internal()` passou a aceitar `operator`, `logistics` e `cashier` — **administrador continua fora**, por desenho.

## 2. Provas de permissão (S603, S604)

Banco real, sessão real: login por e-mail/senha, `access_token` e chamada à API do PostgREST e das RPCs. Não é inspeção de policy — é o caminho que o app usa.

### 2.1 Quem é interno e o que enxerga

| Papel | interno | logística | caixa | fábrica | telão | empresas | motoristas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| admin | ✅ | — | — | — | — | 10 | 6 |
| operator | ✅ | — | — | — | — | 10 | 6 |
| logistics | ✅ | ✅ | — | — | — | 10 | 6 |
| cashier | ✅ | — | ✅ | — | — | 10 | 6 |
| factory | — | — | — | ✅ | — | **0** | **0** |
| display | — | — | — | — | ✅ | **0** | **0** |
| driver | — | — | — | — | — | **0** | 1 (o próprio) |

### 2.2 Travas de ação

| Tentativa | Resultado |
| --- | --- |
| operador convida logística | negado (400) |
| logística convida caixa | negado — não promove ninguém |
| caixa convida administrador | negado |
| administrador convida administrador | negado por desenho |
| logística tenta virar administrador | perfil intacto (`logistics/active`) |
| logística tenta promover o caixa | perfil intacto (`cashier/active`) |
| operador tenta desativar logística | perfil intacto |
| caixa cria empresa | negado (403) |
| logística cria empresa | negado (403) |
| telão cadastra veículo | negado (403) |

## 3. App ajustado (senão não compila)

`Papel` e `UserRole` são `Record<Papel, …>`: com papel novo, o build quebra. Alterado:

- `src/hooks/use-auth.tsx` — `UserRole` com os oito papéis
- `src/app/base.ts` — `Papel`, `INTERNOS`, `ehInterno()`; `buscarEquipe()` inclui logística e caixa
- `src/app/shell.tsx` — menus, início e rotas permitidas por papel; **barra de baixo por perfil** (o caixa não recebe atalho de Portaria nem de Agenda — foi um vazamento achado em teste e corrigido)
- `src/app/pages/Equipe.tsx` — nome do perfil por mapa; "voltar" usa `INICIO`
- `src/app/sheets.tsx` — o convite escolhe o perfil (operador, logística, caixa)
- `supabase/functions/admin-manage-internal/index.ts` — aceita os três papéis no convite; removida linha morta

## 4. Teste de tela (navegador, produção v0.0.56)

| Perfil | Entrou em | Barra de baixo | Rota proibida |
| --- | --- | --- | --- |
| logística | `/portaria` | Portaria · Pátio · + · Agenda | `/equipe` → devolvido a `/portaria` |
| caixa | `/patio` | Pátio · Pátio · + · Menu (sem Agenda) | — |
| telão | `/em-breve/telao` | sem barra | `/equipe` → devolvido a `/em-breve/telao` |

Contas de teste (banco de desenvolvimento): `logistica.teste@comboio.teste`, `caixa.teste@comboio.teste`, `fabrica.teste@comboio.teste`, `telao.teste@comboio.teste` — senha `F2006-Teste!`.

## 5. O que ficou fora e o que trava a F2-007

- **Baseline não versionado** (item 1.1) — é o único item aberto da task.
- **Fábrica piloto não definida** — nome, unidade e quem acessa o portal. Trava a F2-007.
- **Pagador da triagem por fábrica** — motorista, transportadora ou a própria fábrica (`triage_payer`). Sem resposta, usar `motorista`.
- **Site URL do Auth ainda com `.ap`** — quebra o convite por e-mail de logística e caixa. É painel do Supabase, não código.
- **Supabase no plano gratuito** — pausa por inatividade (18/11 e 10/12). Com o pátio rodando, para sozinho num fim de semana.
