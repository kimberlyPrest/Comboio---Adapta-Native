# AP-2026-12-28-1420 — Um banco por origem, não por aba

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: F2-022 · SPEC-F2-05 · CA-F2-05-03
- Sinal: o laboratório no navegador abria o PGlite uma vez por aba sobre o mesmo IndexedDB; cada aba lia a própria cópia em memória e a última a gravar sobrescrevia a outra. O pagamento do Caixa ficava gravado, mas a Gerência seguia vendo "saldo em aberto" — e "Atualizar" relia a cópia local.
- Evidência: prova de duas abas no link (RED na v0.0.12 `5dceea7`, GREEN na v0.0.13 `f7403f4`); recarregar a aba da Gerência mostrava a quitação persistida.
- Regra reutilizável: em prévia com banco no navegador e mais de um perfil, usar `PGliteWorker` (líder eleito, um único banco para todas as abas) com o mesmo `dataDir`, e sinalizar escrita por `BroadcastChannel` sem dados para cada tela reler com o próprio perfil.
- Quando aplicar: qualquer prévia ou demo com dois perfis abertos em abas/janelas do mesmo navegador.
- Quando não aplicar: app de produção com Supabase (o servidor já é a fonte única).
- Confiança: alta — causa demonstrada por reprodução e correção provada em duas abas.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
