# F2-014 — Laudo imprimível

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.83 · **ref:** `11917e3`
**SPEC:** [F2-03](../04_fase-atual/specs/spec-f2-03-checklist-laudo.md) · **Critério:** CA-F2-03-04 · **Cenários:** S701, S705
**Status:** ◐ em teste humano.

## 1. O que passou a existir

O laudo nasce **na conclusão do checklist** e é um documento, não uma tela de consulta: folha A4 com cabeçalho da Comboio, número e versão, e o resultado em destaque. Rota própria `/laudo/:runId`, com botão **Imprimir / salvar em PDF** que usa a impressão do navegador — o PDF sai sem instalar nada.

**Conteúdo da folha:**

- **Cabeçalho:** marca Comboio, "Laudo de triagem de veículo", nº e versão.
- **Resultado:** APROVADO ou COM NÃO CONFORMIDADE, com a contagem (X conforme, Y não conforme, Z não se aplica, de N itens).
- **Identificação:** placa, motorista, documento, fábrica, unidade, operação, pagador; e os dados da operação — pedido/produto/quantidade na carga, nota fiscal/remetente/destinatário na descarga, mais peso, transportadora e lacre.
- **Decisão da fábrica**, quando houve não conformidade: recusado ou liberado, o motivo e quem decidiu, com a data.
- **Itens conferidos:** os 42 (ou mais) itens em blocos, com resultado e observação; a linha não conforme vem destacada em vermelho; item da própria fábrica marcado como "da fábrica".
- **Fotos:** as que existem, em miniatura, com o nome do item.
- **Rodapé:** início e conclusão da execução, responsável pela conferência, quem emitiu o laudo e quando, linha de assinatura e o aviso de que **laudo emitido não é editado**.

## 2. As regras

- **Laudo não se edita.** Corrigir exige reabrir a execução (só administração, com motivo) e concluir de novo: o banco cria a **versão seguinte** e marca a anterior como substituída (`superseded_by`). Nenhuma versão é apagada.
- **Emissão idempotente.** Reemitir sem mudança devolve o mesmo laudo, não cria versão nova.
- **Quem vê:** logística, administração e a **fábrica dona** — a mesma função `sees_triage` da RLS. A fábrica de outra unidade recebe "laudo não encontrado", e não enxerga nem o registro do laudo nem as respostas.
- **A foto sai sempre na impressão.** A imagem é baixada e embutida na página antes do print; imagem remota pode não sair na folha, e laudo sem a foto do defeito não serve.

## 3. Quatro defeitos meus, achados na própria prova

1. **O menu vazava para a folha.** A impressão escondia classes que não existem neste projeto (`.side`, `.top`, `.botnav`); as reais são `.sidebar`, `.apptop` e `.bbar`. O PDF saía com "Portaria / Pátio / Agenda" e o avatar "LT" em cima do laudo.
2. **O selo do Skip aparecia no rodapé.** É injetado pela plataforma como `div.skip-badge`, fora da casca; passou a ser escondido na impressão.
3. **A foto não saía.** A URL assinada vinha relativa e a imagem respondia 404 (a tela mostrava "foto indisponível"). Corrigi a montagem da URL e depois **embuti a foto em base64**, que é o que garante a imagem no papel.
4. **21 caixas "foto" vazias.** A seção de fotos listava um quadrinho para cada item que **exige** foto, mesmo sem arquivo — a folha enchia de retângulos vazios. Agora entra só a foto que existe.

Também corrigi o shell: `/laudo` não estava na lista de rotas permitidas por perfil, e o sistema **expulsava** para a portaria.

## 4. Provas

### No banco, com JWT real — 17 verificações

| Prova | Resultado |
| --- | --- |
| Laudo não é emitido com checklist aberto | barrado |
| Conclusão do checklist **emite** o laudo (versão 1) | ok |
| Laudo traz placa, motorista, fábrica, unidade | ok |
| Traz os dados da descarga (NF, peso, lacre) | ok |
| Traz os 42 itens, todos com resposta | ok |
| Item reprovado com nota e foto | ok |
| Traz responsável, início e conclusão | ok |
| Traz versão e quem emitiu | ok |
| Reemitir sem mudança devolve o mesmo laudo | ok |
| Fábrica dona lê o laudo | ok |
| Anônimo não lê | negado (401) |
| Laudo inexistente não vaza | negado |
| Logística não reabre (só administração) | negado |
| **S705:** fábrica da CMOC não abre o laudo da Vale | negado |
| **S705:** não vê o registro do laudo da Vale | lista vazia |
| **S705:** não vê as respostas da Vale | lista vazia |

### Na tela publicada

Laudo real impresso pelo navegador: **4 páginas**, A4, sem menu, sem avatar, sem selo da plataforma; **a foto sai na página 3**; o documento termina no aviso de que laudo emitido não é editado. Exemplo em `artifacts/laudo-exemplo-f2-014.pdf` (dados de teste).

## 5. O que ficou fora

- **Envio automático do laudo** ao motorista ou à fábrica — a SPEC põe isso na fase 4.
- **Assinatura digital** do laudo (hoje é conferência humana, com linha de assinatura).
- O tamanho da folha depende do driver de impressão: o CSS pede A4, mas o navegador do usuário pode estar em outro papel — a caixa de impressão mostra.

## 6. Migrations

`f2_014_laudo_imprimivel` — `emitir_laudo`, `laudo_do_run`, a conclusão do checklist passando a emitir, e `checklist_reabrir` derrubando a vigência.
`f2_014_laudo_traz_exigencia_de_foto` — o laudo passou a informar `requires_photo` por item (para a folha separar "tem foto" de "pedia foto").
