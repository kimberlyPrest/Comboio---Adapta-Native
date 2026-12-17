# F2-018 — Telão da sala de espera

**Data:** 17/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/telao · **Versão:** v0.0.93 · **ref:** `49b4e0e`
**SPEC:** [F2-04](../04_fase-atual/specs/spec-f2-04-portal-chamada-telao.md) · **Cenários:** S805, S808
**Status:** ◐ em teste humano.

## 1. As duas respostas que destravaram

O Jean respondeu **"sim, tem monitor"** (17/12), e logo depois, sobre o conteúdo: **"a informação no monitor tem que ser completa, placa e nome do motorista"**.

As duas perguntas da SPEC-F2-04 estão fechadas:

| Pergunta | Resposta |
| --- | --- |
| Existe TV/monitor na sala de espera? | **Sim** |
| Pode aparecer o nome do motorista? | **Sim, junto com a placa** |

## 2. O que a tela faz

- **Modo quiosque:** o perfil `display` abre a casca sem menu, sem topo e sem barra de baixo. Numa TV, a casca de um sistema de gestão era ruído.
- **Quem foi chamado e para onde:** a **placa** em corpo grande e, logo abaixo, o **nome do motorista**; a operação (**CARREGAR** / **DESCARREGAR**), a doca quando informada, a unidade e a hora da chamada.
- **A primeira chamada vem destacada** — é a que o motorista procura primeiro.
- **Relógio no topo** e **rodapé com a hora da última atualização**: ninguém confia numa lista velha sem saber de quando ela é.
- **O que fica fora:** telefone, empresa, pagador e nota fiscal — isso é do aviso, não da parede. O nome serve para o motorista se reconhecer na tela, e para nada além disso.
- **Atualiza a cada 15 s**. O Realtime da fase 4 troca isso por push.

### De onde vem o nome

`telao_chamadas` resolve o nome em duas camadas: primeiro o **cadastro** do motorista (quando a visita está vinculada a um `driver_id`), senão o **nome provisório** anotado pela portaria no check-in. Motorista sem cadastro também aparece — o telão não pode ficar mudo para quem entrou como provisório.

Provado nos dois caminhos: `POR2N31 · Motorista Portal 2` (provisório) e `NOM3A45 · Motorista A (fixture)` (cadastro).

## 3. S805 — a rede caiu

Regra da SPEC: *"nunca uma lista vazia falsa"*.

Provado na tela publicada, derrubando o `fetch` do navegador:

| Estado | O que aparece |
| --- | --- |
| Rede ok | lista + `● Atualizado às 08:55` (ponto verde) |
| Rede caiu | **a mesma lista** + `● Sem conexão — a lista acima é de 08:55. Tentando de novo…` (ponto âmbar) |
| Rede voltou | volta ao estado normal, sem intervenção |

A tela nunca apaga o que já sabia. Quem está sentado no pátio continua vendo a sua placa e o seu nome.

## 4. O selo da plataforma

O rodapé "Criado com o Skip" aparecia na TV — inaceitável numa tela que o cliente mostra a motoristas. Ele é injetado pela plataforma **direto no `<body>`, como irmão do app**: nada de dentro da casca o alcança. Resolvido marcando `body.telao-ativo` enquanto o telão está aberto, com a regra no CSS.

## 5. Dois erros meus, os dois de CSS

1. **O CSS do telão perdia para o global.** `telao.css` e `comboio.css` entram no **mesmo pacote compilado** e a ordem entre eles não é garantida. Regra solta como `.tv-wrap` era sobrescrita e a placa saía em 16 px — a tela parecia "sem estilo". Corrigido escopando tudo sob `body.telao-ativo`, que ganha em especificidade.
2. **Editei o arquivo errado.** Ajustei o CSS no workspace local em vez do projeto do Skip, publiquei e o defeito continuou. Só apareceu ao conferir o bundle publicado: a regra não estava lá.

**Lição de verificação:** "publiquei" não é "está no ar". A conferência final tem de ser no **CSS/JS publicado** (baixar o `assets/index-*.css` e procurar a regra) — a tela pode estar sendo servida de cache do navegador, e aí ela mente nos dois sentidos: mostra defeito que já foi corrigido e esconde o que não foi.

## 6. Como usar na TV

1. Abrir o navegador do computador ligado à TV em **/telao**.
2. Entrar com a conta de telão (`telao.teste@comboio.teste` no ambiente de teste).
3. F11 para tela cheia. Deixar a máquina sem suspensão de tela.

**Pendência de produção:** criar a conta definitiva de telão (perfil `display`) com senha própria, e decidir se a TV fica ligada num aparelho dedicado ou num computador existente.

## 7. Provas

| Prova | Resultado |
| --- | --- |
| Perfil `display` cai em `/telao` | ok |
| Casca sem menu, topo e barra de baixo | ok (`temMenu: false`) |
| Placa legível de longe | ~77 px no monitor de teste |
| **Nome do motorista ao lado da placa** | ok nos dois caminhos (cadastro e provisório) |
| Nome vem do cadastro quando existe | ok (`Motorista A (fixture)`) |
| Nome vem do provisório quando não há cadastro | ok (`Motorista Portal 2`) |
| Selo "Criado com o Skip" | escondido (`display: none`) |
| Rede cai → lista continua, rodapé avisa | ok |
| Rede volta → estado normal | ok |
| Telão continua sem telefone, empresa e pagador | ok (F2-015) |

## 8. Migration

`f2_018_telao_nome_motorista` — `telao_chamadas` passa a devolver `motorista` (cadastro → provisório).
