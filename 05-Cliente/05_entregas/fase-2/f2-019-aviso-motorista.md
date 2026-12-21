# F2-019 — Aviso manual ao motorista por WhatsApp

**Data:** 21/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.127 · **ref:** `ab0047b`
**SPEC:** [F2-04](../04_fase-atual/specs/spec-f2-04-portal-chamada-telao.md) · **Critério:** CA-F2-04-04 · **Cenário:** S806
**Status:** ◐ entregue, aguardando o teste do Jean.

## 1. A decisão que fechou a dúvida

Perguntei se nesta fase o envio era manual e o Jean respondeu:

> "o perador que clica em enviar, por enquanto"

Então **o sistema não dispara nada**. Ele monta a mensagem, abre o WhatsApp do próprio celular do operador com o texto pronto, e o operador aperta enviar. Disparo automático fica para quando houver WhatsApp Business API — que tem custo mensal e aprovação da Meta.

## 2. O que passou a existir

Na fila de carga e na de descarga, ao lado de **Iniciar operação do 1º**, existe **Avisar motorista**. O botão abre uma gaveta com:

- **a mensagem pronta**, editável antes do envio;
- **o número do motorista** visível;
- **Enviar pelo WhatsApp** e **Ligar**;
- o aviso de que **quem envia é o operador**, e que o registro prova que o aviso foi **aberto** — nunca que foi entregue ou lido.

O texto segue a regra do Jean de 16/12 ("as informações concretas tudo com a logística"): motorista recebe só o essencial.

```
Olá, Carlos Motorista. O veículo placa LIB4H18 foi chamado para carregar
em CMOC (teste) / Mina Boa Vista.
Local: Portaria.
Por favor, siga para a operação. A logística da Comboio acompanha.
```

Sem pagador, sem nota de item, sem motivo interno.

## 3. Onde o aviso fica registrado

Em **`triage_notices`** (tabela nova), não em `triage_events`: avisar não é mudança de estado da triagem, e gravar em `triage_events` seria mentir que o estado mudou. A tabela guarda **quem** avisou, **para qual número**, **por qual canal** e **o texto exato** que saiu — o que permite responder depois "o que foi dito a este motorista".

## 4. Provas

### Banco (com identidade real de cada perfil)

| Prova | Resultado |
| --- | --- |
| Logística monta o aviso de veículo chamado | ok — placa, motorista, telefone, destino e texto corretos |
| Veículo ainda não chamado (status `pronto`) | **negado** — "o veículo ainda não foi chamado — avise depois da chamada" |
| **Caixa** tenta avisar | **negado** — "somente a logística ou a administração avisam o motorista" |
| Registro grava o aviso | ok — `created_by` = usuário da logística, telefone e texto gravados |
| Cobertura de telefone | **6 de 6 motoristas** com telefone cadastrado |

### Tela (prévia e produção)

| Prova | Resultado |
| --- | --- |
| Botão nas duas filas | "Avisar motorista" em carga e descarga, ao lado de "Iniciar operação do 1º" |
| Botões em 44 px (1440) e 46 px (celular) | ok, nenhum abaixo |
| Gaveta abre com o texto montado | ok — texto com placa, empresa, unidade e destino |
| **Clique em "Enviar pelo WhatsApp"** | **gravou no banco**: NOM3A45, canal `whatsapp`, telefone 6492222222, autor = logística, 18:41 |
| Registro de teste apagado depois da prova | ok |

## 5. Um defeito meu, corrigido

A gaveta nova nasceu com botão de **40 px**: a regra de 44 px só cobria as barras de ação do painel (`.need-r`, `.acts-i`, `.arow`, `.card-head`), não `.btn` solto dentro de gaveta. Corrigido com `min-height` em `.cb-app .btn` (44 px, 46 no celular) — agora **nenhum botão do sistema fica abaixo de 44 px**, em nenhuma tela.

## 6. Pendências

- **O teste do Jean**: abrir a fila, clicar em Avisar motorista e conferir se o WhatsApp abre com o texto certo no celular dele.
- **A F2-019 continua `◐`** até esse aceite.
- **Telefone dos motoristas**: hoje 6 de 6 têm, mas são dados de teste. No uso real, motorista sem telefone **bloqueia o envio** com o motivo na tela — o cadastro precisa estar completo.
