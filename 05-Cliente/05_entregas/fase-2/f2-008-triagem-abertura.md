# F2-008 — Modelo e abertura da triagem com cadastro operacional

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.65 · **ref:** `6e02a00`
**SPEC:** [F2-02](../04_fase-atual/specs/spec-f2-02-perfis-fabricas-triagem.md) · **Critério:** CA-F2-02-03 · **Cenários:** S601, S602
**Status:** ☑ — aprovada pelo Jean em 16/12.

## 1. O que a triagem é

A triagem nasce de um veículo que **já está dentro do pátio** e vem para carga ou descarga numa unidade de fábrica. Ela mora colada na visita: uma visita tem no máximo uma triagem.

O que muda por operação, e é cobrado pelo banco:

| Operação | Campos obrigatórios | Campos opcionais |
| --- | --- | --- |
| Carga | pedido, produto, quantidade | peso, transportadora, número do lacre |
| Descarga | nota fiscal, remetente, destinatário | peso, transportadora, número do lacre |

**Os opcionais entraram a pedido do Jean (16/12), com a palavra dele: "mas sem obrigatoriedade".** Nenhum deles está nas regras `triage_campos_carga` / `triage_campos_descarga` — a triagem fecha normalmente sem eles.

## 2. Banco

| Objeto | Regra |
| --- | --- |
| `triage_services` | uma por visita (`UNIQUE visit_id`); guarda unidade, operação, pagador e o cadastro |
| `triage_events` | imutável: cada mudança de estado vira uma linha, com ator e motivo |
| `triage_status` (enum) | `chegou` → `cadastrado` → `em_triagem` → `pronto` → `chamado_*` → `em_operacao` → `concluido` (ou `cancelado`) |
| `open_triage(...)` | Só logística ou administração. Exige visita `inside`, sem triagem prévia e unidade ativa (S601) |
| `registrar_triagem(...)` | Grava o cadastro e move `chegou` → `cadastrado`. Campos incompletos são barrados pela constraint (S602) |
| `sees_triage(id)` | equipe da casa vê tudo; fábrica vê a própria unidade; motorista vê a própria visita |

### Campos extras (migração `20261216000001_f2_008_campos_extras_triagem.sql`)

| Coluna | Tipo | Por que assim |
| --- | --- | --- |
| `weight` | texto livre | aceita "28 t" e "28.500 kg" sem forçar unidade única |
| `carrier_name` | texto livre | **é o que a logística anota no portão.** Separado de `carrier_company_id`, que é vínculo com empresa cadastrada e segue existindo |
| `seal_number` | texto livre | número do lacre, como vem |

Todos os três aceitam nulo. Quando o campo não vem no JSON, a RPC grava nulo e não bloqueia nada.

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

### Campos opcionais (16/12)

| Caso | Resultado |
| --- | --- |
| carga cadastrada **sem** peso, transportadora e lacre | fecha normalmente; os três ficam nulos |
| descarga cadastrada **com** os três | persistem exatamente como digitados |
| carga **sem produto** (regra antiga) | continua barrada |

### Eventos e leitura

| Prova | Resultado |
| --- | --- |
| 2 eventos na abertura + cadastro | abertura `chegou`, depois `cadastrado` |
| admin, logística, caixa e fábrica veem a triagem | 1 cada |
| telão vê | 0 |

### Isolamento entre fábricas

Com **uma triagem em cada unidade** (CMOC e a outra fábrica de teste): a CMOC vê exatamente 1 — a dela — e nenhuma da outra unidade.

**Total: 25 verificações, mais os 3 casos dos campos opcionais, todas passando.** As provas limpam o próprio estado e passam em rodadas repetidas.

## 4. Defeitos achados e corrigidos

1. **Era impossível abrir triagem.** A constraint de campos obrigatórios exigia pedido/produto/quantidade já na criação — mas a triagem nasce em `chegou`, quando o cadastro ainda não foi preenchido. Corrigido: os campos são obrigatórios **a partir de `cadastrado`**, não antes.
2. **Meu primeiro campo de peso/transportadora usava uma classe CSS que não existe no projeto** (`sec-h`). Trocado por `eyebrow`, que é a classe real.

## 5. Tela

Fila de triagem da logística (`/triagem`, no menu Dia a dia):

- **Em andamento**: placa, unidade, operação, situação e pagador; botão "Cadastrar" em quem está em `chegou`
- **No pátio sem triagem**: veículos presentes que ainda não têm triagem, com atalho para abrir
- **Abrir triagem**: escolhe veículo, unidade e operação
- **Cadastro**: o formulário muda conforme a operação; os extras aparecem num bloco separado rotulado **"Opcionais — pode ficar em branco"**, para não confundir com os obrigatórios

Conferido na produção com a conta de logística: os três campos aparecem com a dica "Opcional".

## 6. O que ficou fora

- **Mover os estados depois de `cadastrado`** — é a F2-009 (RPC de transições, S605/S606). Hoje a triagem para em `cadastrado`.
- **Checklist com fotos** (F2-011 a F2-014).
- **Portal da fábrica e chamada** (F2-015 em diante).
- **Vínculo da transportadora com o cadastro de empresa** — hoje só o nome livre. Vira tarefa quando o Jean pedir.

## 7. Teste humano (executado e aprovado)

Endereço: https://login-posto-comboio-a8a05.goskip.app · **Ctrl+F5**.

| Quem | Login | Senha | O que conferir |
| --- | --- | --- | --- |
| Logística | `logistica.teste@comboio.teste` | `F2006-Teste!` | menu **Triagem**; abrir uma triagem e cadastrar, com e sem os opcionais |
| Caixa | `caixa.teste@comboio.teste` | `F2006-Teste!` | não tem Triagem no menu e, por URL, não abre |
| Fábrica | `fabrica.teste@comboio.teste` | `F2006-Teste!` | não vê as triagens da outra unidade |

Os veículos de teste são `TST8A01` e `TST8A02` (fictícios, marcados como teste).

**Aprovação:** Jean respondeu "ok" em 16/12, depois de conferir os campos no ar.
