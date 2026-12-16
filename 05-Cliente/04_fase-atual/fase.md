# Fases 2 e 3 — tarefas

Versão 1.4 · 16/12/2026. Stack: Skip (goskip.dev) + Supabase. **Fase 2 (25 tasks) e fase 3 (17 tasks) liberadas.** A fase 1 (24/24) está em [05_entregas/fase-1](../05_entregas/fase-1/fase.md); o registro da F1-024 está em [f1-024-piloto-aceite.md](../05_entregas/fase-1/f1-024-piloto-aceite.md).

Como executar: pegue a primeira task com todas as pré-condições `☑`. Antes de implementar, leia a SPEC inteira e faça as **perguntas ao cliente** marcadas para aquela task. Defina o cenário de teste antes do build, prove e só então marque `☑`. Status `☐` = planejada; `◐` = em andamento; `☑` = concluída com prova. Modelo no Maestro: **Pro** como padrão; **Ultra** para migração, RLS, RPC, Storage, Realtime e jobs.

> **Nota de 15/12/2026:** F2-002 a F2-005 foram construídas em 26/11 junto com a refatoração de design (`src/app/shell.tsx` e `src/app/pages/*`), commitadas na v0.0.53 e **publicadas em produção só em 15/12** (v0.0.54). A conferência contra os critérios foi feita em 15/12 e o resultado está na coluna Status. `homes.tsx` deixou de ser roteado.
>
> **Nota de 15/12/2026 (F2-006):** decisão do Jean que muda a premissa dos perfis — **logística e caixa são time da casa, não perfil externo**, e entram em `is_internal_active()`. A diferença entre eles não é o que podem ler (veem cadastro de empresa e motorista), e sim o que podem fazer: as travas de ação ficam nas funções da triagem (F2-008 em diante) e do acerto (F2-020 em diante). Fábrica e telão continuam fora de "interno".
>
> **Nota de 16/12/2026:** o plano do Supabase segue o **gratuito por enquanto** (decisão do Jean), e ele **não tem backup automático**. Por isso o schema da fase 1 está versionado em 13 arquivos em `supabase/migrations/`, e a partir daqui **toda migration nova entra versionada junto com a task** — não dá para apostar em restore do provedor.
>
> **Nota de 16/12/2026 (F2-008):** a pedido do Jean, o cadastro da triagem ganhou **peso, transportadora e número do lacre**, os três **opcionais** ("sem obrigatoriedade"). Nenhum entrou nas regras `triage_campos_carga` / `triage_campos_descarga`: a carga continua exigindo pedido, produto e quantidade, e a descarga nota fiscal, remetente e destinatário. `carrier_name` (texto livre, o que a logística anota) é separado de `carrier_company_id` (vínculo com empresa cadastrada).
>
> **Nota de 16/12/2026 (checklist, SPEC-F2-03):** a pedido do Jean ("check list tem que ser completo, com a opção de adicionar mais detalhes a serem verificados, de acordo com cada empresa"), o modelo passou de 6 para **42 itens em 7 blocos**, mais o **bloco H — itens desta empresa**. Emenda registrada na SPEC-F2-03: cada item tem `origem` (comboio/empresa) e `fixo`; o bloco A (documentação) é fixo em todas as fábricas, os demais são desativáveis, e cada fábrica acrescenta os seus. Documento em `artifacts/checklist-triagem-comboio.docx`. Vira sistema na F2-011.
>
> **Nota de 16/12/2026 (F2-010):** a tela de trabalho da logística achou **dois defeitos de regra** que só aparecem no caminho real da operação. (1) **Não era possível cancelar uma triagem recém-aberta**: as constraints `triage_campos_carga`/`_descarga` isentavam apenas `chegou`, e como são reavaliadas a cada UPDATE, levar `chegou` → `cancelado` esbarrava na obrigatoriedade de campos. Toda triagem aberta por engano ficava presa até o fim. Corrigido isentando também `cancelado` (migration `20261216000003`). (2) **Veículo já triado voltava a aparecer em "sem triagem"** na tela, porque a comparação usava as triagens abertas e a concluída sai dessa lista — o banco recusava a segunda abertura. Corrigido na v0.0.69.

## Fase 2 — Triagem, portal da fábrica e acerto à vista

| ID | Task | Dono | SPEC | Critério | Recorte da prova | Evidência esperada | Pré-condições | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F2-001 | Registrar a F1-024; *error boundary* e tipos gerados (L7, L9) | Implementação | [F2-01](specs/spec-f2-01-layout-usabilidade.md) | CA-F2-01-01 | S502/S505 | Erro forçado mostra mensagem + build falhando com campo errado | — | ☑ 15/12/2026 |
| F2-002 | `AppShell` das telas logadas (L1, L8) | Implementação | [F2-01](specs/spec-f2-01-layout-usabilidade.md) | CA-F2-01-04 | S503 | Conferência no código (L1, L8) | F2-001 | ☑ 15/12/2026 |
| F2-003 | Escala de texto e placa (L2, L3) | Implementação | [F2-01](specs/spec-f2-01-layout-usabilidade.md) | CA-F2-01-04 | S503 | Busca no código (L2) | F2-002 | ☑ 15/12/2026 |
| F2-004 | Cards e barra de ações (L4) | Implementação | [F2-01](specs/spec-f2-01-layout-usabilidade.md) | CA-F2-01-03 | S504 | Conferência no código + teste do "Reabrir" | F2-003 | ◐ 15/12/2026 — a conferência final dos cards/barra de ações nas telas novas fica pendente |
| F2-005 | Dividir `homes.tsx`; resultado no lugar e busca fixa; aprovação (L5, L6, L10) | Implementação + Comboio | [F2-01](specs/spec-f2-01-layout-usabilidade.md) | CA-F2-01-02/05 | S501/S503 | Roteiro aprovado | F2-004 | ◐ 15/12/2026 — telas separadas e busca fixa entregues; falta o roteiro de usabilidade aprovado pelo cliente |
| F2-006 | Linha de base do schema; papéis logística, caixa, fábrica e telão + RLS | Implementação | [F2-02](specs/spec-f2-02-perfis-fabricas-triagem.md) | CA-F2-02-01 | S603/S604 | Baseline + testes RLS | F2-001 | ☑ 15/12/2026 — papéis, funções, convite e RLS aplicados; S603/S604 e as travas de ação provados com sessão real nos 7 perfis. **Baseline versionado em 13 arquivos** que recriam o schema do zero (provado: 13 tabelas, 26 funções, 39 políticas, 17 gatilhos) — evidência em [f2-006-baseline-e-papeis.md](../05_entregas/fase-2/f2-006-baseline-e-papeis.md) |
| F2-007 | Tipos de empresa, unidades e membros da fábrica | Implementação | [F2-02](specs/spec-f2-02-perfis-fabricas-triagem.md) | CA-F2-02-02 | S603 | SQL + testes | F2-006 | ☑ 15/12/2026 (aprovada pelo Jean) — CMOC (teste), unidade Mina Boa Vista, pagador motorista; S603 provado com 24 verificações — evidência em [f2-007-unidades-e-membros.md](../05_entregas/fase-2/f2-007-unidades-e-membros.md) |
| F2-008 | Modelo e abertura da triagem com cadastro operacional | Implementação | [F2-02](specs/spec-f2-02-perfis-fabricas-triagem.md) | CA-F2-02-03 | S601/S602 | Testes | F2-007 | ☑ 16/12/2026 (aprovada pelo Jean) — v0.0.65 ref `6e02a00`; S601 e S602 provados com 25 verificações; **peso, transportadora e lacre incluídos como OPCIONAIS a pedido do Jean** (três colunas, nenhuma nas regras de obrigatoriedade; 3 casos provados no banco e conferidos na tela publicada) — evidência em [f2-008-triagem-abertura.md](../05_entregas/fase-2/f2-008-triagem-abertura.md) |
| F2-009 | RPC de estados da triagem e eventos | Implementação | [F2-02](specs/spec-f2-02-perfis-fabricas-triagem.md) | CA-F2-02-04 | S605/S606 | Testes SQL | F2-008 | ☑ 16/12/2026 (aprovada pelo Jean) — v0.0.66 ref `740be04`; `transition_triage` com a máquina de estados, papel conferido antes da busca e idempotência por chave; 16 verificações por REST com JWT real (S604/S605/S606) e as três transições fora de ordem negadas com estado intacto — evidência em [f2-009-estados-triagem.md](../05_entregas/fase-2/f2-009-estados-triagem.md) |
| F2-010 | Tela de trabalho da logística | Implementação | [F2-02](specs/spec-f2-02-perfis-fabricas-triagem.md) | CA-F2-02-03/04 | S601/S605 | Roteiro | F2-009, F2-004 | ◐ em teste humano 16/12 — v0.0.69 ref `e5e4843`; fila agrupada por estado com o botão do próximo passo em cada linha (Cadastrar → Iniciar triagem → Marcar pronto → Chamar → Iniciar operação → Concluir), ficha de leitura e cancelamento com motivo; **20 provas por REST com JWT real** e o caminho completo executado na tela publicada (7 eventos, nenhum pulado); **2 defeitos corrigidos**: não era possível cancelar triagem recém-aberta (constraint isentava só `chegou`) e veículo já triado voltava a aparecer como "sem triagem" — evidência em [f2-010-tela-trabalho-logistica.md](../05_entregas/fase-2/f2-010-tela-trabalho-logistica.md) |
| F2-011 | Modelos de checklist por fábrica (versionados) | Implementação | [F2-03](specs/spec-f2-03-checklist-laudo.md) | CA-F2-03-01 | S706 | SQL + testes | F2-007 | ☐ |
| F2-012 | Execução do checklist no celular com fotos | Implementação | [F2-03](specs/spec-f2-03-checklist-laudo.md) | CA-F2-03-02 | S701/S702/S705 | Testes Storage | F2-009, F2-011 | ☐ |
| F2-013 | Não conformidade e decisão da fábrica | Implementação | [F2-03](specs/spec-f2-03-checklist-laudo.md) | CA-F2-03-03 | S703/S704 | Eventos registrados | F2-012 | ☐ |
| F2-014 | Laudo imprimível | Implementação | [F2-03](specs/spec-f2-03-checklist-laudo.md) | CA-F2-03-04 | S701/S705 | Laudo exemplo (dados fictícios) | F2-012 | ☐ |
| F2-015 | Portal da fábrica (lista, detalhe, laudo) | Implementação | [F2-04](specs/spec-f2-04-portal-chamada-telao.md) | CA-F2-04-01 | S801/S803 | Testes RLS | F2-014 | ☐ |
| F2-016 | Chamada para carga/descarga | Implementação | [F2-04](specs/spec-f2-04-portal-chamada-telao.md) | CA-F2-04-02 | S802/S803/S807 | Testes | F2-015 | ☐ |
| F2-017 | Filas da logística | Implementação | [F2-04](specs/spec-f2-04-portal-chamada-telao.md) | CA-F2-04-04 | S804 | Roteiro | F2-016 | ☐ |
| F2-018 | Telão da sala de espera | Implementação | [F2-04](specs/spec-f2-04-portal-chamada-telao.md) | CA-F2-04-03 | S802/S805 | Teste de queda | F2-016 | ☐ |
| F2-019 | Aviso manual ao motorista por WhatsApp | Implementação | [F2-04](specs/spec-f2-04-portal-chamada-telao.md) | CA-F2-04-04 | S806 | Evento registrado | F2-017 | ☐ |
| F2-020 | Parâmetros de preço e função de cálculo | Implementação | [F2-05](specs/spec-f2-05-acerto-saida-aceite.md) | CA-F2-05-01 | S901–S905/S910 | Testes SQL | F2-006 | ☐ |
| F2-021 | Quitação à vista, "a faturar", isenção e exceção | Implementação | [F2-05](specs/spec-f2-05-acerto-saida-aceite.md) | CA-F2-05-02 | S906/S907 | Testes | F2-020, F2-009 | ☐ |
| F2-022 | Check-out condicionado ao acerto | Implementação | [F2-05](specs/spec-f2-05-acerto-saida-aceite.md) | CA-F2-05-03 | S908 | Testes | F2-021 | ☐ |
| F2-023 | Ocupação com capacidade e fechamento do dia | Implementação | [F2-05](specs/spec-f2-05-acerto-saida-aceite.md) | CA-F2-05-04 | S909 | Conferência com o cliente | F2-022, F2-003 | ☐ |
| F2-024 | Segurança, backup e regressão da fase 2 | Implementação | [F2-05](specs/spec-f2-05-acerto-saida-aceite.md) | CA-F2-05-05 | S603/S705/S803/S907 | Relatório + restore | F2-019, F2-023 | ☐ |
| F2-025 | Piloto e aceite da fase 2 | Operação Comboio | [F2-05](specs/spec-f2-05-acerto-saida-aceite.md) | CA-F2-05-05 | S911 | Ata com pendências | F2-024, F2-005 | ☐ |

## Fase 3 — Caixa, contratos e gestão

| ID | Task | Dono | SPEC | Critério | Recorte da prova | Evidência esperada | Pré-condições | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F3-001 | Papéis comercial e gerência + RLS | Implementação | [F3-01](specs/spec-f3-01-comercial-verificacao-consentimento.md) | CA-F3-01-01 | S1002/S1004 | Testes RLS | F2-024 | ☐ |
| F3-002 | Verificação presencial com fotos de documentos | Implementação | [F3-01](specs/spec-f3-01-comercial-verificacao-consentimento.md) | CA-F3-01-02 | S1001/S1003/S1004 | Testes Storage | F3-001 | ☐ |
| F3-003 | Consentimento de marketing versionado | Implementação | [F3-01](specs/spec-f3-01-comercial-verificacao-consentimento.md) | CA-F3-01-03 | S1005/S1006 | Testes + relatório | F3-001 | ☐ |
| F3-004 | Cadastro rápido à vista no caixa | Implementação | [F3-01](specs/spec-f3-01-comercial-verificacao-consentimento.md) | CA-F3-01-04 | S1001/S1002 | Roteiro cronometrado | F3-002 | ☐ |
| F3-005 | Contratos, garantias e preços negociados | Implementação | [F3-02](specs/spec-f3-02-contratos-bloqueio.md) | CA-F3-02-01 | S1101/S1102 | Testes | F3-001 | ☐ |
| F3-006 | Aprovação e exceção do CEO | Implementação | [F3-02](specs/spec-f3-02-contratos-bloqueio.md) | CA-F3-02-01 | S1102/S1103 | Testes + eventos | F3-005 | ☐ |
| F3-007 | Cobrança a prazo na saída | Implementação | [F3-02](specs/spec-f3-02-contratos-bloqueio.md) | CA-F3-02-02 | S1104/S1105/S1108 | Testes SQL | F3-006 | ☐ |
| F3-008 | Bloqueio e desbloqueio de placa | Implementação | [F3-02](specs/spec-f3-02-contratos-bloqueio.md) | CA-F3-02-03 | S1106/S1107 | Testes | F3-001 | ☐ |
| F3-009 | Fechamento automático de faturas (job) | Implementação | [F3-03](specs/spec-f3-03-faturas-pendencias.md) | CA-F3-03-01 | S1201–S1203 | Testes + `cron.job` | F3-007 | ☐ |
| F3-010 | Fatura imprimível e registro de envio | Implementação | [F3-03](specs/spec-f3-03-faturas-pendencias.md) | CA-F3-03-02 | S1204 | Fatura exemplo (dados fictícios) | F3-009 | ☐ |
| F3-011 | Baixa de pagamento | Implementação | [F3-03](specs/spec-f3-03-faturas-pendencias.md) | CA-F3-03-03 | S1205/S1207 | Testes | F3-009 | ☐ |
| F3-012 | Pendências e atraso | Implementação | [F3-03](specs/spec-f3-03-faturas-pendencias.md) | CA-F3-03-03 | S1206 | Roteiro | F3-011 | ☐ |
| F3-013 | Lançamento de abastecimento pelo caixa | Implementação | [F3-04](specs/spec-f3-04-bonificacao-painel-aceite.md) | CA-F3-04-01 | S1301/S1302/S1305 | Testes | F3-001 | ☐ |
| F3-014 | Crédito de estadia e uso na saída | Implementação | [F3-04](specs/spec-f3-04-bonificacao-painel-aceite.md) | CA-F3-04-01 | S1303/S1304 | Testes SQL | F3-013 | ☐ |
| F3-015 | Painel gerencial | Implementação | [F3-04](specs/spec-f3-04-bonificacao-painel-aceite.md) | CA-F3-04-02 | S1306/S1307 | Conferência com o cliente | F3-012, F3-014 | ☐ |
| F3-016 | Segurança, backup e regressão da fase 3 | Implementação | [F3-04](specs/spec-f3-04-bonificacao-painel-aceite.md) | CA-F3-04-03 | S1004/S1107/S1207/S1307 | Relatório + restore | F3-015, F3-004, F3-008 | ☐ |
| F3-017 | Piloto e aceite da fase 3 | Operação Comboio | [F3-04](specs/spec-f3-04-bonificacao-painel-aceite.md) | CA-F3-04-03 | S1308 | Ata com pendências | F3-016, F2-025 | ☐ |

## Definition of done comum

Cenário definido antes do build Skip; prova verde no Supabase ou no roteiro de UI; revisão das policies e funções; nenhum segredo no frontend; documentação de uso e rollback; evidência ligada ao ID. Toda migration nova fica versionada em `supabase/migrations/` do repo de código. Falha de teste, decisão estrutural nova ou dependência externa não resolvida mantém `☐`.
