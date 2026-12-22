# Abono do pernoite por serviço ou abastecimento no Posto

**Origem:** Jean, 22/12/2026 (cinco mensagens). **Situação:** regra fechada; **não implementado**. Entra na tarefa do acerto (F2-021/F2-022).

## O que o Jean decidiu

1. Serviço realizado no Posto ou abastecimento no Posto **pode** abonar o valor do pernoite. É elegibilidade, não isenção automática.
2. **Todo abono tem de gerar lastro de histórico com autoria.** Regra dura, não enfeite de tela.
3. **Teto: 1 diária por visita, não acumulativa.** Dois eventos na mesma visita não somam. Vale para estadia; **triagem fica fora**.
4. **O abono é lançado manualmente**: campo livre para **valor** e **observação**. Não existe lista fechada de serviços elegíveis — quem atende descreve o que houve.
5. **Todo abono, mesmo dentro do teto, exige aprovação do CEO.** Não existe liberação automática pela gerência nem pelo caixa.

Registro: `05-Cliente/01_projeto/04-Decisoes.md`, DC-14, DC-15, DC-16 e a tabela de respostas (commits `3f7f205`, `fed0acf`, `c4743d3`).

## Como o lançamento funciona

| Campo | Obrigatório | O que é |
| --- | --- | --- |
| Valor abonado (R$) | sim | Quanto será abatido; nunca maior que o valor calculado nem que 1 diária |
| Observação | sim | O que houve: abastecimento, lavagem, troca de óleo, restaurante, conveniência — em texto livre |
| Quem lançou | automático | Usuário da sessão, gravado pelo banco |
| Aprovação do CEO | sim | Nome e hora de quem aprovou; sem isso o abono não produz efeito |
| Data e hora | automático | Hora do banco, nunca a do aparelho |

- **A observação é o comprovante.** Sem ela o lançamento não passa — é o que substitui a lista fechada de serviços.
- **O valor é livre, mas limitado:** se digitarem mais que 1 diária, o sistema recusa com a mensagem e oferece o teto. Não arredonda nem corta em silêncio.
- **O abono nasce pendente.** Só vira abatimento depois do aceite do CEO; enquanto isso, o valor calculado continua valendo por inteiro.
- **Nada é apagado nem reescrito.** Correção só por estorno, com motivo e autor — mesma regra das Salas e dos pagamentos da SPEC-F2-05.
- **O relatório do dia mostra os três números:** diária cheia, abono aprovado e líquido. Abono escondido dentro do valor destrói a régua de margem do pátio.
- **A trilha vai para a auditoria do banco**, não só para a tabela do pátio.

## Regra de cálculo

```
limite  = 1 diária da versão vigente no cálculo
abono   = valor digitado, recusado se > limite ou se > valor_calculado
efeito  = 0 enquanto pendente; = abono depois da aprovação do CEO
liquido = valor_calculado - efeito
```

- O abono nunca passa do que a estadia custa: visita de 1 diária é zerada, visita de 3 diárias paga 2.
- **Não sobra saldo**, o excedente não vira crédito para outra visita.
- O valor da diária usado é o **da versão vigente no cálculo** (DC-12) — abono antigo não é recalculado quando o preço muda.

## Ponto que precisa de decisão com a regra do CEO (D16)

Com todo abono dependendo do CEO, o veículo pode chegar à cancela com o abono pendente — e a saída não pode depender da presença dele.

Minha recomendação: **a saída não espera o abono.** O caixa cobra o valor calculado, a visita fecha, e o abono pendente fica registrado para aprovação e devolução depois. Prender o caminhão na cancela por causa de R$ 80 custa mais que o abono, e a rua não é lugar de fila.

Duas perguntas para fechar:

| ID | Ponto | Por que trava |
| --- | --- | --- |
| D16 | **Substituto do CEO** (viagem, fim de semana, madrugada): quem aprova, ou o abono espera? | Sem substituto, todo abono de fim de semana para na mesa dele |
| D17 | **Abono pendente e saída**: cobra cheio e devolve depois, ou a visita fica aberta aguardando aprovação? | Define se o pátio ganha fatura pendente ou cancela travada |

## Pontos de desenho

- **Triagem fica fora do abono.** A isenção da triagem é da F2-021 (CA-F2-05-02, só gerência). Misturar cria dois caminhos para o mesmo perdão.
- **Não duplicar com a Fase 3.** A SPEC-F3-04 prevê 1 estadia grátis por abastecimento elegível (mínimo de referência 200 L, validade a confirmar). Com o teto de 1 diária por visita, essa regra é **antecipada** para o acerto — na F3-04 ela não pode virar segundo benefício sobre a mesma visita.
- **Raysson fecha o mínimo de litros pela margem:** 200 L × margem do diesel tem de cobrir a diária com folga. Se não cobrir, o mínimo sobe — não o teto.
- **Aprovação do CEO pede tela própria**: o abono pendente precisa aparecer para ele aprovar em um toque, com placa, visita, valor, observação e quem lançou. Aprovar por telefone sem registro mata o lastro.
