# Status da pasta do cliente

Atualizado em 16/12/2026.

- **Fase 1 concluída (24/24).** Ata assinada pelo CEO em 28/10 ("usar com ajustes"), registrada em `05_entregas/fase-1/f1-024-piloto-aceite.md` (falta a assinatura do Raysson — administrativa).
- **Fase 2 em andamento: 6 de 25 concluídas, 5 em andamento.**
  - **F2-001 ☑** (15/12): tipos gerados do banco real e proteção contra tela branca.
  - **F2-002 ☑** e **F2-003 ☑** (15/12): casca nova com menu lateral por perfil, uma URL por tela, busca fixa, barra inferior no celular, texto e placa legíveis.
  - **F2-004 ◐ / F2-005 ◐**: telas separadas e busca fixa entregues; falta a conferência final dos cards/barra de ações e o roteiro de usabilidade aprovado pelo cliente.
  - **F2-006 ☑** (16/12): papéis logística, caixa, fábrica e telão + RLS, e o **schema da fase 1 versionado em 13 arquivos** que recriam o banco do zero (provado).
  - **F2-007 ☑** (15/12, aprovada pelo Jean): unidades da fábrica e membros; CMOC (teste) na Mina Boa Vista.
  - **F2-008 ☑** (16/12, aprovada pelo Jean): abertura e cadastro da triagem, com **peso, transportadora e lacre opcionais**.
  - **F2-009 ☑** (16/12, aprovada pelo Jean): a triagem anda — estados só avançam pela função do banco, na ordem, com evento e idempotência.
  - **F2-010 ◐ em teste** (16/12): a fila de trabalho da logística — por etapa, com o botão do próximo passo, ficha e cancelamento com motivo. Provado em produção da abertura até a conclusão.
  - **F2-011 ◐ em teste** (16/12): o checklist virou **dado**. Modelo versionado por fábrica editável em `/checklist`: tira o item que não usa, acrescenta os da fábrica, publica. Bloco de documentação é fixo; publicado não muda.
  - **F2-012 ◐ em teste** (16/12): **checklist digital**. A logística marca item por item no celular — OK, Não conforme (exige nota) ou Não se aplica — e fotografa o que o modelo pede. Aprovado leva a triagem para `pronto`; não conformidade deixa aguardando a fábrica.
- **Produção em 16/12: v0.0.73 (ref 89a03e9)** — `login-posto-comboio-a8a05.goskip.app`.
- **Próxima elegível: F2-013** — não conformidade e decisão da fábrica (liberar assim mesmo ou recusar). A F2-010, F2-011 e F2-012 aguardam o teste humano.
- **A fábrica já tem checklist próprio em papel, e o Jean não tem acesso a ele agora** (16/12). Não trava nada: quando chegar, entra por cadastro na tela `/checklist`. Enquanto isso, a fábrica entra com o padrão completo de 42 itens.
- **Plano do Supabase: GRATUITO** (decisão do Jean, 16/12). Consequência: **sem backup automático** — o schema versionado é a única cópia fora do banco, e toda migration nova entra versionada junto com a task.
- **Pendências de painel (Raysson), travam as contas novas da fase 2**: Site URL/Redirect do Auth com `.ap` (quebra convite por e-mail), leaked-password protection, plano pago do Supabase (o banco pausou em 18/11 e em 10/12).
- **Pendência de produto, não trava o desenvolvimento**: o CNPJ real da CMOC e o nome/e-mail de quem opera o portal da fábrica — hoje é "CMOC (teste)" com CNPJ fictício.
- **Dados de teste na produção**: as provas deixaram triagens, visitas e modelos de checklist de teste (placas ABC1224, AUDIT01, TST8A01/02, YJX3C77, FLK2A12, NCF5D33; modelos CMOC v1/v2, Vale v1; fotos no bucket `triagem`). A limpeza não foi feita porque apagar visita é decisão de operação.
- Produção: login-posto-comboio-a8a05.goskip.app; todo fechamento de task publica a produção.
- Fases 3, 4 e 5 no roadmap; a fase 3 só começa depois da F2-024.
- Pasta sem credenciais nem dados pessoais reais.
