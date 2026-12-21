# F2-004 — Cards e barra de ações (L4)

**Data:** 21/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.119 · **ref:** `519f841`
**SPEC:** [F2-01](../04_fase-atual/specs/spec-f2-01-layout-usabilidade.md) · **Critério:** CA-F2-01-03 · **Cenário:** S504
**Status:** ☑ concluída com prova medida.

## 1. O que estava pendente

A F2-004 ficou em `◐` desde 15/12 com a nota "a conferência final dos cards/barra de ações nas telas novas fica pendente". As telas da fase 2 nasceram depois (F2-008 em diante), e a conferência nunca foi feita nelas.

## 2. O que a medição encontrou

Medido no DOM da tela publicada (`getBoundingClientRect`), não por leitura de código:

| Regra | Contrato (L4/L2/L3) | O que estava na tela |
| --- | --- | --- |
| Alvo de toque | 44 px ou mais | **40 px** em `.need-r`, `.acts-i`, `.card-head` e `.arow` (42 px na agenda) |
| Barra de ações separada | ação principal destacada, risco à parte | **Cancelar** lado a lado com o próximo passo, mesmo peso visual |
| Ação de risco | menu "mais ações" + confirmação | Cancelar a um clique, sem menu |
| Placa em destaque (L3) | componente único de placa | linha da triagem com `mono` de **12 px** |
| Texto base (L2) | 16 px no celular | linha da fila em **13,5 px** no computador e no celular |

## 3. Correção aplicada

1. **Alvo de toque** — `.need-r .btn`, `.acts-i .btn`, `.card-head .btn` e `.arow .btn` passaram a 44 px (`min-height` junto, para nenhum conteúdo reduzir). No celular, a barra da linha trabalha em duas colunas de 46 px.
2. **Barra de ações própria** — classe `.acoes-linha`: faixa separada do conteúdo, `gap: 8px`, alinhada à direita no computador e com borda superior no celular. A linha de trabalho (`.li-triagem`) virou grade de duas colunas, então o texto não é espremido pelo botão.
3. **Risco fora da barra** — o **Cancelar** saiu da linha e vive em **"Mais ações"** (`.btn-more`, 44×44, ícone de reticências, título acessível "Mais ações"). A gaveta mostra "Cancelar triagem — pede o motivo, que fica no histórico. Nada é apagado." e leva à tela de motivo, que **recusa sem texto**.
4. **Placa em destaque (L3)** — a linha da triagem passou a usar o componente único `Placa` do design system, no lugar de `mono` de 12 px.
5. **Tipografia (L2)** — linha de trabalho em 14/13,5 px no computador e 16/15 px no celular.

## 4. Prova (S504)

| Prova | Resultado |
| --- | --- |
| Botões de ação em 1440 px | 44 px, sem nenhum abaixo de 44 |
| Botões de ação em 390 px | 44–46 px |
| Portaria em 390 px | **todos** os botões em 44 px (antes 40) |
| "Mais ações" abre | gaveta com "Cancelar triagem" (68 px de linha) |
| Cancelar sem motivo | recusa: "Escreva o motivo do cancelamento.", gaveta aberta, 13 triagens intactas |
| Sobreposição na barra | nenhuma, em 1440, 1280 e 390 px |
| Rolagem horizontal | nenhuma nas três larguras |

## 5. O que ficou de fora, de propósito

- **Reabrir**: a ação existe no fluxo de previsões (`MaisAcoesSheet`, em `/agenda`), não na triagem — a triagem não tem estado de reabertura, porque cancelada não volta (F2-009). O teste do "Reabrir" da SPEC é o da agenda e continua coberto pela gaveta de mais ações.
- **`gmail.com.br`**: nada a ver com esta task; registre-se apenas que a regra de conta continua valendo.

## 6. Pendência desta task

A linha da F2-004 em `04_fase-atual/fase.md` ainda diz `◐ 15/12/2026`. A atualização para `☑` entra no mesmo commit do fechamento da F2-005, para não abrir dois commits de documento para o mesmo ciclo.
