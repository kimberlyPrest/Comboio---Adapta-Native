# Abono do pernoite por serviço ou abastecimento no Posto

**Origem:** Jean, 22/12/2026 (quatro mensagens). **Situação:** regra fechada; **não implementado**. Entra na tarefa do acerto (F2-021/F2-022).

## O que o Jean decidiu

1. Serviço realizado no Posto ou abastecimento no Posto **pode** abonar o valor do pernoite. É elegibilidade, não isenção automática.
2. **Todo abono tem de gerar lastro de histórico com autoria.** É regra dura, não enfeite de tela.
3. **Teto: 1 diária por visita, não acumulativa.** Dois eventos na mesma visita não somam. Vale para estadia; **triagem fica fora**.
4. **O abono é lançado manualmente**: campo livre para **valor** e **observação**. Não existe lista fechada de serviços elegíveis — quem atende descreve o que houve.

Registro: `05-Cliente/01_projeto/04-Decisoes.md`, DC-14, DC-15 e a tabela de respostas (commits `3f7f205` e `fed0acf`).

## Como o lançamento funciona

| Campo | Obrigatório | O que é |
| --- | --- | --- |
| Valor abonado (R$) | sim | Quanto será abatido; nunca maior que o valor calculado nem que 1 diária |
| Observação | sim | O que houve: abastecimento, lavagem, troca de óleo, restaurante, conveniência — em texto livre |
| Quem lançou | automático | Usuário da sessão, gravado pelo banco |
| Quem autorizou | conforme D15 | Registro separado de quem digitou |
| Data e hora | automático | Hora do banco, nunca a do aparelho |

- **A observação é o comprovante.** Sem ela o lançamento não passa — é o que substitui a lista fechada de serviços.
- **O valor é livre, mas limitado:** se digitarem mais que 1 diária, o sistema recusa com a mensagem e oferece o teto. Não arredonda nem corta em silêncio.
- **Nada é apagado nem reescrito.** Correção só por estorno, com motivo e autor — mesma regra das Salas e dos pagamentos da SPEC-F2-05.
- **O relatório do dia mostra os três números:** diária cheia, abono e líquido. Abono escondido dentro do valor destrói a régua de margem do pátio.
- **A trilha vai para a auditoria do banco**, não só para a tabela do pátio.

## Regra de cálculo

```
limite  = 1 diária da versão vigente no cálculo
abono   = valor digitado, recusado se > limite ou se > valor_calculado
liquido = valor_calculado - abono
```

- O abono nunca passa do que a estadia custa: visita de 1 diária é zerada, visita de 3 diárias paga 2.
- **Não sobra saldo**, o excedente não vira crédito para outra visita.
- O valor da diária usado é o **da versão vigente no cálculo** (DC-12) — abono antigo não é recalculado quando o preço muda.

## O que ainda falta decidir (Jean)

| ID | Ponto | Por que trava |
| --- | --- | --- |
| D15 | **Quem autoriza** dentro do teto: gerência libera direto e responde pelo lançamento na auditoria, ou todo abono sobe para o CEO | Define a permissão no banco e o tempo de espera do motorista na cancela |

Sugestão: gerência libera até o teto e o nome dela fica no lastro; acima do teto, exceção do CEO. Com o teto e a observação obrigatória, o risco de abono indevido fica baixo e o motorista não espera.

## Pontos de desenho

- **Triagem fica fora do abono.** A isenção da triagem é da F2-021 (CA-F2-05-02, só gerência). Misturar cria dois caminhos para o mesmo perdão.
- **Não duplicar com a Fase 3.** A SPEC-F3-04 prevê 1 estadia grátis por abastecimento elegível (mínimo de referência 200 L, validade a confirmar). Com o teto de 1 diária por visita, essa regra é **antecipada** para o acerto — na F3-04 ela não pode virar segundo benefício sobre a mesma visita.
- **Raysson fecha o mínimo de litros pela margem:** 200 L × margem do diesel tem de cobrir a diária com folga. Se não cobrir, o mínimo sobe — não o teto.
- **Abono não bloqueia a saída.** Sem observação, o caixa cobra a diária cheia e o ajuste acontece depois; travar a cancela por abono vira problema de pátio.
