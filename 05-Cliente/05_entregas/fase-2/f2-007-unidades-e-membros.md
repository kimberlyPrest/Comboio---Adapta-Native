# F2-007 — Tipos de empresa, unidades e membros da fábrica

**Data:** 15/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.60 · **ref:** `3f2246a`
**SPEC:** [F2-02](../04_fase-atual/specs/spec-f2-02-perfis-fabricas-triagem.md) · **Critério:** CA-F2-02-02 · **Cenário:** S603
**Status:** ◐ — implementado e provado; falta o teste humano do Jean.

## 1. Fábrica piloto definida

**CMOC**, em modo teste. Decidido pelo Jean em 15/12: unidade **Mina Boa Vista**, pagador da triagem **motorista**.

Contexto verificado na fonte (cmocbrasil.com/br/unidades): a CMOC tem cinco unidades no Brasil, duas em Catalão — Mina Boa Vista (nióbio, BR-050 km 263) e Planta Química Fosfatos (zona rural). A Mina Boa Vista foi escolhida por ser a que já está na BR-050, rota do condomínio.

Como é teste, entrou com CNPJ fictício (`00.000.000/0001-91`) e nome **CMOC (teste)**. Na virada para produção: trocar o CNPJ pelo real e retirar o "(teste)" do nome.

## 2. O que foi construído

A empresa no condomínio não é um bloco só. O caminhão não vem "para a CMOC", vem para a Mina Boa Vista — e é por unidade que a fábrica enxerga as triagens dela.

### Banco

| Objeto | Para que serve |
| --- | --- |
| `company_relation` (enum) | `fabrica`, `transportadora`, `frota`, `estacionamento` |
| `companies.relation_types[]` | uma empresa pode ser fábrica e frota ao mesmo tempo |
| `companies.triage_payer` | quem paga a triagem: motorista, transportadora ou a própria fábrica |
| `company_units` | unidade da empresa, com endereço e situação |
| `unit_members` | quem da fábrica acessa a unidade, com papel `viewer` ou `caller` |
| `is_unit_member(unit)` | quem é membro da unidade enxerga as triagens dela |
| `can_call_unit(unit)` | só quem é `caller` chama veículo |
| `admin_register_factory_user(...)` | cria usuário de fábrica **já vinculado** a uma unidade |
| `unit_members_list(unit)` | quem acessa a unidade, com nome e situação |

### App

- coluna **Unidades** em Empresas, abrindo a gaveta da empresa
- gaveta com cabeçalho explicando a regra, lista de unidades e "+ Nova unidade"
- "Quem acessa" por unidade, com lista de membros e vínculo de conta existente
- tipo de relação mostrado como etiqueta, incluindo o texto livre antigo das empresas da fase 1
- convite de **Fábrica** exige a unidade no próprio convite — sem unidade a pessoa não enxerga nada

## 3. S603 — isolamento entre fábricas (provado)

Banco real, sessão real. Duas fábricas de teste: CMOC (Mina Boa Vista) e Vale Fertilizantes (Unidade Catalão).

| Prova | Resultado |
| --- | --- |
| admin, logística e caixa veem as 2 unidades | ✅ |
| fábrica vê **1** unidade | ✅ |
| display vê **0** | ✅ |
| CMOC vê a Mina Boa Vista | ✅ |
| CMOC **não** vê a unidade da outra fábrica | ✅ |
| CMOC vê só o próprio vínculo | ✅ |
| membro da própria unidade = sim / alheia = não | ✅ |
| CMOC pode chamar (caller); não chama pela unidade alheia | ✅ |
| logística não é membro de unidade | ✅ |
| fábrica e logística não criam unidade | ✅ |

Criação de usuário de fábrica: logística e a própria fábrica não conseguem; a função exige unidade existente; repetir o vínculo não duplica.

**Total: 24 verificações, todas passando.**

## 4. Dois defeitos achados no teste e corrigidos

1. **A fábrica via zero unidades — inclusive a própria.** A policy liberava pela empresa (`company_users`), mas o usuário de fábrica entra por `unit_members`. Trocado por `is_unit_member(id)`: mais estreito e correto para o S603.
2. **A tela dizia "Ninguém vinculado" com o vínculo gravado.** `unit_members.user_id` aponta para `auth.users`, não para `profiles`, então o PostgREST não achava o caminho para o nome. Resolvido com a função `unit_members_list` e uma chave estrangeira para `profiles`.

## 5. O que ficou de fora

- **Checklist e triagem** (F2-008 em diante) — esta task entrega o cadastro, não o fluxo.
- **Portal da fábrica** (F2-015) — hoje a fábrica cai na tela "em breve".
- **Conta real da CMOC** — o usuário é fictício (`fabrica.teste@comboio.teste`). O cadastro real depende de nome e e-mail de quem vai operar o portal.
- **Planta Química Fosfatos** — se a CMOC mandar caminhão de mais de uma unidade, ela entra numa linha.

## 6. Teste humano

Endereço: https://login-posto-comboio-a8a05.goskip.app · **Ctrl+F5** antes de testar.

| Quem | Login | Senha | O que conferir |
| --- | --- | --- | --- |
| Logística | `logistica.teste@comboio.teste` | `F2006-Teste!` | Empresas › CMOC › Unidades › Quem acessa |
| Fábrica | `fabrica.teste@comboio.teste` | `F2006-Teste!` | que ela cai no portal e não vê as outras empresas |
| Administração | `comboio@comboiologistica.com.br` | `Skip@Pass` | Equipe interna › Convidar pessoa › perfil Fábrica pede a unidade |
