# F2-020 — Tarifas do Pátio em simulação

**Data:** 22/12/2026 · **Situação:** implementada e provada na prévia; **aguardando o aceite do Jean**. Não publicar em produção nem ativar cobrança sem autorização.

- **Prévia:** https://login-posto-comboio-a8a05--preview.goskip.app/configuracoes — v0.0.133, ref `83837b5`. Produção do app continua `d8f3dbe`.
- **Escopo:** parâmetros de teste editáveis, cálculo versionado, sem cobrança real. Estado final: **diária R$ 80,00**, triagem R$ 100,00, tolerância 120 min, 3 versões de histórico, **0 tabelas de cobrança/pagamento**.
- **Migrações:** `20261222000001_f2_020_parametros_teste` (tabela + funções) e `20261222000002_f2_020_versao_sequencial` (numeração). Ambas versionadas no projeto Skip e aplicadas.

## Comportamento entregue

- Administração ativa edita diária, triagem e tolerância em minutos; a rota `/configuracoes` já é restrita a admin.
- Salvar cria versão com autor, hora e valores anterior/novo; nada é sobrescrito.
- Sem alteração não duplica versão; edição concorrente é recusada com "outra pessoa já alterou".
- Campo inválido mostra o erro **no próprio campo**, devolve o foco e não grava.
- O simulador não recebe placa nem ID de visita e **não chama checkout**.
- **Versão exibida é sequencial.** O `version` é identity e uma transação revertida deixava buraco (1 → 3 → 4). A tela e a auditoria passaram a numerar pela posição na sequência, mantendo a ordem real.

## Regra validada na tela

| Permanência | Diária R$ 80 | Com R$ 90 (teste) |
| --- | --- | --- |
| 2h00 | R$ 0 | — |
| 2h01 | R$ 80 | — |
| 25h | R$ 160 (2 diárias) | **R$ 180 (2 diárias)** |
| Triagem 25h | R$ 100, sem diária | R$ 100 |

## Evidências

- **Na prévia, autenticado como Administração:** 2h00 = R$ 0; 2h01 = R$ 80/1 diária; diária alterada para R$ 90 e salva; 25h = R$ 180/2 diárias; triagem 25h = R$ 100; campo "-5" recusado com foco devolvido e sem nova versão; diária restaurada para R$ 80 (versão 3); histórico mostrando as 3 versões com autor.
- **PGlite local:** 20 verificações pós-migração (S901–S905, S910, bordas de microssegundo, permissões, concorrência, auditoria, validação, reversão) + **9 provas da numeração sequencial**, inclusive o caso de identity com buraco.
- **Supabase, transação revertida:** cálculo, edição, auditoria, bloqueio ao Caixa e impressão digital de `check_out_visit` idêntica antes/depois (`84ec00bf26e63c259379a4a1ec133812`).
- **Skip:** setup, análise estática, build e integrações verdes em v0.0.133.

## O que falhou no caminho

- **Senha do cofre desatualizada:** quatro tentativas recusadas; o banco mostrava acesso às 11:32 com outra senha. Resolvido com troca direta na conta de Administração e entrega da senha ao Jean.
- **Migração fora de lugar:** a segunda migração foi salva só no diretório local e não chegou ao projeto; corrigido gravando em `supabase/migrations/` e observando as duas no histórico.
- **`create or replace` mudando tipo de retorno:** o Postgres recusa; a função passou a ser derrubada e recriada.

## Pendências

1. **Aceite do Jean** na prévia (ou confirmação de que o teste acima basta).
2. **Publicar em produção** só com autorização — a F2-020 não exige cobrança real.
3. **Perfil de gerência** não existe no app; o abono depende dele (DC-17).
