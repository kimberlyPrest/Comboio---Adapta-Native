# Abono do pernoite por serviço ou abastecimento no Posto

**Origem:** Jean, 22/12/2026 (seis mensagens). **Situação:** regra fechada; **não implementado**. Entra na tarefa do acerto (F2-021/F2-022), com a auditoria filtrada na F2-023.

## O que o Jean decidiu

1. Serviço realizado no Posto ou abastecimento no Posto **pode** abonar o valor do pernoite. É elegibilidade, não isenção automática.
2. **Todo abono tem de gerar lastro de histórico com autoria.** Regra dura, não enfeite de tela.
3. **Teto: 1 diária por visita, não acumulativa.** Dois eventos na mesma visita não somam. Vale para estadia; **triagem fica fora**.
4. **O abono é lançado manualmente**: campo livre para **valor** e **observação**. Não existe lista fechada de serviços elegíveis — quem atende descreve o que houve.
5. **A gerência libera o abono**, sem passar pelo CEO. A justificativa do próprio Jean: o lançamento gera auditoria, então o controle não é a aprovação prévia — é a trilha conferível depois.
6. **A auditoria tem filtros** para o CEO verificar liberações.

Registro: `05-Cliente/01_projeto/04-Decisoes.md` — DC-14, DC-15 e **DC-17** (que revoga a DC-16, de aprovação obrigatória do CEO, pedida e desfeita no mesmo dia). Commits `3f7f205`, `fed0acf`, `2fce55e`.

## Como o lançamento funciona

| Campo | Obrigatório | O que é |
| --- | --- | --- |
| Valor abonado (R$) | sim | Quanto será abatido; nunca maior que o valor calculado nem que 1 diária |
| Observação | sim | O que houve: abastecimento, lavagem, troca de óleo, restaurante, conveniência — em texto livre |
| Quem lançou | automático | Usuário da sessão, gravado pelo banco |
| Quem liberou | automático | Gerente que aprovou, com hora; pode ser a mesma pessoa que lançou, e isso fica visível |
| Data e hora | automático | Hora do banco, nunca a do aparelho |

- **A observação é o comprovante.** Sem ela o lançamento não passa — é o que substitui a lista fechada de serviços.
- **O valor é livre, mas limitado:** acima de 1 diária o sistema recusa com a mensagem e mostra o teto. Não arredonda nem corta em silêncio.
- **A liberação é imediata**, no ato do atendimento: o motorista não espera na cancela.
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

## Auditoria: o que o CEO precisa enxergar

Com a liberação na gerência, **a auditoria passa a ser o controle**. Ela precisa responder, sem pedir ajuda a ninguém:

| Filtro | Para quê |
| --- | --- |
| Tipo de evento | separar abono de isenção, de exceção de saída e de mudança de preço |
| Pessoa | ver tudo que um gerente lançou ou liberou no período |
| Período | fechar o mês e comparar com o anterior |
| Placa / visita | reconstruir um caso específico do começo ao fim |
| Valor | achar abono acima de um limite e ordenar do maior para o menor |
| Situação | pendente, liberado, estornado |

- **Totalizador por pessoa e por mês** é o que revela padrão: muitos abonos do mesmo gerente, sempre no mesmo turno, sempre no mesmo valor.
- **Exportação em planilha** para o CEO cruzar fora do sistema, se ele quiser.
- Nada de auditoria que só lista tudo: sem filtro e sem total, ninguém acha o caso.

## Pontos de desenho

- **Triagem fica fora do abono.** A isenção da triagem é da F2-021 (CA-F2-05-02, só gerência). Misturar cria dois caminhos para o mesmo perdão.
- **Não duplicar com a Fase 3.** A SPEC-F3-04 prevê 1 estadia grátis por abastecimento elegível (mínimo de referência 200 L, validade a confirmar). Com o teto de 1 diária por visita, essa regra é **antecipada** para o acerto — na F3-04 ela não pode virar segundo benefício sobre a mesma visita.
- **Raysson fecha o mínimo de litros pela margem:** 200 L × margem do diesel tem de cobrir a diária com folga. Se não cobrir, o mínimo sobe — não o teto.
- **Quem não é gerente continua sem liberar.** Operador, logística e caixa lançam o pedido; a liberação é de gerência ou CEO, e a tela mostra quem liberou em cada linha.
