# F2-019 — Aviso manual ao motorista por WhatsApp (por motorista, na linha da fila)

**Data:** 21/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.130 · **ref:** `d8f3dbe`
**SPEC:** [F2-04](../04_fase-atual/specs/spec-f2-04-portal-chamada-telao.md) · **Critério:** CA-F2-04-04 · **Cenário:** S806
**Status:** ◐ entregue, aguardando o teste do Jean.

## 1. As duas decisões do Jean

> "o perador que clica em enviar, por enquanto"

> "o avisar tem que ser por motorista."

A primeira fechou o desenho de envio: **o sistema não dispara**. Monta a mensagem e abre o WhatsApp do celular do operador. A segunda corrigiu o meu recorte: a primeira versão tinha **um** botão por fila, ao lado de "Iniciar operação do 1º", e ele só servia ao primeiro colocado. Errado: cada motorista na fila precisa do dele.

## 2. O que existe agora

Em **cada linha** das duas filas, ao lado do nome do motorista, um botão **Avisar** (ícone de mensagem). Ele abre a gaveta do **motorista daquela linha**, com:

- a mensagem pronta e editável;
- o número do motorista;
- **Enviar pelo WhatsApp** e **Ligar**;
- o aviso de que quem envia é o operador.

O botão "**Iniciar operação do 1º**" continua separado, no rodapé do card, e continua agindo no primeiro — as duas ações não se misturam.

O texto é curto e sem detalhe interno (sem pagador, sem nota de item, sem motivo):

```
Olá, Carlos Motorista. O veículo placa LIB4H18 foi chamado para carregar
em CMOC (teste) / Mina Boa Vista.
Local: Portaria.
Por favor, siga para a operação. A logística da Comboio acompanha.
```

## 3. Onde fica o registro

`triage_notices` (tabela nova, migration `20261221000001`): quem avisou, para qual número, por qual canal, o texto exato e a hora. **Não** em `triage_events`, que guarda transição de estado — avisar não muda estado. O registro prova que o aviso foi **aberto**; a tela não afirma entrega nem leitura.

## 4. Provas

### Interface isolada (jsdom, sem rede, sem credenciais, sem envio, sem escrita no banco) — 4 provas verdes

| # | Prova |
| --- | --- |
| 1 | Carga e descarga: **um aviso por linha**, ordem de chamada preservada |
| 2 | O aviso aponta o motorista **da linha clicada** — 2ª da carga, 2ª da descarga e volta à 1ª — com nome e placa corretos (não o primeiro da fila) |
| 3 | Não existe aviso geral nem para quem não foi chamado; abrir a gaveta **não envia e não muda estado** |
| 4 | "Iniciar operação do 1º" continua agindo no primeiro das duas filas |

Scripts e arquivos em `tmp/f2-019/` (`prova.cjs`, `entrada.tsx`, `stubs.tsx`, `preparar.py`).

### Banco (com identidade real de cada perfil)

| Prova | Resultado |
| --- | --- |
| Logística monta o aviso de veículo chamado | ok — placa, motorista, telefone, destino e texto |
| Veículo ainda **não chamado** | **negado** — "avise depois da chamada" |
| **Caixa** tenta avisar | **negado** — só logística e administração |
| Registro grava | ok — autor, número e texto |
| Cobertura de telefone | 6 de 6 motoristas (dados de teste) |

### Produção (v0.0.130)

| Prova | Resultado |
| --- | --- |
| Avisos por linha | 4 linhas → **4 botões**, um em cada |
| Nome em cada botão | Motorista A / Carlos Motorista / Motorista Liberado / Motorista Vale — todos certos |
| Clique na **2ª linha** da carga (LIB4H18) | gaveta do **Carlos Motorista**, LIB4H18, telefone dele |
| Altura do botão | 44 px no computador, 46 px no celular; nada cortado, sem rolagem lateral |
| "Iniciar operação do 1º" | segue no rodapé, um por fila |

## 5. Defeitos meus, corrigidos no caminho

1. **Um aviso por fila** em vez de por motorista — o erro que o Jean apontou.
2. O patch do Skip desalinhou a indentação do bloco e deixou a barra antiga no lugar; corrigido e conferido lendo o arquivo inteiro depois de gravar.
3. Meus primeiros testes de interface davam falso negativo (comparavam o texto do `aria-label` inteiro com o nome, e no jsdom o clique precisa de `bubbles: true`). Corrigi o **teste**, não o componente.

## 6. Pendências

- **O teste do Jean**: abrir a fila, tocar em Avisar na linha de um motorista que **não** seja o primeiro, e conferir que o WhatsApp abre com o nome e a placa dele.
- **F2-019 continua `◐`** até esse aceite.
- **Motorista sem telefone** bloqueia o envio com o motivo na tela.
