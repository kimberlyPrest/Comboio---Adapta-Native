# F2-010 — Tela de trabalho da logística

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app/triagem · **Versão:** v0.0.69 · **ref:** `e5e4843`
**SPEC:** [F2-02](../04_fase-atual/specs/spec-f2-02-perfis-fabricas-triagem.md) · **Critérios:** CA-F2-02-03 e CA-F2-02-04 · **Cenários:** S601, S604, S605
**Status:** ◐ em teste humano.

## 1. O que a tela faz

Até a F2-009 a triagem andava só por trás: o banco sabia mudar de estado, mas ninguém na logística tinha onde apertar. Era um sistema que funcionava e não servia.

Agora existe a **tela de trabalho**: a fila agrupada por etapa, o cadastro de cada triagem e o botão que leva ela para o passo seguinte.

## 2. Como a tela está organizada

**Fila de trabalho** — todas as triagens abertas, agrupadas por estado, na ordem em que a operação trabalha:

```
Chegou → Cadastrado → Em triagem → Pronto → Chamado → Em operação
```

Dentro de cada grupo, da mais antiga para a mais nova. Cada linha mostra placa, unidade, operação, o que está pendente, há quantos minutos foi aberta e quem paga.

**O botão é o próximo passo**, e ele muda com o estado:

| Estado | O que a linha oferece |
| --- | --- |
| Chegou | **Cadastrar** (abre o cadastro operacional) |
| Cadastrado | **Iniciar triagem** |
| Em triagem | **Marcar pronto** |
| Pronto | **Chamar para carga** / **Chamar para descarga** (conforme a operação) |
| Chamado | **Iniciar operação** |
| Em operação | **Concluir** |

Mais **Ver** (a ficha completa, só leitura) e **Cancelar** (com motivo obrigatório), onde cabem.

**No pátio sem triagem** — os veículos presentes que podem abrir triagem, para não precisar procurar placa.

## 3. A regra que a tela respeita

**A tela não decide o que pode.** Ela desenha o caminho e mostra o que o banco respondeu. Quem confere papel, estado de origem, ordem e campos obrigatórios é a função `transition_triage` da F2-009, com a trava de acesso dentro dela.

Consequência prática: se alguém abrir a tela num estado inconsistente, ou tentar duas coisas ao mesmo tempo, o banco recusa e a negativa aparece **na própria linha**, não num aviso que some.

## 4. Dois defeitos que a prova achou

Nenhum dos dois aparecia na leitura do código. Os dois apareceram quando testei pelo caminho que o operador usa.

### 4.1 — Não dava para cancelar uma triagem recém-aberta

**Sintoma:** a logística abria a triagem errada no portão e não conseguia cancelar. O banco recusava com erro de constraint.

**Causa:** as regras de campos obrigatórios (`triage_campos_carga` / `triage_campos_descarga`) isentavam só o estado `chegou`. Como são reavaliadas a cada `UPDATE`, mandar a triagem de `chegou` para `cancelado` esbarrava na regra: o registro ia para cancelado sem pedido/produto/quantidade.

**Correção:** `cancelado` também fica isento. Quem exige o cadastro é a passagem para `cadastrado`, e é lá que a regra continua valendo. Migration `20261216000003_f2_010_cancelar_sem_cadastro.sql`.

**Efeito colateral do defeito:** não era só um erro de tela. **Toda triagem aberta por engano ficava presa** — o caminho de saída era seguir com ela até o fim.

### 4.2 — Veículo já triado aparecia como "sem triagem"

**Sintoma:** depois de concluir uma triagem, o veículo voltava a aparecer em "No pátio sem triagem", com o botão de abrir. Clicando, o banco recusava: "esta visita já tem triagem".

**Causa:** a tela comparava com as **triagens abertas**, e a concluída sai dessa lista. O banco conta **qualquer** triagem da visita.

**Correção:** a tela passou a ler todas as triagens da visita, em qualquer estado. Corrigido na v0.0.69.

## 5. Provas

### No banco, com JWT real (20 de 20)

| Prova | Resultado |
| --- | --- |
| **S601** logística abre triagem de visita presente | ok |
| **S602** carga sem pedido | negada pela constraint (23514) |
| Cadastro completo | aceito, estado vai para `cadastrado` |
| Peso, transportadora e lacre | gravados, sem obrigatoriedade |
| **S604** caixa move estado | negado por papel (P0001) |
| **S604** fábrica move estado | negado por papel |
| **S604** anon move estado | negado (401) |
| **S605** `cadastrado → concluido` | negada |
| **S605** `cadastrado → em_operacao` | negada |
| **S605** `cadastrado → chamado_carga` | negada |
| Estado depois das três negativas | intacto em `cadastrado` |
| Caminho completo: `em_triagem → pronto → chamado_carga → em_operacao → concluido` | 5 de 5 |
| **S606** reenvio com a mesma chave | `idempotent: true`, 7 eventos antes e 7 depois |
| Concluído volta para pronto | negado |
| Cancelar sem motivo | negado |
| Cancelar com motivo | aceito, `chegou → cancelado` |
| Cancelado não volta | negado |
| Reenvio do cancelamento | `idempotent: true`, sem evento novo |

**Nota de método:** duas provas "falharam" na primeira rodada e o defeito era meu, não do sistema — eu procurava a palavra "logística" num JSON que escapava o acento (`log\u00edstica`). As negativas estavam acontecendo. Corrigida a asserção, 20 de 20.

### Na tela publicada, ponta a ponta

Triagem aberta, cadastrada e levada até o fim pelos botões, em produção, com a conta de logística:

```
None → chegou        | triagem aberta
chegou → cadastrado  | cadastro operacional
cadastrado → em_triagem
em_triagem → pronto
pronto → chamado_carga
chamado_carga → em_operacao
em_operacao → concluido
```

Sete eventos, um por passo, nenhum pulado. Cada botão apareceu só no estado em que podia ser usado — inclusive o **Chamar para carga** aparecendo no lugar certo, depois de "Pronto".

## 6. O que ficou fora

- **A chamada feita pela fábrica** — F2-016, no portal dela.
- **O checklist dentro da triagem** — F2-011 a F2-014. Hoje `cadastrado → pronto` funciona em dois cliques; quando o checklist entrar, a passagem para "pronto" passa a exigi-lo.
- **Fila por prioridade ou tempo de espera** — hoje é por etapa e depois por hora de abertura. Se a operação precisar de outra ordem, é ajuste de tela.
- **Aviso ao motorista** — F2-019.

## 7. Pendências

1. **Dados de teste na tela de produção.** As provas deixaram triagens e visitas de teste (PED-9010, PED-TELA-01, TST8A01/02, ABC1224, AUDIT01, YJX3C77). Precisam sair antes do uso real — a limpeza não foi feita porque apagar visita é decisão de operação, não de desenvolvimento.
2. **Validar o caminho com a logística de verdade**, com um caminhão real e a fábrica real — a F2-025 é o piloto, mas essa tela pode ser testada antes.
