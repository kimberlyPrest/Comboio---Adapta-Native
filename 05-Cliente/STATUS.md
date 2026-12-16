# Status da pasta do cliente

Atualizado em 16/12/2026.

- **Fase 1 concluída (24/24).** Ata assinada pelo CEO em 28/10 ("usar com ajustes"), registrada em `05_entregas/fase-1/f1-024-piloto-aceite.md` (falta a assinatura do Raysson — administrativa).
- **Fase 2 em andamento: 6 de 25 concluídas, 7 em andamento.**
  - **F2-001 ☑** (15/12): tipos gerados do banco real e proteção contra tela branca.
  - **F2-002 ☑** e **F2-003 ☑** (15/12): casca nova com menu lateral por perfil, uma URL por tela, busca fixa, barra inferior no celular, texto e placa legíveis.
  - **F2-004 ◐ / F2-005 ◐**: telas separadas e busca fixa entregues; falta a conferência final dos cards/barra de ações e o roteiro de usabilidade aprovado pelo cliente.
  - **F2-006 ☑** (16/12): papéis logística, caixa, fábrica e telão + RLS, e o **schema da fase 1 versionado em 13 arquivos** que recriam o banco do zero (provado).
  - **F2-007 ☑** (15/12, aprovada pelo Jean): unidades da fábrica e membros; CMOC (teste) na Mina Boa Vista.
  - **F2-008 ☑** (16/12, aprovada pelo Jean): abertura e cadastro da triagem, com **peso, transportadora e lacre opcionais**.
  - **F2-009 ☑** (16/12, aprovada pelo Jean): a triagem anda — estados só avançam pela função do banco, na ordem, com evento e idempotência.
  - **F2-010 ◐ em teste**: a fila de trabalho da logística — por etapa, com o botão do próximo passo, ficha e cancelamento com motivo.
  - **F2-011 ◐ em teste**: o checklist virou **dado**. Modelo versionado por fábrica editável em `/checklist`.
  - **F2-012 ◐ em teste**: **checklist digital** — OK / Não conforme (exige nota) / Não se aplica, foto comprimida no celular em bucket privado. Aprovado leva a triagem para `pronto`.
  - **F2-013 ◐ em teste**: **decisão da fábrica** — recusar (triagem cancelada) ou liberar (triagem pronta), com motivo e autor. Aviso em dois textos, com WhatsApp e telefone prontos; o sistema não dispara sozinho.
  - **F2-014 ◐ em teste**: **laudo imprimível** — folha A4 em `/laudo/:runId`, com identificação, decisão, os 42 itens, fotos e responsável. Emitido não se edita: correção gera a versão seguinte. A conclusão do checklist emite sozinha.
- **Produção em 16/12: v0.0.83 (ref 11917e3)** — `login-posto-comboio-a8a05.goskip.app`.
- **Próxima elegível: F2-015** (portal da fábrica: lista, detalhe e laudo). F2-010 a F2-014 aguardam o teste humano.
- **A fábrica já tem checklist próprio em papel, e o Jean não tem acesso a ele agora** (16/12). Não trava nada: quando chegar, entra por cadastro na tela `/checklist`.
- **Telefone da fábrica é pré-requisito do aviso** (F2-013): `company_units.phone` existe, mas CMOC e Vale estão vazias.
- **Plano do Supabase: GRATUITO** (decisão do Jean, 16/12). Consequência: **sem backup automático** — o schema versionado é a única cópia fora do banco, e toda migration nova entra versionada junto com a task.
- **Pendências de painel (Raysson)**: Site URL/Redirect do Auth com `.ap` (quebra convite por e-mail), leaked-password protection, plano pago do Supabase (o banco pausou em 18/11 e em 10/12).
- **Pendência de produto**: CNPJ real da CMOC e nome/e-mail de quem opera o portal da fábrica.
- **Dados de teste na produção**: as provas deixaram triagens, visitas, modelos, fotos e laudos (placas ABC1224, AUDIT01, TST8A01/02, YJX3C77, FLK2A12, NCF5D33, DEC4E13, DEC5E14, LIB4H18, LIB6F15, TEL3G17, APR7G16, LAU7J20, VAL8K21). A limpeza não foi feita porque apagar visita é decisão de operação.
- Fases 3, 4 e 5 no roadmap; a fase 3 só começa depois da F2-024.
- Pasta sem credenciais nem dados pessoais reais.
