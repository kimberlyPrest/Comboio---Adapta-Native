# F2-012 — Checklist digital: marcação item a item, com foto

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.73 · **ref:** `89a03e9`
**SPEC:** [F2-03](../04_fase-atual/specs/spec-f2-03-checklist-laudo.md) · **Critério:** CA-F2-03-02 · **Cenários:** S701, S702, S705
**Status:** ◐ em teste humano.

## 1. O que passou a existir

O Jean perguntou, olhando a tela de modelos: *"e opção de check list digital, marcar as opções?"*. Até a F2-011 existia só o **modelo** — o que conferir. A F2-012 entrega a **execução**: a logística abre o checklist de um veículo e marca, item por item, no celular.

Cada item tem três respostas e a tela mostra o progresso:

| Botão | Quando usar |
| --- | --- |
| **OK** | está conforme |
| **Não conforme** | registra o problema e **exige a nota** do que foi visto |
| **Não se aplica** | o item não vale para este veículo |

O botão é grande (44 px de altura) para acertar de luva, com uma mão.

## 2. As travas estão no banco, não na tela

A tela desenha; o banco cobra. Na **conclusão**, a função `checklist_concluir` exige:

1. **todo item do modelo respondido** — "faltam N item(ns) sem resposta";
2. **nota em toda não conformidade** — e diz quais itens estão sem;
3. **foto onde o modelo pede** — e diz quais itens estão sem.

E o resultado decide o destino da triagem, usando a máquina da F2-009:

- **Tudo OK ou não se aplica** → resultado `aprovado`, triagem vai para **pronto**.
- **Alguma não conformidade** → resultado `nao_conforme`, triagem **fica em em_triagem** aguardando a decisão da fábrica — que é a F2-013.

## 3. A foto

- Vai para o bucket **privado** `triagem`, no caminho `triagem/{triage_id}/{run_id}/{item}.jpg`.
- **Comprime no celular antes de subir** (1600 px, JPEG 0,8) — foto de celular moderno tem 4–8 MB e não pode subir assim.
- O campo abre **direto a câmera** no celular (`capture="environment"`).
- **Só quem enxerga a triagem vê a foto**: a política do Storage usa a mesma função `sees_triage` da RLS. A fábrica A não abre foto da fábrica B.
- Leitura por URL assinada de 10 minutos — nada de link público.

## 4. Três defeitos meus, achados ao testar

### 4.1 — A gaveta abria vazia

**Sintoma:** o botão "Checklist" na fila não fazia nada. A gaveta abria e ficava em branco.

**Causa:** no `onClick` eu passava `aoFechar={fechar}`, mas o componente da linha não desestruturava `fechar` do contexto — era `undefined`. O React quebrava ao montar o componente e a gaveta renderizava sem conteúdo.

**Por que não apareceu antes:** o build passa, porque TypeScript não vê o escopo do hook. E o erro de renderização é engolido pelo anteparo da F2-001.

**Correção:** `fechar` incluído no `useShell()` da linha (v0.0.73).

### 4.2 — Reabrir o checklist quebrava quando a triagem já estava em triagem

**Sintoma:** ao abrir o checklist de uma triagem que já tinha execução concluída com não conformidade, o banco recusava: *"a triagem já está em em_triagem"*.

**Causa:** `checklist_iniciar` criava a execução nova e sempre chamava a transição para `em_triagem`, mesmo quando a triagem já estava lá — e a máquina da F2-009 recusa transição para o mesmo estado.

**Correção:** a transição só acontece quando o estado é `cadastrado`. Migration `f2_012_iniciar_idempotente`.

### 4.3 — Meu próprio roteiro de teste enganava

Levei tempo achando que a gaveta não abria porque lia a página **antes dela montar**, e porque pegava o primeiro botão "Checklist" da página em vez do certo. Registrado: conferir o estado depois do tempo de montagem, não no mesmo instante do clique.

## 5. Provas

### No banco, com JWT real

| Prova | Resultado |
| --- | --- |
| Iniciar checklist cria a execução e move a triagem para `em_triagem` | ok |
| Reabrir devolve a **mesma** execução (idempotente) | ok |
| **Concluir sem responder tudo** | barrado: "faltam 42 itens sem resposta" |
| Responder não conforme **sem nota** grava, mas **concluir cobra a nota** | ok |
| Caixa não responde checklist | negado |
| Item de outro modelo é recusado | negado |
| Anônimo não inicia | negado (401) |
| **Sobe a foto** no bucket privado | ok (200) |
| Todos respondidos → `aprovado` → triagem vai para **pronto** | ok |
| Reenvio da conclusão é idempotente | ok |
| **Não conformidade** → `nao_conforme` → triagem **fica em `em_triagem`** | ok |
| **S705** fábrica dona lê a foto e as respostas | ok |

**Total: 14 verificações de banco e storage**, mais o fluxo na tela.

### Na tela publicada

Abri o checklist de um veículo em triagem: **0 de 42**, marquei o item 1 como OK (**1 de 42 · 2%**), mudei para **Não conforme** e a tela passou a exigir a nota — "A não conformidade precisa da nota explicando o que você viu."

## 6. O que ficou fora

- **A decisão da fábrica sobre a não conformidade** (liberar assim mesmo ou recusar) — **F2-013**. Hoje a triagem fica parada em `em_triagem` esperando.
- **O laudo imprimível** — F2-014.
- **Validar no servidor que o arquivo da foto existe**: hoje o banco confere que o *caminho* foi informado, não que o arquivo está no Storage. Na tela a foto sobe antes de gravar o caminho, então o caminho nunca aponta para o vazio. Fica registrado como endurecimento para a F2-024 (segurança).
- **Retenção das fotos** — a SPEC pede 12 meses até o cliente definir, e o expurgo automático não existe ainda.

## 7. Migration

`f2_012_checklist_execucao` — bucket privado `triagem` + políticas de Storage, e as funções `checklist_iniciar`, `checklist_responder`, `checklist_concluir`, `checklist_reabrir`.
`f2_012_iniciar_idempotente` — correção do defeito 4.2.
