# Histórico do pacote do cliente

## 22/12/2026 — Perfil de gerência e conta do Raysson (pré-requisito da F2-021)

- 2026-12-22 · [Jean Borges Tavares] · **Perfil de gerência implementado e testado.** Decisão do Jean: *"Criar o perfil de gerência e dar ao Raysson"* — ele escolheu criar o perfil em vez de usar a conta de Administração como gerência. Banco: valor `manager` no tipo `user_role`, `is_manager_active()`, gerência incluída em `is_internal_active()` e aceita por `admin_register_internal` (migrações `20261222175902_perfil_gerencia_valor` e `20261222175923_perfil_gerencia_funcoes`). App: menu da gerência em `shell.tsx`, rota inicial `/patio`, `PERMITIDAS.manager`, nome do perfil na Equipe e opção no convite. Edge Function `admin-manage-internal` republicada (**v8**).
- 2026-12-22 · [Jean Borges Tavares] · **Limite deliberado:** a gerência vê Pátio, Triagem, Agenda, Empresas e Motoristas. **Equipe, Configurações e tarifas continuam exclusivas da administração** — é o que impede alguém rebaixar o próprio Jean, a mesma trava que a v1.4 resolveu no patrimonial. Abrir a tarifa para a gerência é uma linha, mas só com pedido explícito.
