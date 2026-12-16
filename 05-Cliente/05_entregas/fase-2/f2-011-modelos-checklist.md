# F2-011 — Modelos de checklist por fábrica (versionados)

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/checklist · **Versão:** v0.0.71 · **ref:** `151bbc4`
**SPEC:** [F2-03](../04_fase-atual/specs/spec-f2-03-checklist-laudo.md) · **Critério:** CA-F2-03-01 · **Cenário:** S706
**Status:** ◐ em teste humano.

## 1. A decisão que guiou esta task

O Jean disse duas coisas que juntas definem o desenho:

1. **"O check list tem que ser completo, com a opção de adicionar mais detalhes a serem verificados, de acordo com cada empresa."**
2. A fábrica **já tem o checklist próprio em papel**, mas ele não tem acesso no momento.

A consequência: o checklist **não pode ser código**. Se fosse, cada ajuste no papel da fábrica viraria uma alteração de sistema e uma dependência de programador. Então o checklist é **dado**: nasce do padrão Comboio e cada fábrica tira o que não usa e acrescenta o que ela cobra — tudo pela tela.

Quando o checklist real chegar, entra por cadastro. Não por deploy.

## 2. Como uma versão é montada

```
base Comboio (42 itens em 7 blocos)  −  desativados pela fábrica  +  itens próprios dela
```

| Regra | Por que |
| --- | --- |
| **Bloco A (documentação) é fixo** | CNH, CRLV, nota fiscal e lacre valem em toda fábrica. Não dá para desativar. |
| Demais itens são desativáveis | Cada fábrica confere o que faz sentido para a operação dela. |
| Item próprio vai para o bloco H | "Itens desta empresa", separado, para não se confundir com o padrão. |
| **Publicado não muda** | Mudar cria a versão seguinte. A triagem em curso continua na versão em que começou (S706). |
| Nada é apagado | Versão antiga fica guardada; publicar desativa a anterior, não a destrói. |

## 3. O defeito grave que eu cometi e a prova pegou

**Eu digitei os 42 itens de memória em vez de ler o documento aprovado.**

A prova comparou a base no banco com `artifacts/checklist-triagem-comboio.docx` e acusou divergência em **mais de 15 itens**:

| Nº | No documento | O que eu digitei |
| --- | --- | --- |
| 9 | Freio motor / retarder | Vazamento no sistema de ar |
| 14 | Estepe | Calibragem |
| 16 | Rodas e parafusos | Molas, amortecedores e feixes |
| 21 | Luz de ré | Sirene de ré |
| 24 | Luzes de sinalização da carroceria | Buzina |
| 31 | Tacógrafo | Extintor |

E a exigência de foto errada em 3 itens (9, 15, 21).

**A correção:** a base foi **regerada a partir do DOCX**, com uma conferência no fim da migração que **barra a transação** se não fechar em 42 itens, 23 com foto, 6 fixos no bloco A e 7 blocos. A conferência funcionou: numa tentativa intermediária ela recusou a migração porque vieram 25 itens com foto em vez de 23.

**Lição registrada:** o documento aprovado é a fonte, não a minha memória dele. Quando existir arquivo, o SQL sai do arquivo.

## 4. Provas

### Por REST, com JWT real (21 de 21)

| Prova | Resultado |
| --- | --- |
| Base com 42 itens | ok |
| 23 itens com foto (igual ao documento) | ok |
| Bloco A todo fixo (6) | ok |
| Nada fixo fora do bloco A | ok |
| **Cria versão com a base inteira** | ok — 42 itens |
| Desativar item não-fixo no rascunho | ok |
| **Desativar item fixo** | negado (400) |
| Acrescentar item próprio | ok — bloco H, origem `empresa` |
| Publicar | ok |
| Modelo ativo passa a ser o publicado | ok |
| **Desativar item em versão publicada** | negado (400) |
| **Acrescentar item em versão publicada** | negado (400) |
| Criar v2 não toca a v1 | ok |
| v1 continua ativa até publicar a v2 | ok |
| Caixa não cria modelo | negado |
| Fábrica não cria modelo | negado |
| Anon não cria modelo | negado (401) |
| **S705** fábrica lê o modelo da empresa dela | ok |
| **S705** fábrica **não** lê o modelo de outra fábrica | ok — itens da outra vêm vazios |

### Na tela publicada

Fluxo completo executado em produção com a conta de logística: gaveta abre listando os 42 itens por bloco, **sem botão de tirar no bloco A** (a trava aparece na tela), acrescentei um item e ele entrou como 43º, no bloco H com origem "da fábrica".

## 5. O que a tela oferece

`/checklist`, no menu em **Cadastros**:

- **Seletor de fábrica** e as versões dela (publicada × rascunho, com datas).
- **Ver itens**: os 42 por bloco, com as marcas de fixo, foto e "da fábrica".
- **Nova versão**: copia a base inteira como rascunho.
- **Tirar item**: só em rascunho, e nunca item fixo.
- **Acrescentar item**: descrição, orientação e se exige foto.
- **Publicar**: exige os itens fixos; desativa a versão anterior sem apagar.
- **Padrão Comboio** abaixo: consulta dos 42 itens, para comparar.

## 6. O que ficou fora (e por quê)

- **Executar o checklist no celular** — F2-012. As tabelas de execução e resposta já existem, mas a tela não.
- **Não conformidade e decisão da fábrica** — F2-013.
- **Laudo** — F2-014.
- **Os itens reais de cada fábrica** — entram por cadastro quando o Jean tiver a folha em mãos. **Não é pendência de desenvolvimento.**
- **Reordenar itens** — hoje entra no fim. Se a operação precisar de ordem própria, é ajuste pequeno.

## 7. Pendências

1. **Teste humano do Jean** nesta tela.
2. **A folha real de cada fábrica** — quando ele tiver acesso. Enquanto isso, a fábrica entra com o padrão completo.
3. **Dados de teste na produção** (da fase 2): PED-9010, PED-TELA-01, TST8A01/02, ABC1224, AUDIT01, YJX3C77 e os modelos criados nas provas (CMOC v1 e v2, Vale v1).

## 8. Migration

- `20261216000004_f2_011_base_checklist.sql` — a base dos 42 itens, regerada do DOCX, com `insert` que não duplica.
- `20261216000005_f2_011_modelos_checklist.sql` — modelos, itens, execução, respostas, laudo, 5 funções e RLS.

Ambas no projeto Skip 62225.
