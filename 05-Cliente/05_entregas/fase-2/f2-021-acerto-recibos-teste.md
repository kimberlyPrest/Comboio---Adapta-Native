# F2-021 — Acerto de saída com os dois recibos

**Data:** 23/12/2026, fechada em 28/12/2026 · **Situação:** implementada e provada; **aprovada pelo Jean — "está aprovado" (24/12) e "Pode fechar a F2-021, está aprovado" (28/12)**. Não publicar em produção nem ativar cobrança real sem autorização.

- **Prévia:** https://patio-comboio-previa-f2-021-eb791--preview.goskip.app/ — projeto Skip `92085`, v0.0.8, ref `6880def`. Produção do app de Pátio continua `d8f3dbe`.
- **Escopo:** acerto de saída com **dois recibos não fiscais**, quitação em uma única forma, isenção e abono pela gerência, serviços adicionais no saldo, **ambientes separados de Caixa e Gerência**. **Sem cobrança real.**
- **Nada no Supabase:** o banco roda dentro do navegador (PGlite). Nenhuma visita real foi tocada.

## Comportamento entregue

- **Recibo de entrada (cabine)** — placa, data e hora, "REGISTRO DE ENTRADA — NÃO FISCAL", **sem valor**. No produto é a cabine automática que emite; na prévia o evento é simulado e nenhuma impressora é acionada.
- **Recibo de caixa** — placa, entrada, baixa, permanência, serviços um a um, bloco de abono (valor original, abonado, cobrado, motivo e autorizador), total pago, forma de pagamento, status e operador.
- **Uma forma por quitação** (DC-20): dinheiro, Pix, débito ou crédito. Não existe pagamento dividido.
- **Abono e isenção só pela gerência** (DC-17), com **motivo obrigatório** e **teto de 1 diária por visita, não acumulativo** (DC-14). O caixa não abona; a gerência não quita.
- **Todo acréscimo de serviço entra no saldo** (DC-19) — limpeza, banho e "outro" com descrição livre — e recalcula a quitação. Serviço depois da baixa é recusado.
- **Segunda via idempotente**: mesmo número, mesmos valores, tarja SEGUNDA VIA; nunca gera recibo novo.
- **Ambientes separados por perfil do login:** Caixa em `/caixa` (presentes, serviços, recebimento em uma forma e histórico) e Gerência em `/gerencia` (painel, movimentações, relatórios, histórico, isenção e abono). URL do outro perfil é recusada **pelo banco**, não por botão escondido.
- **Acerto preso ao ID da visita** — a mesma placa tem várias passagens; a confirmação repete placa, visita e valor.
- **Histórico por placa** com placa completa, somente leitura e só visitas encerradas. As duas telas distinguem claramente **pátio** (em andamento) de **histórico** (encerradas).
- **Impressão em 80 mm como texto não fiscal** — o estacionamento é serviço (LC 116 item 11.01), não mercadoria.

## Provas

**24 verificações de banco (PGlite)**: sem sessão não lista nada; o perfil vem do banco, não da tela; caixa não lê o painel, não abona e não emite recibo de caixa; gerência não abre acerto, não lança serviço e não quita; 25 h = 2 diárias = R$ 160; limpeza R$ 30 → R$ 190; abono R$ 80 com motivo → R$ 110; segundo abono recusado; quitação fecha o saldo exato; placa do recibo vem da visita; segunda via não duplica; histórico só de encerradas e só com placa completa; usuário sem perfil é recusado em tudo.

**13 verificações de tela (Chromium)**: menus por perfil; as 4 URLs da gerência recusadas para o caixa e as 2 do caixa para a gerência, sem carregar dados; seleção de veículo com placa em destaque; serviço somando no saldo; recebimento com placa e recibo; abono sem motivo recusado e com motivo registrado; relatório por forma; histórico; sessão encerrada; **20 combinações de 320 a 1440 px sem corte, sobreposição, rolagem ou alvo abaixo de 44 px**.

**No link da prévia**, refeito em 24/12 e em 28/12: 4 veículos no pátio → ABC1D23 25 h = **R$ 160,00** → limpeza R$ 30 = **R$ 190,00** → quitação **Pix** → recibo de caixa com **TOTAL PAGO R$ 190,00**; gerência com painel e abono de TST4E26 com motivo; `/gerencia` como caixa e `/caixa` como gerência recusados.

## Limites desta entrega

- **O recibo automático na cabine depende do totem e da impressora**, que não foram comprados. A prévia simula o evento.
- **A descrição de limpeza e banho no recibo** precisa do aval do contador (Raysson).
- **Abono pendente na saída (D16/D17)**: recomendação registrada — cobrar cheio e devolver depois, sem travar a cancela. O Jean ainda não decidiu.
- **A tela ainda não chama a saída real** (`check_out_visit`): a trava da cancela é a **F2-022**.
- **Nada foi para produção.** A publicação é a F2-025, com autorização.

## Revisão visual (tentada e revertida)

Em 24/12 foi aplicada uma camada visual nova (preto e laranja, menu lateral) na v0.0.6 `0b82e6d`, aprovada em amostra. **A pedido do Jean, o visual da v0.0.5 foi restaurado em 28/12 (v0.0.7 `0cc70c2`)** e a camada ficou arquivada, fora do app. A v0.0.8 `6880def` removeu o bloco de contas de teste da tela de entrada — ele existia só na prévia e nunca no app real.

## Impressão (28/12/2026 — aprovada: "Ok, autorizado e aprovado.")

- **Quatro ações por documento**: Imprimir cupom térmico (80 mm), Imprimir em A4, Visualizar documento e Salvar em PDF — tanto no **cupom de entrada** quanto no **comprovante de saída**.
- **Horário exato**: seis casas de segundo, lidas do banco (`f2_021_instante`), sem arredondar — o mesmo texto na tela e no papel.
- **Segunda via identificada**: a 1ª impressão carimba o documento; a 2ª cria uma via nova com `original` apontando a primeira, repetindo placa, valores, forma e horário. Pedir de novo devolve **a mesma** via — nunca uma terceira — e nada é lançado em cobrança, evento ou pagamento.
- **Relatório A4 da gerência**: período, placa e forma filtrados **no banco**, com totais, subtotal por forma e cabeçalho repetido na paginação. A aba Relatórios passou a ter uma fonte só (antes misturava o recorte filtrado com os blocos da amostra inteira).
- **Decisões do Jean**: comprovante **não fiscal**; A4 pela **janela do navegador**; **cupom automático da cabine** só quando o totem e a leitora de placa existirem.
- **Provado**: 11 verificações de banco e 9 de tela **no link publicado**. **Não testado**: impressão física em térmica e A4 e a escolha de destino por formato — fecha no equipamento do Posto.
- **Versão**: prévia `92085`, v0.0.10 `9565a31`; produção segue `d8f3dbe`.

## Duas correções de mesa

- O Skip **recusa gravar o `vite.config.ts`** do projeto novo; sem ele o PGlite não carrega. Resolvido carregando o banco local por **import dinâmico do pacote publicado**, e a prévia funciona sem essa configuração.
- No SQL do laboratório, `f2_021_servicos` era criada **antes das tabelas que lê**. Corrigido: tabelas primeiro, funções depois.
