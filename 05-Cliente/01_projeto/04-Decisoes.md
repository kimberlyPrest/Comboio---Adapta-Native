# Registro de decisões e pendências

Atualizado em 22/12/2026. Respostas novas do cliente entram na tabela "Respostas registradas durante a execução", com data e task.

## Decidido

| ID | Decisão | Origem |
| --- | --- | --- |
| DC-01 | O novo projeto prioriza pátio e triagem, não o antigo ciclo financeiro. | Re-alinhamento de 18/09/2026 |
| DC-02 | Chegada espontânea continua possível; reserva é previsão, não pré-requisito. | Reunião de 22/09 |
| DC-03 | Fase 1 inclui cadastro separado de empresa, motorista e equipe interna. | 29/09 |
| DC-04 | Stack: Skip (goskip.dev) + Supabase. | 29/09 |
| DC-05 | Reconhecimento facial via AWS fica para a fase 5. | 29/09; revisão de 10/11 |
| DC-06 | Equipamentos físicos são adquiridos pela Comboio; integração exige fornecedor e homologação. | Reunião de 22/09 |
| DC-07 | Fases reorganizadas (escopo v2.0): cobrança à vista na fase 2; contratos, faturas e bonificação na fase 3. | Documento do cliente de 26/09; revisão de 10/11 |
| DC-08 | A logística faz o cadastro operacional e o checklist; a fábrica chama pelo portal; a não conformidade não bloqueia (quem decide é a fábrica). (ex-D2) | Documento do cliente de 26/09 |
| DC-09 | Capacidade de 500 caminhões, 100 carros e 100 motos; alerta acima de 90%, sem bloqueio. (ex-D6) | Documento do cliente de 26/09 |
| DC-10 | Ajustes de layout pedidos em 28/10 entram como primeira leva da fase 2. | Call de acompanhamento de 28/10 |
| DC-11 | Cadastro do motorista exige verificação presencial (antifraude). | Consultoria de 29/09 |
| DC-12 | **O valor da diária é campo editável**, alterado pela própria Comboio sem publicar versão nova do sistema. Cada alteração cria uma **versão de parâmetro** com autor e hora; cobrança já registrada **não muda** (usa a versão vigente no momento do cálculo). | Jean, 22/12/2026 |
| DC-13 | **Depois de 2 h de permanência cobra-se a diária inteira**, sem cobrança por hora. (fecha a D7 junto com a resposta de 22/12) | Jean, 22/12/2026 |
| DC-14 | **Abono do pernoite**: serviço ou abastecimento realizado no Posto pode abonar a estadia, com teto de **1 diária por visita, não acumulativa**. Não é isenção automática: depende de comprovante e de autorização, e todo abono gera **lastro de histórico com autoria** (valor original e abonado separados, motivo, comprovante, quem lançou, quem autorizou e hora; correção só por estorno). | Jean, 22/12/2026 |
| DC-15 | **O abono é lançado manualmente**: campo livre para **valor** e **observação**. Não existe lista fechada de serviços elegíveis — quem lança descreve o que houve e o valor. O teto da DC-14 continua valendo e a observação passa a ser o comprovante textual, obrigatória. | Jean, 22/12/2026 |
| DC-16 | **Todo abono, mesmo dentro do teto de 1 diária, exige aprovação do CEO.** Não existe liberação automática pela gerência nem pelo caixa; o lançamento nasce pendente e só produz efeito depois do aceite do CEO, que fica registrado no lastro. | Jean, 22/12/2026 |

## A validar (o agente pergunta na task indicada)

| ID | Ponto | Pergunta na task |
| --- | --- | --- |
| D1 | Política de confirmação/cota das previsões de estacionamento. | — (sem investimento novo em previsões) |
| D3 | Ativação de motorista sem e-mail. | — |
| D5 | Atraso, no-show e reprogramação. | — |
| ~~D7~~ | ~~Estadia: 25 h = 1 ou 2 estadias? Valores R$ 80 / R$ 100 / 2 h; moto paga igual?~~ **Respondida em 22/12/2026** — ver "Respostas registradas". | F2-020 |
| D8 | Fornecedor, câmera, interface e custos AWS. | Fase 5 |
| D9 | Checklist real de cada fábrica; retenção das fotos. | F2-011, F2-012 |
| D10 | Base legal, retenção e papéis no tratamento biométrico. | Fase 5 |
| D11 | TV no salão de espera; fábricas e unidades iniciais; quem paga a triagem. | F2-007, F2-018 |
| D12 | Bonificação: validade do crédito e mínimo de litros. | F3-014 |
| D13 | Garantias aceitas, ciclo e vencimento de fatura, substituto do CEO na aprovação. | F3-005, F3-006 |
| ~~D14~~ | ~~Quais serviços do Posto qualificam o abono e qual comprovante cada um exige~~ **Respondida em 22/12/2026**: campo livre de valor e observação, sem lista fechada (DC-15). | F2-021 |
| ~~D15~~ | ~~Quem autoriza o abono~~ **Respondida em 22/12/2026**: todo abono, mesmo dentro do teto, é aprovado pelo CEO (DC-16). | F2-021 |
| D16 | **Substituto do CEO na aprovação do abono** (viagem, fim de semana, madrugada): aprova quem, e a saída do veículo espera ou é liberada com o abono pendente? | F2-021 |

## Respostas registradas durante a execução

| Data | ID | Resposta | Quem respondeu | Task |
| --- | --- | --- | --- | --- |
| 22/12/2026 | D7 | **25 h = 2 diárias.** A segunda começa assim que a permanência passar de 24 h no pátio (`subtract_tolerance=false`). As 2 h grátis são tolerância para não cobrar, não desconto no tempo total. O valor da diária fica em campo editável (DC-12); os valores iniciais seguem o documento de 26/09 (R$ 80 a diária, R$ 100 a triagem, 2 h de tolerância). | Jean | F2-020 |
| 22/12/2026 | Abono | **Teto de 1 diária por visita, não acumulativa.** Abastecimento ou serviço no Posto abona no máximo 1 diária por visita; dois eventos na mesma visita não somam. Exigido lastro de histórico com autoria em todo abono (DC-14). | Jean | F2-021 |
| 22/12/2026 | D14 | **Abono manual**: um campo para valor e outro para observação, preenchidos por quem atende. Sem lista fechada de serviços (DC-15). | Jean | F2-021 |
| 22/12/2026 | D15 | **Todo abono, mesmo dentro do teto, precisa da aprovação do CEO** (DC-16). Nada é liberado pela gerência ou pelo caixa sem o aceite dele. | Jean | F2-021 |

Regra de trabalho: até a validação, seguir o padrão escrito em cada pergunta da SPEC. Não converter pendência em funcionalidade por suposição.
