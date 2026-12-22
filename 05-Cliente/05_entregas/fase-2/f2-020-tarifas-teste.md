# F2-020 — Tarifas do Pátio em simulação

**Data:** 22/12/2026 · **Situação:** entregue em prévia, aguardando teste humano. Não concluir nem publicar em produção antes do aceite e da autorização correspondente.

- **Prévia:** https://login-posto-comboio-a8a05--preview.goskip.app/configuracoes — v0.0.131, ref `792f265`. A versão publicada do aplicativo continua `d8f3dbe`.
- **Escopo autorizado:** parâmetros de teste editáveis, cálculo versionado, sem cobrança real. `Configuracoes` em `src/app/pages/Equipe.tsx` inclui `src/app/pages/TarifasPatio.tsx`. Migração versionada no projeto Skip: `supabase/migrations/20261222000001_f2_020_parametros_teste.sql`, observada no histórico Supabase como `20261222000001`.
- **Comportamento:** Administração ativa edita diária, triagem e tolerância em minutos. Salvar cria versão e auditoria com autor, hora e valores anterior/novo. Sem alteração não duplica; edição concorrente não sobrescreve valores novos. O simulador não recebe placa nem ID de visita e não chama checkout.
- **Regra:** com 120 minutos de tolerância e diária de R$ 80, 2h00 → R$ 0; 2h01 → R$ 80; 24h00 → R$ 80; 24h01 e 25h → R$ 160; 48h01 → R$ 240. Triagem de 30h → R$ 100, sem diária. A tolerância não é subtraída do tempo total.

## Evidências

- PGlite local: 1 caso RED de baseline e 20 verificações após a migração, cobrindo S901–S905, S910, bordas com precisão de microssegundos, permissões, histórico, concorrência, auditoria, validação e reversão.
- Interface isolada: 5 verificações em jsdom, usando o componente real e respostas do banco simuladas, incluindo erro de gravação e edição com vírgula decimal.
- Supabase: prova com perfis existentes, sem credenciais no script. A edição de teste e a respectiva auditoria foram revertidas. Confirmados cálculo de borda, uso da versão vigente, valor histórico, negativa ao Caixa, versão inicial preservada, ausência de `visit_charges` e `payments` e definição de `check_out_visit` idêntica antes/depois. Visitas: 0 abertas e 10 encerradas antes do teste humano.
- Skip: configuração, análise estática, build e integrações passaram; a plataforma não executou suíte própria. O arquivo JavaScript servido pela prévia contém a seção Tarifas do Pátio e a chamada ao simulador. A interação autenticada no navegador ainda é o teste de aceite.
- Se a prévia precisar recuar, voltar ao front anterior: a migração é aditiva e não é chamada pelo app operacional. Manter as versões de tarifa e a auditoria, sem apagar dados.

## Roteiro de aceite

1. Entrar na prévia com perfil Administração; atualizar com Ctrl+F5 e abrir Configurações → Tarifas do Pátio. Ver a faixa de período de teste, diária R$ 80, triagem R$ 100 e tolerância 120 minutos.
2. Simular 2h00 e 2h01 sem triagem. Esperar R$ 0 e R$ 80.
3. Simular 25h sem triagem. Esperar 2 diárias e R$ 160.
4. Alterar só a diária para R$ 90, salvar e simular 25h novamente: R$ 180. Conferir no histórico que R$ 80 continua na versão anterior. Voltar a diária para R$ 80 ao final; a volta gera nova versão, sem apagar histórico.
5. Opcional: em perfil Caixa, Configurações não deve abrir. Nenhum passo altera visita, quita ou libera saída.

## Requisito de negócio recebido durante a entrega — abono de pernoite

Jean, 22/12: serviço realizado no Posto ou abastecimento no Posto pode justificar abono do valor do pernoite. Não há decisão nova de isenção automática, limite de diárias, quais serviços qualificam, nem alçada operacional. Isso não muda a tarifa-base da F2-020. Para o desenho do acerto, avaliar abono separado do valor original, com registro de motivo, comprovante, responsável e saldo; não aplicar à triagem por suposição. Conciliar o recorte com a isenção da F2-021 e com o crédito por abastecimento já especificado na F3-04, sem duplicar benefício nem trocar o mínimo/validade por inferência. Aguardar definição e autorização antes de implementar o abono.
