# AP-2026-12-22-1351 — Identificador estável e número exibido

- Status: candidato
- Escopo: Pátio Comboio
- Task/SPEC: F2-020 / CA-F2-05-01
- Sinal: mudar um identificador de auditoria para o número de apresentação pode colidir com registros anteriores mesmo quando a tela e os cálculos estão corretos.
- Evidência: `work/f2-020/prova-auditoria-historico.mjs` — cria eventos antes e depois da migração; RED reproduz duplicidade e GREEN prova os vínculos preservados.
- Regra reutilizável: conservar a chave imutável na auditoria; tratar a sequência apresentada como campo separado. Testar a continuidade com eventos pré-migração, não só uma base nova.
- Quando aplicar: mudanças de numeração com referências já gravadas.
- Quando não aplicar: formatação puramente visual sem alterar a chave consultada ou persistida.
- Confiança: alta — reprovação e correção observadas sob a mesma sequência de teste.
- Privacidade: sem credenciais ou dados de operação.
