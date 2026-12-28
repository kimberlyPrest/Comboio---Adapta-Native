# AP-2026-12-28-1605 — A decisão do gestor não pertence ao equipamento

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: F2-022 · SPEC-F2-05 · CA-F2-05-03
- Sinal: a prévia registrava a saída por botão da Gerência. O Jean corrigiu: a passagem pela cancela registra a saída, e a cancela não altera a decisão da Gerência.
- Evidência: prévia v0.0.15 `d5bd104`; 10 provas de banco em `provas/f2022-cancela.mjs` e 7 de tela em `provas/f2022-cancela-link.mjs`; capturas `artifacts/f2-022/`.
- Regra reutilizável: separar três atores e três escritas — decisão financeira (Caixa/Gerência), leitura e confirmação de passagem (equipamento) e encerramento da visita (passagem confirmada). O equipamento só lê a decisão persistida e grava estado e horário; nunca insere evento, altera cobrança ou recalcula valor. Sinal idempotente por identificador próprio, leitura com prazo, e recusa quando a decisão não cobre a saída.
- Quando aplicar: qualquer integração de hardware com fluxo já decidido por pessoa (cancela, catraca, balança, portão).
- Quando não aplicar: quando o próprio equipamento é a fonte da decisão (ex.: leitura de peso que define cobrança) — aí a regra muda e exige decisão do cliente.
- Confiança: alta — regra dada pelo champion, implementada e provada nos dois sentidos (bloqueios e liberações).
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
