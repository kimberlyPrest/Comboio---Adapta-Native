# Status da pasta do cliente

Atualizado em 15/12/2026.

- **Fase 1 concluída (24/24).** Ata assinada pelo CEO em 28/10 ("usar com ajustes"), registrada em `05_entregas/fase-1/f1-024-piloto-aceite.md` (falta a assinatura do Raysson — administrativa).
- **Fase 2 em andamento: 2 de 25 concluídas, 2 em andamento.**
  - **F2-001 ☑** (15/12): tipos gerados do banco real (o build passou a recusar campo inexistente) e proteção contra tela branca.
  - **F2-002 ☑** e **F2-003 ☑** (15/12): casca nova com menu lateral por perfil, uma URL por tela, busca fixa, barra inferior no celular, texto e placa legíveis.
  - **F2-004 ◐ / F2-005 ◐**: telas separadas e busca fixa entregues; falta a conferência final dos cards/barra de ações e o roteiro de usabilidade aprovado pelo cliente.
- **Produção em 15/12: v0.0.54 (ref 1229e96)** — `login-posto-comboio-a8a05.goskip.app`. Antes disso a produção servia a versão de 28/10: a refatoração de 26/11 estava commitada (v0.0.53) e nunca publicada.
- **Próxima elegível: F2-006** (linha de base do schema + papéis logística, caixa, fábrica e telão + RLS).
- **Pendências de painel (Raysson), travam as contas novas da fase 2**: Site URL/Redirect do Auth com `.ap` (quebra convite por e-mail), leaked-password protection, plano pago do Supabase (o banco pausou em 18/11 e em 10/12).
- **Trava de produto**: fábrica piloto (unidade + responsável do portal) não definida — trava F2-007.
- Produção: login-posto-comboio-a8a05.goskip.app; todo fechamento de task publica a produção.
- Fases 3, 4 e 5 no roadmap; a fase 3 só começa depois da F2-024.
- Pasta sem credenciais nem dados pessoais reais.
