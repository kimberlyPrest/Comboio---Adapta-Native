# AP-2026-12-28-1457 — Aviso de bloqueio acompanha o estado da visita

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: F2-022 · SPEC-F2-05 · CA-F2-05-03
- Sinal: revisão já havia mudado para Quitado, mas texto de recusa anterior seguia visível e contradizia a fila.
- Evidência: cenário de duas abas com recusa anterior à quitação, RED em `f7403f4`, GREEN em `097c73a`; `06_notas/debug/debug-2026-12-28-aviso-saldo-apos-pix.md`.
- Regra reutilizável: avisos sobre condição mutável devem ter identidade do registro e derivar sua visibilidade do último estado confirmado no servidor. Testar recusa, correção em outra sessão e desaparecimento do aviso sem repetir a ação.
- Limite: não limpar erros genéricos de gravação ou infraestrutura só porque o estado da tela mudou.
- Confiança: alta — reproduzido e revalidado no endereço da prévia.
- Privacidade: sem dados pessoais, segredos ou conteúdo bruto.
