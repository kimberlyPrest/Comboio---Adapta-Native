# F2-021 — Acerto de saída com os dois recibos

**Data:** 23/12/2026 · **Situação:** implementada e provada; **aprovada pelo Jean — "está aprovado"**. Não publicar em produção nem ativar cobrança real sem autorização.

- **Prévia:** https://patio-comboio-previa-f2-021-eb791--preview.goskip.app/ — projeto Skip `92085`, v0.0.3, ref `aaf30bc`. Produção do app de Pátio continua `d8f3dbe`.
- **Escopo:** acerto de saída com **dois recibos não fiscais**, quitação em uma única forma, isenção e abono pela gerência, serviços adicionais no saldo. **Sem cobrança real.**
- **Nada no Supabase:** o banco roda dentro do navegador (PGlite). Nenhuma visita real foi tocada.

## Comportamento entregue

- **Recibo de entrada (cabine)** — placa, data e hora, "REGISTRO DE ENTRADA — NÃO FISCAL", **sem valor**. No produto é a cabine automática que emite; na prévia o evento é simulado e nenhuma impressora é acionada.
- **Recibo de caixa** — placa, entrada, baixa, permanência, serviços um a um, bloco de abono (valor original, abonado, cobrado, motivo e autorizador), total pago, forma de pagamento, status e operador.
- **Uma forma por quitação** (DC-20): dinheiro, Pix, débito ou crédito. Não existe pagamento dividido.
- **Abono e isenção só pela gerência** (DC-17), com **motivo obrigatório** e **teto de 1 diária por visita, não acumulativo** (DC-14). O caixa não abona; a gerência não quita.
- **Todo acréscimo de serviço entra no saldo** (DC-19) — limpeza, banho e "outro" com descrição livre — e recalcula a quitação. Serviço depois da baixa é recusado.
- **Segunda via idempotente**: mesmo número, mesmos valores, tarja SEGUNDA VIA; nunca gera recibo novo.
- **Histórico por placa** com filtro de período.
- **Impressão em 80 mm como texto não fiscal** — o estacionamento é serviço (LC 116 item 11.01), não mercadoria.

## Provas

**27 verificações de banco (PGlite)**, incluindo: 25 h = 2 diárias = R$ 160; limpeza R$ 30 → R$ 190; banho R$ 20 → R$ 210; abono R$ 80 → R$ 130; quitação fecha exatamente o saldo; motivo obrigatório recusado sem texto; segunda via não cria recibo; isenção gera recibo com valor R$ 0,00; "a faturar" não emite recibo de pagamento; caixa não abona e gerência não quita; identificador repetido com dados diferentes é recusado; falha desfaz serviço, recibo e acerto juntos.

**10 verificações de tela (Chromium)**: recibo de entrada sem valor e com data/hora; serviços somando no saldo; gerência sem botão de quitar e caixa sem botão de abonar; abono exigindo motivo; recibo com itens, abono e autorizador; recarregar começa laboratório limpo; segunda via preservada; impressão só da via; celular de 390 px sem corte e botões ≥ 44 px; filtro de período; **nenhuma chamada ao banco operacional**.

**No link da prévia**, refeito do zero: 25 h = **R$ 160,00** → limpeza R$ 30 = **R$ 190,00** → abono R$ 80 com motivo = **R$ 110,00** → quitação **Pix** → recibos **nº 000001** (entrada) e **nº 000002** (caixa) → segunda via com o mesmo número. Evidência: `artifacts/f2-021/previa-recebida-20261223.png`.

## Limites desta entrega

- **O recibo automático na cabine depende do totem e da impressora**, que não foram comprados. A prévia simula o evento.
- **A descrição de limpeza e banho no recibo** precisa do aval do contador (Raysson).
- **Abono pendente na saída (D16/D17)**: recomendação registrada — cobrar cheio e devolver depois, sem travar a cancela. O Jean ainda não decidiu.
- **Nada foi para produção.** A publicação é a F2-025, com autorização.

## Duas correções de mesa

- O Skip **recusa gravar o `vite.config.ts`** do projeto novo; sem ele o PGlite não carrega. Resolvido carregando o banco local por **import dinâmico do pacote publicado**, e a prévia funciona sem essa configuração.
- No SQL do laboratório, `f2_021_servicos` era criada **antes das tabelas que lê**. Corrigido: tabelas primeiro, funções depois.
