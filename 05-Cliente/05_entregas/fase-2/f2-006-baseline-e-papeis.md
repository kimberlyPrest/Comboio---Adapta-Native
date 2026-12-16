# F2-006 — Linha de base do schema e papéis da fase 2

**Data:** 15–16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.63 · **ref:** `dcdf010`
**SPEC:** [F2-02](../04_fase-atual/specs/spec-f2-02-perfis-fabricas-triagem.md) · **Critério:** CA-F2-02-01 · **Cenários:** S603, S604
**Status:** ☑ — concluída, com o baseline versionado.

## 1. Por que isso importa mais agora

O plano do Supabase é o **gratuito**, que **não tem backup automático**. Antes desta task, o schema do sistema — tabelas, funções, políticas de acesso — existia apenas dentro do banco. Se ele se perdesse, não havia de onde reconstruir.

A partir de agora, os arquivos versionados em `supabase/migrations/` recriam o banco do zero. Provado: banco vazio → 13 tabelas, 26 funções, 39 políticas, 17 gatilhos, idênticos.

## 2. Linha de base do schema

Gerada da estrutura **real** do banco (introspecção de `pg_proc`, `pg_constraint`, `pg_trigger`, `pg_policies`, `pg_attribute`), não escrita à mão.

Arquivos, em ordem:

| Arquivo | Conteúdo |
| --- | --- |
| `20261215000001_baseline_fase1_tipos_e_tabelas.sql` | 12 enums (com os 8 papéis) + 13 tabelas |
| `20261215000002_baseline_fase1_chaves.sql` | PK, UNIQUE, CHECK, FK + `audit_events.id` como identity |
| `20261215000010_funcoes_1.sql` … `20261215000015_funcoes_6.sql` | as 26 funções |
| `20261215000005_baseline_fase1_rls_gatilhos.sql` | 17 gatilhos + RLS ligado + permissões |
| `20261215000006_baseline_fase1_politicas.sql` | as 39 políticas |

**Seguro de reaplicar:** todo objeto nasce em bloco condicional, sem `DROP`. Aplicado sobre o banco que já tem a estrutura, não altera nada.

### Provas

| Prova | Resultado |
| --- | --- |
| Banco vazio → comparar item por item | 71 itens, todos iguais |
| Aplicar duas vezes seguidas | sem erro, nada muda |
| `is_internal_active` com logística e caixa | ✅ (a versão do histórico antigo não tinha) |

## 3. Papéis da fase 2

`user_role` passou de 4 para 8 valores: `admin`, `operator`, `company`, `driver`, `logistics`, `cashier`, `factory`, `display`. Aplicado em **duas migrações**, porque `ALTER TYPE ... ADD VALUE` não deixa usar o valor novo na mesma transação.

**Regra de desenho decidida pelo Jean em 15/12:** logística e caixa são **time da casa**, não perfil externo. Entram em `is_internal_active()` — veem empresa, motorista e veículo, porque sem isso a tela de triagem fica cega. A diferença entre eles não é o que podem **ler**, é o que podem **fazer**; essas travas ficam nas funções de ação.

Correção de premissa no caminho: a primeira proposta restringia logística e caixa aos cadastros e foi recusada — "acredito que logística é administração?".

Funções criadas: `is_logistics_active()`, `is_cashier_active()`, `is_factory_active()`, `is_display_active()`. `admin_register_internal()` aceita `operator`, `logistics` e `cashier` — **administrador continua fora**, por desenho.

## 4. Provas de permissão (S603, S604)

Banco real, sessão real: login por e-mail e senha, `access_token`, chamada à API. Não é inspeção de policy — é o caminho que o app usa.

| Papel | interno | empresas | motoristas |
| --- | --- | --- | --- |
| admin / operator / logistics / cashier | ✅ | 10 | 6 |
| factory / display / driver | — | **0** | 0 (motorista vê 1, o próprio) |

Travas de ação, todas negadas: operador convidando logística; logística convidando caixa; caixa convidando administrador; qualquer um virando administrador pelo perfil; caixa e logística criando empresa; telão cadastrando veículo.

**Total: 21 verificações, todas passando.**

## 5. O escorregão que vale registrar

A primeira versão do baseline continha apenas gatilhos, RLS e permissões — **sem as políticas**. Com RLS ligado e nenhuma política, o acesso é negado por padrão: o sistema funcionaria para ninguém. Corrigido antes de publicar.

Também descobri que o limite de gravação por arquivo é por volta de 18 KB: um dos arquivos de funções foi gravado truncado, perdendo 3 funções. Por isso as funções estão em **seis** arquivos pequenos.

## 6. O que ficou fora

- **Dados** — os arquivos recriam o schema, não o conteúdo. Backup de dados é tarefa da F2-024 (segurança e backup).
- **Migrações da fase 2** (papéis, unidades, triagem) — estão registradas no histórico do Supabase e referenciadas aqui, mas os arquivos das tasks seguintes entram junto com cada uma.
