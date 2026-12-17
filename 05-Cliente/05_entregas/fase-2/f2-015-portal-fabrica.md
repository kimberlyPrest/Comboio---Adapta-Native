# F2-015 — Portal da fábrica, chamada e filas

**Data:** 17/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/fabrica · **Versão:** v0.0.87 · **ref:** `d241484`
**SPEC:** [F2-04](../04_fase-atual/specs/spec-f2-04-portal-chamada-telao.md) · **Critério:** CA-F2-04-01 · **Cenários:** S801, S803, S807
**Status:** ◐ em teste humano.

## 1. O que passou a existir

**A fábrica entra sozinha.** A rota `/fabrica` é a entrada do perfil `factory` e mostra os veículos **das unidades dela** em quatro etapas:

| Etapa | O que significa para a fábrica |
| --- | --- |
| **Em triagem** | a logística está conferindo — nada a fazer |
| **Prontos para chamar** | conferência aprovada; é aqui que ela age |
| **Chamados (na fila)** | já chamados, com hora da chamada |
| **Em operação** | carregando ou descarregando agora |

Cada linha traz placa, operação (carga/descarga), motorista, unidade, pedido ou nota fiscal, o número de não conformidades, e a decisão da fábrica quando houve (`liberado` / `recusado`). O **laudo** abre em um toque.

**A chamada é da fábrica.** O botão pergunta a **doca/local** (opcional) e leva a triagem de `pronto` para `chamado_carga`/`chamado_descarga`, gravando `called_at`, `called_by` e o destino.

## 2. A mudança que a SPEC obrigou na máquina de estados

A F2-009 havia fechado `transition_triage` para logística e administração. A SPEC-F2-04 diz que **quem chama é a fábrica**. A saída foi uma **exceção estreita e explícita**, não um afrouxamento geral:

- **logística e administração** movem qualquer passo, como antes;
- **a fábrica** move **apenas** `pronto → chamado_carga` / `chamado_descarga`, e **apenas** numa triagem de unidade da qual ela é membro com papel **`caller`**;
- todo o resto da máquina continua igual: ordem, idempotência, motivo do cancelamento, evento na mesma transação.

**S807 provado:** com o vínculo em `viewer`, a chamada é recusada com *"seu acesso nesta unidade é só de leitura — quem chama é o perfil de chamada"*, e a leitura continua funcionando normalmente.

**Chamada em nome da fábrica:** a logística pode chamar por ela, mas **com motivo obrigatório**, e o evento registra `logística chamou em nome da fábrica: <motivo>`. Quem chama pela própria fábrica não informa motivo — e se informar, é recusado.

## 3. As filas

**Derivadas, sem tabela.** Triagens em `chamado_*` ordenadas por `called_at`, uma fila por operação. Ficam na tela da triagem com posição, destino e tempo de espera, e o botão **Iniciar operação** leva o veículo para `em_operacao`.

**Correção feita depois de ver a tela:** o veículo em operação aparecia como **1º da fila de espera**, o que confundia o operador — a SPEC diz que ele sai do telão. Agora ele sai da ordem de espera e aparece em bloco próprio, "Em operação agora", porque a logística precisa saber quem está carregando.

## 4. O telão (base da F2-018)

`telao_chamadas` entrega **só**: placa, operação, destino, unidade e hora da chamada. **Nada de dado pessoal do motorista** — a SPEC deixa o primeiro nome para resposta do cliente (pergunta 2), e sem resposta vale a regra conservadora: só a placa.

## 5. Provas — 22 verificações com JWT real

| Prova | Resultado |
| --- | --- |
| Fábrica abre o portal e vê os veículos da unidade | ok (10 itens) |
| Portal traz laudo e contagem de não conformidades | ok |
| Portal **não** expõe telefone do motorista | ok |
| Caixa não abre o portal | negado |
| Anônimo não abre o portal | negado (401) |
| Fábrica chama veículo pronto | ok → `chamado_carga` |
| Hora da chamada e destino gravados | ok ("Doca 3") |
| Chamada duplicada | `idempotent: true` |
| Logística sem motivo não chama (é em nome da fábrica) | negado |
| Fábrica não informa motivo | negado |
| Caixa não chama | negado |
| Anônimo não chama | negado |
| Logística chama em nome com motivo | ok |
| Evento registra o motivo | ok |
| Fábrica não chama veículo que não está pronto | negado |
| **S807:** `viewer` não chama, mas lê | negado / ok |
| Logística vê as duas filas | ok |
| Chamada entra na fila de carga, ordenada | ok |
| Telão lê as chamadas | ok |
| Telão **não** expõe motorista nem telefone | ok |
| Anônimo não lê o telão | negado |
| `em_operacao` sai da ordem de espera | ok |

### Na tela publicada

Fábrica Teste chamou o **FLK2A12** para a **Doca 2**: os contadores foram de *5 prontos / 2 chamados* para *4 prontos / 3 chamados*, e o veículo entrou em 2º na fila de carga, atrás do POR1M30 (Doca 3). O `Iniciar operação` do POR1M30 tirou ele da espera e o pôs em "Em operação agora".

## 6. Três defeitos meus

1. **A chamada era impossível.** `transition_triage` recusava a fábrica — a F2-009 fechou a função para logística/admin e ninguém tinha notado que a SPEC-F2-04 dá a chamada à fábrica. Só apareceu na prova, com sessão real da fábrica.
2. **`item.unidade` em vez de `item.unit`.** A tela mostrava "Carga · **undefined**" na gaveta e a unidade sumia da lista.
3. **"NF NF-778"** — o rótulo repetia o prefixo que o dado já trazia.

E um erro meu de teste: cliquei no primeiro botão "Iniciar operação" da página, que era o da **linha da triagem**, e concluí por um instante que a fila estava errada. Era o meu seletor. Registrado: na mesma tela há botões com o mesmo texto em blocos diferentes — mirar pela linha, não pelo texto.

## 7. Pendências

- **Pergunta 1 da SPEC (F2-018):** existe TV/monitor na sala de espera, com internet e navegador?
- **Pergunta 2 (telão):** pode aparecer o primeiro nome do motorista ou só a placa? Hoje: **só a placa**.
- **Pergunta 3 resolvida:** a doca é **opcional** na chamada — a fábrica nem sempre sabe a doca na hora.

## 8. Migrations

`f2_015_portal_fila_telao` — colunas de chamada em `triage_services` (`called_at`, `called_by`, `call_destination`, `on_behalf_reason`), funções `chamar_veiculo`, `portal_fabrica`, `filas_chamada` e `telao_chamadas`.
`f2_015_fabrica_pode_chamar` — `transition_triage` com a exceção estreita da fábrica no passo de chamada.
