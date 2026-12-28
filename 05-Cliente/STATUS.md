# Status da pasta do cliente

Atualizado em 28/12/2026.

- **Fase 1 concluída (24/24).** Ata assinada pelo CEO em 28/10 ("usar com ajustes"), registrada em `05_entregas/fase-1/f1-024-piloto-aceite.md` (falta a assinatura do Raysson — administrativa).
- **Fase 2 em andamento: 15 de 25 concluídas (60%), 6 em andamento.**
  - **F2-001 ☑** (15/12): tipos gerados do banco real e proteção contra tela branca.
  - **F2-002 ☑** e **F2-003 ☑** (15/12): casca nova com menu lateral por perfil, uma URL por tela, busca fixa, barra inferior no celular, texto e placa legíveis.
  - **F2-004 ☑** (21/12) e **F2-005 ◐**: cards e barra de ações medidos (44 px, Cancelar em "Mais ações"); falta o roteiro de usabilidade aprovado pelo cliente.
  - **F2-006 ☑** (16/12): papéis logística, caixa, fábrica e telão + RLS, e o **schema da fase 1 versionado em 13 arquivos** que recriam o banco do zero (provado).
  - **F2-007 ☑** (15/12, aprovada pelo Jean): unidades da fábrica e membros; CMOC (teste) na Mina Boa Vista.
  - **F2-008 ☑** (16/12, aprovada pelo Jean): abertura e cadastro da triagem, com **peso, transportadora e lacre opcionais**.
  - **F2-009 ☑** (16/12, aprovada pelo Jean): a triagem anda — estados só avançam pela função do banco, na ordem, com evento e idempotência.
  - **F2-015 ☑** (17/12, aprovada pelo Jean — "agora ficou certo"): **portal da fábrica** em `/fabrica`, com a fábrica chamando o veículo; as filas de chamada na tela da triagem; a máquina de estados ganhou a exceção estreita que deixa a fábrica chamar (papel `caller`).
  - **F2-016 ☑** (17/12, aprovada pelo Jean): **chamada para carga/descarga**. Corrigido um defeito grave: o botão da logística chamava a transição direto e **sempre falhava**, porque o banco exige motivo e não havia campo para escrevê-lo. Agora abre gaveta com **motivo obrigatório** e doca opcional.
  - **F2-017 ☑** (21/12, aprovada pelo Jean — "ok, aprovado"): filas de carga e descarga no topo da Triagem, com placa Mercosul, motorista, empresa, local e tempo de espera.
  - **F2-018 ☑** (17/12 e 21/12, aprovada pelo Jean — "ok, está certo"): **telão da sala de espera** em `/telao`, modo quiosque, **placa + nome do motorista**, e a regra do S805 — se a rede cair a lista continua na tela com a hora dela no rodapé.
  - **F2-019 ☑** (21/12, aprovada pelo Jean — "ok, aprovado"): **aviso manual ao motorista** por WhatsApp, na linha de cada motorista, com registro em `triage_notices`.
  - **F2-020 ☑** (22/12, aprovada pelo Jean — "ok"): **parâmetros de preço e cálculo do acerto** — diária, triagem e tolerância editáveis em `/configuracoes`, versionados com autor; cálculo no banco (2 h grátis, 25 h = 2 diárias, triagem substitui a estadia) e simulador sem placa nem visita. Versão exibida 1, 2, 3 e chave de auditoria estável. **Sem cobrança real**: nenhuma tabela de cobrança ou pagamento. Prévia v0.0.133 (ref `83837b5`); produção segue `d8f3dbe`.
  - **F2-021 ☑** (24/12, fechada em 28/12 — "Pode fechar a F2-021, está aprovado"): **acerto de saída com dois recibos não fiscais** e **ambientes separados de Caixa e Gerência**. O caixa quita em uma única forma de pagamento e vê todos os veículos do pátio; a gerência isenta ou abona (1 diária por visita, motivo obrigatório impresso com o autorizador) e não recebe; todo acréscimo de serviço entra no saldo. Acerto preso ao **ID da visita**, alçadas verificadas **no banco** e URL do outro perfil recusada pela função. Recibo de entrada na cabine (placa, data e hora, sem valor) e recibo de caixa (serviços, abono, total, forma, operador), em 80 mm, com segunda via e histórico por placa completa. **Provado**: 24 verificações de banco, 13 de tela e 20 combinações de 320 a 1440 px. **Sem cobrança real**: prévia `92085`, **v0.0.8 ref `6880def`**, nada no Supabase, produção segue `d8f3dbe`. Falta o totem da cabine (hardware) e o aval do contador para limpeza/banho; D16/D17 do abono pendente seguem abertos. A trava da cancela é a **F2-022**.
  - **Impressão do pátio ☑** (28/12, aprovada pelo Jean — "Ok, autorizado e aprovado"): **quatro ações por documento** (cupom térmico 80 mm, A4, visualizar, salvar em PDF) no cupom de entrada e no comprovante de saída; **horário com seis casas de segundo**, sem arredondar; **segunda via identificada**, apontando a original, com os mesmos valores — imprimir não registra entrada, baixa nem pagamento; **relatório gerencial em A4** com período, placa e forma filtrados no banco, totais e subtotal por forma. Decisões do Jean: comprovante **não fiscal**, A4 pela **janela do navegador**, cupom automático da cabine **quando o totem e a leitora existirem**. Prévia `92085`, **v0.0.10 ref `9565a31`**. **Provado**: 11 verificações de banco e 9 de tela no link publicado. **Não testado**: impressão física em térmica e A4 e a escolha de destino por formato — sem impressora fora do Posto.
  - **Perfil de gerência ☑** (22/12, testado pelo Jean): papel `manager` no banco, no menu, no convite (Edge Function v8) e no app; gerência entra no Pátio, Triagem, Agenda, Empresas e Motoristas, **sem Equipe, Configurações e tarifas** (só administração). Pré-requisito da F2-021.
  - **F2-010 ◐ em teste**: a fila de trabalho da logística — por etapa, com o botão do próximo passo, ficha e cancelamento com motivo.
  - **F2-011 ◐ em teste**: o checklist virou **dado**. Modelo versionado por fábrica editável em `/checklist`.
  - **F2-012 ◐ em teste**: **checklist digital** — OK / Não conforme (exige nota) / Não se aplica, foto comprimida no celular em bucket privado.
  - **F2-013 ◐ em teste**: **decisão da fábrica** — recusar (triagem cancelada) ou liberar (triagem pronta), com motivo e autor. Aviso em dois textos, com WhatsApp e telefone prontos.
  - **F2-014 ◐ em teste**: **laudo imprimível** — folha A4 em `/laudo/:runId`, emitido na conclusão, versão nova substitui a anterior.
  - **F2-005 ◐**: roteiro de usabilidade entregue, aguardando teste.
- **Duas perguntas da SPEC-F2-04 respondidas pelo Jean em 17/12**: existe monitor na sala de espera, e o telão mostra o nome do motorista.
- **Produção em 17/12: v0.0.96 (ref 34107fa)** — `login-posto-comboio-a8a05.goskip.app`. Desde então a produção recebeu as publicações até a **v0.0.130 (ref `d8f3dbe`)**; a F2-020 e a gerência estão só na prévia.
- **Próximo teste em andamento**: o Jean está percorrendo as etapas de dentro da triagem (cadastro, checklist no celular, decisão da fábrica, laudo e chamada).
- **Próxima elegível: F2-022** (check-out condicionado ao acerto): a saída só libera com o acerto quitado — é a trava da cancela que a F2-021 deixou fora de escopo. **Pausada a pedido do Jean em 24/12**, que pediu para terminar e revisar a F2-021 antes; retomar exige pedido novo.
- **A fábrica já tem checklist próprio em papel, e o Jean não tem acesso a ele agora** (16/12). Não trava nada: quando chegar, entra por cadastro na tela `/checklist`.
- **Telefone da fábrica é pré-requisito do aviso** (F2-013): `company_units.phone` existe, mas CMOC e Vale estão vazias.
- **Plano do Supabase: GRATUITO** (decisão do Jean, 16/12). Consequência: **sem backup automático** — o schema versionado é a única cópia fora do banco.
- **Pendências de painel (Raysson)**: Site URL/Redirect do Auth com `.ap` (quebra convite por e-mail), leaked-password protection, plano pago do Supabase.
- **Pendências de produto**: CNPJ real da CMOC, nome/e-mail de quem opera o portal da fábrica, e a conta definitiva do telão (perfil `display`) com senha própria.
- **Dados de teste na produção**: as provas deixaram triagens, visitas, modelos, fotos e laudos (placas ABC1224, AUDIT01, TST8A01/02, YJX3C77, FLK2A12, NCF5D33, DEC4E13, DEC5E14, LIB4H18, LIB6F15, TEL3G17, APR7G16, LAU7J20, VAL8K21, POR1M30, POR2N31, POR3P32, POR4Q33, NOM3A45). Em 22/12 foram apagadas as **20 visitas abertas de teste** com as dependências, após cópia privada verificada; as encerradas foram preservadas.
- Fases 3, 4 e 5 no roadmap; a fase 3 só começa depois da F2-024.
- Pasta sem credenciais nem dados pessoais reais.
