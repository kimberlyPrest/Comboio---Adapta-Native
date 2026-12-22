# Histórico do pacote do cliente

## 22/12/2026 — F2-020: parâmetros de preço e cálculo do acerto

- 2026-12-22 · [Jean Borges Tavares] · **F2-020 concluída** (aprovada pelo Jean — "ok"). Prévia **v0.0.133 (ref `83837b5`)**; produção segue `d8f3dbe`. Entrega: **parâmetros versionados** (diária, triagem e tolerância editáveis pela Administração em `/configuracoes`, cada alteração com autor e hora e o valor anterior preservado), **cálculo no banco** e **simulador** que não usa placa nem registra visita. Regra: 2 h grátis; passou de 2 h cobra diária inteira; **25 h = 2 diárias** (D7, `subtract_tolerance=false`); triagem substitui a estadia.
- 2026-12-22 · [Jean Borges Tavares] · **Dois defeitos meus no caminho**: (1) a numeração das versões pulava (1 → 3 → 4) porque o identificador interno é consumido por transação revertida — a tela e a auditoria passaram a numerar sequencialmente; (2) ao trocar a chave da auditoria para o número de exibição, duas versões diferentes podiam cair na mesma chave. Corrigido com a **chave estável** (PK) e a numeração só na tela. Migrações `20261222000001_f2_020_parametros_teste`, `20261222000002_f2_020_versao_sequencial` e `20261222165601_f2_020_chave_auditoria`.
- 2026-12-22 · [Jean Borges Tavares] · **Provas**: 21 verificações de banco (S901–S905, S910, bordas de microssegundo, papéis, concorrência, reversão e auditoria), 9 de versionamento sequencial, 6 da chave de auditoria, 5 de interface e 8 cenários de cálculo conferidos no Supabase. Histórico das tarifas, parâmetros, visitas e rotina de saída comparados antes/depois da correção: idênticos. **Nenhuma tabela de cobrança ou pagamento**; nenhuma visita tocada. Teste do Jean na prévia: 2h00 = R$ 0, 2h01 = R$ 80, 25 h = R$ 160.
- 2026-12-22 · [Jean Borges Tavares] · **Pendências**: publicar em produção só com autorização; o **abono de pernoite** (observação obrigatória, teto de 1 diária, liberação pela gerência) está desenhado e aprovado para teste, e entra na **F2-021**; o app ainda **não tem perfil de gerência** (DC-17).
- Próxima elegível: **F2-021** (quitação à vista, "a faturar", isenção e exceção).

## 16/12/2026 — F2-013: decisão da fábrica e aviso por WhatsApp/telefone
