# Fases 2 e 3 — tarefas

Versão 1.9 · 22/12/2026. Stack: Skip (goskip.dev) + Supabase. **Fase 2 (25 tasks) e fase 3 (17 tasks) liberadas.** A fase 1 (24/24) está em [05_entregas/fase-1](../05_entregas/fase-1/fase.md); o registro da F1-024 está em [f1-024-piloto-aceite.md](../05_entregas/fase-1/f1-024-piloto-aceite.md).

Como executar: pegue a primeira task com todas as pré-condições `☑`. Antes de implementar, leia a SPEC inteira e faça as **perguntas ao cliente** marcadas para aquela task. Defina o cenário de teste antes do build, prove e só então marque `☑`. Status `☐` = planejada; `◐` = em andamento; `☑` = concluída com prova. Modelo no Maestro: **Pro** como padrão; **Ultra** para migração, RLS, RPC, Storage, Realtime e jobs.

> **Nota de 15/12/2026:** F2-002 a F2-005 foram construídas em 26/11 junto com a refatoração de design (`src/app/shell.tsx` e `src/app/pages/*`), commitadas na v0.0.53 e **publicadas em produção só em 15/12** (v0.0.54). A conferência contra os critérios foi feita em 15/12 e o resultado está na coluna Status. `homes.tsx` deixou de ser roteado.
>
> **Nota de 15/12/2026 (F2-006):** decisão do Jean que muda a premissa dos perfis — **logística e caixa são time da casa, não perfil externo**, e entram em `is_internal_active()`. A diferença entre eles não é o que podem ler (veem cadastro de empresa e motorista), e sim o que podem fazer: as travas de ação ficam nas funções da triagem (F2-008 em diante) e do acerto (F2-020 em diante). Fábrica e telão continuam fora de "interno".
>
> **Nota de 16/12/2026:** o plano do Supabase segue o **gratuito por enquanto** (decisão do Jean), e ele **não tem backup automático**. Por isso o schema da fase 1 está versionado em 13 arquivos em `supabase/migrations/`, e a partir daqui **toda migration nova entra versionada junto com a task** — não dá para apostar em restore do provedor.
>
