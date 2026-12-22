# Abono do pernoite por serviço ou abastecimento no Posto

**Origem:** Jean, 22/12/2026 (duas mensagens). **Situação:** requisito registrado; **não implementado**. Depende do teto e da tarefa do acerto (F2-021/F2-022).

## O que o Jean decidiu

1. Serviço realizado no Posto ou abastecimento no Posto **pode** abonar o valor do pernoite. É elegibilidade, não isenção automática.
2. **Todo abono tem de gerar lastro de histórico com autoria.** É regra dura, não enfeite de tela.

## O que "lastro de histórico e autoria" exige

- **Valor original e valor abonado em linhas separadas.** A estadia calculada continua registrada inteira; o abono é um registro próprio que aponta para ela. Nunca sobrescrever o valor calculado.
- **Cada abono guarda:** valor abonado, motivo (abastecimento ou serviço), comprovante (litros e cupom; nota ou ordem de serviço), placa/visita, **quem lançou**, **quem autorizou**, data e hora.
- **Nada é apagado nem reescrito.** Correção só por estorno, que é um novo registro com motivo e autor — mesma regra já usada em Salas ("emitido nunca é reescrito") e nos pagamentos da SPEC-F2-05 (somente inserção).
- **Quem autoriza fica separado de quem lança.** O operador/portaria lança o pedido; a autorização é de gerência ou CEO. O mesmo usuário não pode lançar e autorizar o próprio abono sem que isso fique visível no histórico.
- **O relatório do dia mostra os dois números:** diária cheia, abono e líquido. Abono escondido dentro do valor destruiria a régua de margem do pátio.
- **A trilha vai para a auditoria do banco**, não só para uma tabela de negócio.

## O que ainda falta decidir (Jean)

**Teto do abono por visita.** Opções na mesa:

| Opção | Regra | Efeito |
| --- | --- | --- |
| A (recomendada) | 1 diária por visita, não acumulativa | Alinhada à regra de 200 L da SPEC-F3-04; não abre buraco em estadia longa |
| B | 1 diária por evento, somando abastecimento + serviço | Abona até 2 diárias na mesma visita |
| C | Abono livre, sempre com aprovação do CEO | Máxima flexibilidade; com lastro obrigatório, o risco fica na aprovação |

## Pontos de desenho

- **Triagem fica fora do abono.** A isenção da triagem é da F2-021 (CA-F2-05-02, só gerência). Misturar as duas cria dois caminhos para o mesmo perdão.
- **Não duplicar com a Fase 3.** A SPEC-F3-04 já prevê 1 estadia grátis por abastecimento elegível (mínimo de referência 200 L, não acumulativo, validade a confirmar). Se a opção A vencer, essa regra é antecipada para o acerto da fase 2 e não vira um segundo benefício depois.
- **Raysson fecha o teto pela margem:** 200 L × margem do diesel tem de cobrir a diária com folga.
- **Serviço elegível precisa de lista fechada** (lavagem, troca de óleo, restaurante, conveniência) e de como o operador comprova — senão vira abono de palavra.
