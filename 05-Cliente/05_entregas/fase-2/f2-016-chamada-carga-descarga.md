# F2-016 — Chamada para carga/descarga

**Data:** 17/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.96 · **ref:** `34107fa`
**SPEC:** [F2-04](../04_fase-atual/specs/spec-f2-04-portal-chamada-telao.md) · **Critério:** CA-F2-04-02 · **Cenários:** S802, S803, S807
**Status:** ◐ em teste humano.

## 1. O que a chamada é

A chamada é da **fábrica**: ela vê o veículo pronto no portal (`/fabrica`) e chama. A logística só chama **no lugar dela**, e nesse caso o banco exige o **motivo**.

A chamada leva a triagem de `pronto` para `chamado_carga` ou `chamado_descarga`, grava `called_at`, `called_by`, o destino (doca/local, **opcional**) e, quando é a logística, o `on_behalf_reason`.

## 2. O defeito que apareceu ao fechar esta task

O botão **Chamar para carga/descarga** da tela da logística chamava `transition_triage` direto — e o banco passou a recusar, porque quem chama é a fábrica. O operador recebia:

> `ao chamar em nome da fábrica, escreva o motivo`

…sem nenhum campo para escrever o motivo. **Botão que sempre falha.**

**Corrigido**: a chamada saiu do fluxo genérico de avanço de estado e ganhou gaveta própria (`ChamarEmNome.tsx`), com:
- **motivo obrigatório** (mínimo 3 letras), com o botão travado enquanto vazio;
- **doca/local opcional**;
- o aviso de que a logística está assumindo a decisão da fábrica, e que isso fica no histórico.

## 3. Provas na tela publicada

| Passo | Resultado |
| --- | --- |
| Clicar em "Chamar para descarga" no VAL8K21 | abre "Chamar VAL8K21 em nome da fábrica · descarga · Unidade Catalão" |
| Botão "Chamar agora" sem motivo | **desabilitado** |
| Motivo escrito | botão habilita |
| Confirmar | gaveta fecha; VAL8K21 entra como **2º na fila de descarga** |
| Telão | VAL8K21 · Motorista Vale aparece com placa e nome |
| Histórico da triagem | `logística chamou em nome da fábrica: Fabrica sem acesso ao sistema hoje` |
| `on_behalf_reason` gravado | sim |

## 4. O que já vinha provado (banco)

- **S802**: fábrica chama veículo `pronto` → estado `chamado_*`, entra no fim da fila, aparece no telão; **chamada duplicada é idempotente**.
- **S803**: fábrica não chama veículo que não está pronto (negado, com o estado atual na mensagem).
- **S807**: vínculo `viewer` não chama — "seu acesso nesta unidade é só de leitura"; a leitura continua funcionando.
- **Caixa e anônimo não chamam.**
- **Quem chama pela própria fábrica não informa motivo** — se informar, é recusado.

## 5. Decisão de desenho

**A doca é opcional.** A fábrica nem sempre sabe a doca na hora da chamada, e travar a chamada por isso atrasaria o pátio. O destino entra quando se sabe; a logística completa depois.

## 6. Pendente

- **A F2-019** (aviso manual ao motorista por WhatsApp) ainda não existe na tela da logística — hoje o aviso existe na decisão de não conformidade (F2-013), não na chamada. É a próxima task da SPEC.
