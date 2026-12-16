# F2-008 — Modelo e abertura da triagem com cadastro operacional

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.61 · **ref:** `b772938`
**SPEC:** [F2-02](../04_fase-atual/specs/spec-f2-02-perfis-fabricas-triagem.md) · **Critério:** CA-F2-02-03 · **Cenários:** S601, S602
**Status:** ◐ — implementado e provado; falta o teste humano do Jean.

## 1. O que a triagem é

A triagem nasce de um veículo que **já está dentro do pátio** e vem para carga ou descarga numa unidade de fábrica. Ela mora colada na visita: uma visita tem no máximo uma triagem.

O que muda por operação, e é cobrado pelo banco:

| Operação | Campos obrigatórios |
| --- | --- |
| Carga | pedido, produto, quantidade |
| Descarga | nota fiscal, remetente, destinatário |

## 2. Banco

| Objeto | Regra |
| --- | --- |
| `triage_services` | uma por visita (`UNIQUE visit_id`); guarda unidade, operação, pagador e o cadastro |
| `triage_events` | imutável: cada mudança de estado vira uma linha, com ator e motivo |
| `triage_status` (enum) | `chegou` → `cadastrado` → `em_triagem` → `pronto` → `chamado_*` → `em_operacao` → `concluido` (ou `cancelado`) |
| `open_triage(...)` | Só logística ou administração. Exige visita `inside`, sem triagem prévia e unidade ativa (S601) |
| `registrar_triagem(...)` | Grava o cadastro e move `chegou` → `cadastrado`. Campos incompletos são barrados pela constraint (S602) |
| `sees_triage(id)` | equipe da casa vê tudo; fábrica vê a própria unidade; motorista vê a própria visita |

## 3. Provas (S601 e S602, sessão real)

### Abertura

| Prova | Resultado |
| --- | --- |
| caixa, fábrica e telão tentam abrir | negado (400) nos três |
| logística abre triagem de visita presente | criada, retorna o id |
| abrir de novo a mesma visita | negado |
| visita inexistente | negado |
| unidade inexistente | negado |

### Cadastro

| Prova | Resultado |
| --- | --- |
| carga sem pedido | bloqueada |
| carga com produto vazio | bloqueada |
| caixa tenta cadastrar | negado |
| carga completa | cadastrada, estado vira `cadastrado` |
| pedido gravado no registro | conferido |

### Eventos e leitura

| Prova | Resultado |
| --- | --- |
| 2 eventos na abertura + cadastro | abertura `chegou`, depois `cadastrado` |
| admin, logística, caixa e fábrica veem a triagem | 1 cada |
| telão vê | 0 |

### Isolamento entre fábricas

Com **uma triagem em cada unidade** (CMOC e a outra fábrica de teste): a CMOC vê exatamente 1 — a dela — e nenhuma da outra unidade.

**Total: 25 verificações, todas passando.** As provas limpam o próprio estado e passam em rodadas repetidas.

## 4. Defeito achado e corrigido

**Era impossível abrir triagem.** A constraint de campos obrigatórios exigia pedido/produto/quantidade já na criação — mas a triagem nasce em `chegou`, quando o cadastro ainda não foi preenchido. Corrigido: os campos são obrigatórios **a partir de `cadastrado`**, não antes.

## 5. Tela

Fila de triagem da logística (`/triagem`, no menu Dia a dia):

- **Em andamento**: placa, unidade, operação, situação e pagador; botão "Cadastrar" em quem está em `chegou`
- **No pátio sem triagem**: veículos presentes que ainda não têm triagem, com atalho para abrir
- **Abrir triagem**: escolhe veículo, unidade e operação
- **Cadastro**: o formulário muda conforme a operação; a mensagem de campo faltando aparece na gaveta, e o banco é quem reprova

Testado na tela: descarga com NF, remetente e destinatário → ficou "Cadastrado".

## 6. O que ficou fora

- **Mover os estados depois de `cadastrado`** — é a F2-009 (RPC de transições, S605/S606). Hoje a triagem para em `cadastrado`.
- **Checklist com fotos** (F2-011 a F2-014).
- **Portal da fábrica e chamada** (F2-015 em diante).
- **Os campos extras que a logística sempre anota** — a SPEC pede essa pergunta na F2-008. Ficou sem resposta; entrou só o que a SPEC define.

## 7. Teste humano

Endereço: https://login-posto-comboio-a8a05.goskip.app · **Ctrl+F5**.

| Quem | Login | Senha | O que conferir |
| --- | --- | --- | --- |
| Logística | `logistica.teste@comboio.teste` | `F2006-Teste!` | menu **Triagem**; abrir uma triagem e cadastrar |
| Caixa | `caixa.teste@comboio.teste` | `F2006-Teste!` | não tem Triagem no menu e, por URL, não abre |
| Fábrica | `fabrica.teste@comboio.teste` | `F2006-Teste!` | não vê as triagens da outra unidade |

Os veículos de teste são `TST8A01` e `TST8A02` (fictícios, marcados como teste).
