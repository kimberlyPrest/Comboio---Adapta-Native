# Abono do pernoite por serviço ou abastecimento no Posto

**Origem:** Jean, 22/12/2026 (três mensagens). **Situação:** regra fechada; **não implementado**. Entra na tarefa do acerto (F2-021/F2-022).

## O que o Jean decidiu

1. Serviço realizado no Posto ou abastecimento no Posto **pode** abonar o valor do pernoite. É elegibilidade, não isenção automática.
2. **Todo abono tem de gerar lastro de histórico com autoria.** É regra dura, não enfeite de tela.
3. **Teto: 1 diária por visita, não acumulativa.** Dois eventos na mesma visita não somam. Vale para estadia; **triagem fica fora**.

Registro: `05-Cliente/01_projeto/04-Decisoes.md`, DC-14 e a tabela de respostas (commit `3f7f205`).

## O que "lastro de histórico e autoria" exige

- **Valor original e valor abonado em linhas separadas.** A estadia calculada continua registrada inteira; o abono é um registro próprio que aponta para ela. Nunca sobrescrever o valor calculado.
- **Cada abono guarda:** valor abonado, motivo (abastecimento ou serviço), comprovante (litros e cupom; nota ou ordem de serviço), placa/visita, **quem lançou**, **quem autorizou**, data e hora.
- **Nada é apagado nem reescrito.** Correção só por estorno, que é um novo registro com motivo e autor — mesma regra já usada em Salas ("emitido nunca é reescrito") e nos pagamentos da SPEC-F2-05 (somente inserção).
- **Quem autoriza fica separado de quem lança.** O operador/portaria lança o pedido; a autorização é de gerência ou CEO. O mesmo usuário não pode lançar e autorizar o próprio abono sem que isso fique visível no histórico.
- **O relatório do dia mostra os três números:** diária cheia, abono e líquido. Abono escondido dentro do valor destruiria a régua de margem do pátio.
- **A trilha vai para a auditoria do banco**, não só para uma tabela de negócio.

## Regra de cálculo do abono

```
abono = min(valor_calculado_da_estadia, 1 diária da versão vigente)
liquido = valor_calculado_da_estadia - abono
```

- O abono nunca passa do que a estadia custa: visita de 1 diária (R$ 80) não abona R$ 80 duas vezes nem gera crédito para a próxima.
- **Não sobra saldo.** O que exceder o teto não é acumulado nem transportado para outra visita.
- Vale **1 diária por visita**, independentemente de ter havido abastecimento, serviço ou os dois.
- O valor da diária usado é o **da versão vigente no cálculo**, como no preço da estadia (DC-12) — abono antigo não é recalculado quando o preço muda.

## O que ainda falta decidir (Jean)

| ID | Ponto | Por que trava |
| --- | --- | --- |
| D14 | **Quais serviços qualificam** (lavagem, troca de óleo, restaurante, conveniência) e o comprovante de cada um | Sem a lista, qualquer serviço abona e o abono vira decisão de palavra |
| D15 | **Quem autoriza** dentro do teto: gerência libera direto no caixa ou todo abono sobe para o CEO | Define a tela, a permissão e o tempo de espera do motorista |

Enquanto D14 e D15 não fecharem, **não implementar**: a regra de valor está pronta, mas sem elas o operador não tem o que conferir nem a quem pedir.

## Pontos de desenho

- **Triagem fica fora do abono.** A isenção da triagem é da F2-021 (CA-F2-05-02, só gerência). Misturar as duas cria dois caminhos para o mesmo perdão.
- **Não duplicar com a Fase 3.** A SPEC-F3-04 prevê 1 estadia grátis por abastecimento elegível (mínimo de referência 200 L, não acumulativo, validade a confirmar). Com o teto de 1 diária por visita, essa regra é **antecipada** para o acerto da fase 2 — na F3-04 ela não pode virar um segundo benefício sobre a mesma visita.
- **Raysson fecha o mínimo de litros pela margem:** 200 L × margem do diesel tem de cobrir a diária com folga. Se não cobrir, o mínimo sobe — não o teto.
- **Abono não bloqueia a saída.** Sem comprovante, o caixa cobra a diária cheia e o motorista resolve depois; travar a cancela por abono vira problema de pátio.
