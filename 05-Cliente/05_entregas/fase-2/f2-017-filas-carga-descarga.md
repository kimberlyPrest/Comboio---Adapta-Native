# F2-017 — Filas de carga e descarga (reformulação da tela de Triagem)

**Data:** 21/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.125 · **ref:** `de7b91a`
**SPEC:** [F2-04](../04_fase-atual/specs/spec-f2-04-portal-chamada-telao.md) · **Critério:** CA-F2-04-04 · **Cenário:** S804
**Status:** ◐ entregue, aguardando o teste do Jean.

## 1. O que mudou

A pedido do Jean (21/12), a tela ganhou a estrutura aprovada no layout: **as duas filas de chamada subiram para o topo**, lado a lado no computador e empilhadas no celular. Antes elas ficavam no fim da página, depois da fila de trabalho.

**Nada de regra mudou**: a ordem continua vindo de `filas_chamada` (ordenada por `called_at`), quem inicia a operação continua sendo `transition_triage` no banco, e todos os botões existentes permaneceram (cadastro, checklist, decisão da fábrica, chamada em nome da fábrica, laudo, cancelar).

## 2. Estrutura de cada fila

| Bloco | O que mostra | Regra |
| --- | --- | --- |
| **Fila de carga / Fila de descarga** | Quem foi **chamado** e espera, com posição, placa, motorista, empresa, local e tempo de espera | Ordem de `called_at`, vinda do banco — a tela não reordena |
| Botão **Iniciar operação do 1º** | Age sempre no primeiro da fila | `transition_triage` confere papel e estado |
| **Demais veículos aguardando** | Quem ainda **não foi chamado** (`chegou`, `cadastrado`, `em_triagem`, `pronto`) com o status real | Nunca contado como espera |
| **Em operação** | Quem já começou, com hora de início | Fora da contagem de espera |

## 3. Provas na produção

| Prova | Resultado |
| --- | --- |
| Duas filas lado a lado em 1440 px | cards de 555 px, `left` 296 e 869, mesmo topo (208) |
| Celular em 390 px | filas empilhadas (topos 239 e 1499), sem rolagem horizontal |
| Colunas alinhadas dentro de cada card | cabeçalho e todas as linhas na mesma posição |
| Placa Mercosul | 33 px, componente único do design system |
| Botão no celular | 46 px |
| Contadores | "3 aguardando" na carga e "1 aguardando" na descarga, batendo com o banco |
| **Clique em "Iniciar operação do 1º" (descarga)** | **POR2N31 saiu do 1º lugar e foi para Em operação; o banco registrou `em_operacao` às 16:08:47** |

## 4. Dois defeitos meus, achados na prévia

1. **Consulta com relacionamento inexistente.** Tentei buscar a empresa do motorista por `drivers.companies`, que **não existe** no schema (`drivers` só aponta para `auth.users`; o vínculo com empresa é a tabela `company_driver_links`). A tela inteira caía com "Could not find a relationship between 'drivers' and 'companies'". Corrigido usando `company_units.companies`, que a triagem já carrega e a RLS já libera.
2. **As duas filas nasceram empilhadas.** O `.grid` do app tem 12 colunas fixas e o card sem `s*` caía numa célula de 1/12. Corrigido redeclarando a grade em `.grid.fila-grade`.

Também quebrei a sintaxe de `buscarVisitasNoPatio` ao aplicar patches e restaurei a consulta original antes de seguir — o build passou e a tela voltou a listar.

## 5. O que fica pendente

- **O teste do Jean** na tela reformulada (as filas ao abrir, e o botão do 1º).
- **F2-017 continua `◐`** até esse aceite: o critério pede roteiro aprovado.
- A **F2-019** (aviso manual ao motorista) segue a próxima task desta SPEC.
