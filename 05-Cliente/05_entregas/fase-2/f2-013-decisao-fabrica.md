# F2-013 — Não conformidade e decisão da fábrica, com aviso por WhatsApp/telefone

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.75 · **ref:** `ba4ae85`
**SPEC:** [F2-03](../04_fase-atual/specs/spec-f2-03-checklist-laudo.md) · **Critério:** CA-F2-03-03 · **Cenários:** S703, S704
**Status:** ◐ em teste humano.

## 1. A decisão do Jean que definiu a task

Duas mensagens em 16/12/2026:

> "a fabrica recusa e coloca o motivo, caia a notificação via whatapp/ telefone"

> "os dois, mas as informações concretas tudo com a logistica."

Traduzido para o sistema:

- a fábrica **decide** sobre a não conformidade — recusar ou liberar —, sempre **com motivo** e com o **nome de quem decidiu**;
- o **aviso sai para dois destinatários**: a logística da Comboio e o motorista;
- mas o **conteúdo é diferente por destinatário**: a logística recebe o quadro completo (é ela que opera); o motorista recebe só o que precisa saber e fazer.

## 2. O que passou a existir

### A decisão

| Decisão | Motivo | Triagem vai para | Efeito |
| --- | --- | --- | --- |
| **Recusar** | obrigatório (≥3 letras) | `cancelado` | o veículo não segue para a operação |
| **Liberar assim mesmo** | obrigatório (≥3 letras) | `pronto` | o veículo segue, com o motivo registrado |

Nada é apagado: a decisão fica em `factory_decisions` com motivo, quem decidiu e quem registrou; o evento da triagem grava `fábrica recusou: <motivo> — decidido por <nome>`.

A logística registra em nome da fábrica porque **o portal da fábrica ainda não existe** (F2-015). Quem decide no sistema é logística, administração ou fábrica — o papel é conferido **antes** da busca, para quem não pode decidir não descobrir nem se a triagem existe.

### O aviso

Não há WhatsApp Business API conectada. O sistema **não dispara sozinho**: monta o texto e o link, e o operador envia num toque.

- **Para a logística e a fábrica** — quadro completo: empresa/unidade, placa, motorista, operação, pagador, itens reprovados com a nota de cada um, contato da fábrica e o desfecho. Botão **Enviar à fábrica** (`wa.me`) e **Ligar para a fábrica** (`tel:`).
- **Para o motorista** — texto curto e sem detalhe interno: placa, o que não pode fazer, e que a logística vai tratar com ele. Botão **Enviar ao motorista** e **Ligar para o motorista**. Quando o motorista é o provisório da visita, o telefone vem do contato anotado no check-in.

O fecho do texto segue a decisão: `AGUARDANDO`, `FÁBRICA RECUSOU — …` ou `FÁBRICA LIBEROU — …`.

## 3. Telefone cadastrado é pré-requisito

`company_units` ganhou `phone` e `contact_name`. **CMOC (teste) e Vale estavam sem telefone** — sem isso o aviso não teria para onde ir. O cadastro da unidade precisa do WhatsApp da fábrica antes do uso real.

## 4. Quatro defeitos meus, achados pela prova

1. **`aviso_nao_conformidade` quebrava com 42703**: usei `visits.provisional_name` de memória; a coluna real é `provisional_driver_name`. **Nenhum aviso era montado.** Corrigido.
2. **Idempotência checava na ordem errada**: a função conferia o estado da triagem antes de ver se já havia decisão, então reenviar a mesma decisão numa triagem já cancelada respondia "a triagem está em cancelado". Agora a decisão existente é devolvida (`idempotent: true`), e pedir decisão **diferente** é recusado com a mensagem certa.
3. **O aviso dizia "aguardando a decisão" depois de decidida.** Achado na tela: o texto para a logística continuava terminando em espera. Corrigido para refletir o desfecho.
4. **Meu roteiro de teste mentiu**: preenchi os campos por `value` direto no DOM e o React não recebeu — o sistema respondeu "Escreva o motivo da decisão" e eu quase registrei como defeito. Com digitação real funcionou. Registrado: em formulário React, digitar, não atribuir `value`.

## 5. Provas

### No banco, com JWT real — 23 verificações

| Prova | Resultado |
| --- | --- |
| Aviso monta com o quadro completo | ok |
| Logística recebe item reprovado, nota, pagador, operação e contato da fábrica | ok |
| **Motorista NÃO recebe detalhe interno** (sem pagador, sem nota de item) | ok |
| Motorista recebe o essencial (placa e "NÃO está liberado") | ok |
| Motorista tem telefone vindo do contato provisório | ok |
| Fábrica com telefone da unidade | ok |
| Caixa não decide | negado |
| Motivo curto | negado |
| Decisão inválida | negado |
| Anônimo | negado (401) |
| **Recusa** → decisão gravada → triagem `cancelado` | ok |
| Evento guarda motivo e quem decidiu | ok |
| **Reenvio da mesma decisão** → `idempotent: true`, uma linha, um evento | ok |
| **Decisão diferente** numa execução já decidida | recusada |
| **Liberação** → triagem `pronto` | ok |
| Evento guarda o motivo da liberação | ok |
| **Checklist aprovado não aceita decisão** | negado |
| Aviso depois da decisão diz o desfecho, não a espera | ok |

### Na tela publicada

- **Recusa:** TEL3G17, dois itens reprovados → decisão de recusa com motivo e "Alberto Salum" → triagem cancelada → aviso com o quadro completo para a logística e o texto curto para o motorista.
- **Liberação:** LIB4H18, um item reprovado → liberação com motivo e "Marcelo Laboissière" → triagem `pronto` → aviso dizendo que o veículo foi **liberado** e pode seguir.

## 6. O que ficou fora

- **Disparo automático** de WhatsApp: exige WhatsApp Business API (número verificado, custo por conversa, autorização). Hoje é o operador que toca em enviar.
- **Portal da fábrica** (F2-015): a fábrica decidir sozinha, com login dela.
- O laudo imprimível (F2-014).

## 7. Migrations

`f2_013_decisao_fabrica` — `company_units.phone`/`contact_name`, enum `factory_decision_kind`, tabela `factory_decisions` (uma por execução), `decidir_nao_conformidade`, `aviso_nao_conformidade`, RLS.
`f2_013_corrige_aviso_e_idempotencia` — defeitos 1 e 2.
`f2_013_aviso_reflete_decisao` — defeito 3.
