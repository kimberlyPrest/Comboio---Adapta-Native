# F2-009 — Estados da triagem e eventos

**Data:** 16/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.66 · **ref:** `740be04`
**SPEC:** [F2-02](../04_fase-atual/specs/spec-f2-02-perfis-fabricas-triagem.md) · **Critério:** CA-F2-02-04 · **Cenários:** S604, S605, S606
**Status:** ☑ — aprovada pelo Jean em 16/12.

## 1. O problema que esta task resolve

Na F2-008 a triagem nascia, era cadastrada e **parava**. Não havia caminho até "concluído". E pior: o estado era uma coluna comum — nada impedia que alguém com acesso ao banco pulasse etapa ou reabrisse uma triagem encerrada.

Agora **o estado só muda pela função `transition_triage`**, que confere tudo dentro da mesma transação e grava o evento junto. Fora dela, não anda.

## 2. A máquina de estados

```
chegou → cadastrado → em_triagem → pronto → chamado_carga
                                          ↘ chamado_descarga → em_operacao → concluido
                                          (cancelado, por fora, com motivo)
```

| Transição | Exige | Quem |
| --- | --- | --- |
| → `em_triagem` | estar em `cadastrado` | logística ou admin |
| → `pronto` | estar em `em_triagem` (ou `cadastrado`, ver §5) | logística ou admin |
| → `chamado_carga` | estar em `pronto` **e** a operação ser carga | logística ou admin |
| → `chamado_descarga` | estar em `pronto` **e** a operação ser descarga | logística ou admin |
| → `em_operacao` | estar em `chamado_*` | logística ou admin |
| → `concluido` | estar em `em_operacao` | logística ou admin |
| → `cancelado` | estar em qualquer estado aberto **e** ter motivo (≥3 caracteres) | logística ou admin |

**Estado encerrado não volta.** `concluido` e `cancelado` recusam qualquer transição, inclusive para o administrador — se um dia precisar corrigir, é decisão de produto nova, não um atalho de tela.

## 3. A ordem das checagens (e o defeito que a mudou)

A primeira versão buscava a triagem **antes** de conferir o papel. Consequência: caixa e fábrica recebiam "triagem não encontrada" — e com isso **descobriam se aquela triagem existia**. Vazamento de informação por mensagem de erro.

A ordem passou a ser:

1. **Papel** — caixa, fábrica e telão recebem sempre "somente a logística ou a administração movem a triagem".
2. **Idempotência** — reenvio do mesmo pedido devolve o resultado anterior, não estoura por estado já mudado.
3. **A triagem e seu estado atual.**
4. **A máquina de estados.**

## 4. Provas

### Por REST, com JWT real (12 de 12)

Sessão de verdade, o caminho que o app usa — não identidade simulada.

| Prova | Resultado |
| --- | --- |
| cinco logins reais (logística, caixa, fábrica, telão, admin) | ok |
| **S604** caixa move estado | negado por papel |
| **S604** fábrica move estado | negado por papel |
| **S604** telão move estado | negado por papel |
| `cadastrado → em_triagem` | ok |
| `em_triagem → pronto` | ok |
| **chamado de descarga numa triagem de carga** | negado: "esta triagem é de carga" |
| **S606** reenvio com a mesma chave | `idempotent: true`, um evento só |
| `chamado_carga → em_operacao → concluido` | ok |
| **concluído volta para pronto** | negado: "triagem encerrada não muda mais" |
| **admin tenta reabrir encerrada** | negado igual |
| anon executa a função | negado (401) |

### Por S605, transições fora de ordem com estado intacto

| Tentativa a partir de `cadastrado` | Resultado |
| --- | --- |
| → `concluido` | negado: "só a triagem em operação conclui" |
| → `em_operacao` | negado: "só a triagem chamada entra em operação" |
| → `chamado_descarga` | negado: "só a triagem pronta pode ser chamada" |
| → `cancelado` com motivo | aceito |

Depois de cada negativa, o estado foi conferido: continuava em `cadastrado`.

**Total: 16 verificações.** Todas as provas limpam o próprio estado e passam em rodadas repetidas.

## 5. A decisão de liberar `cadastrado → pronto`

O checklist (F2-011 a F2-014) ainda não existe, e a passagem para `em_triagem` e `pronto` depende dele. Duas opções:

- Travar `pronto` até o checklist existir — a triagem ficaria presa em `cadastrado` por quatro tasks, e não daria para testar o fluxo.
- Liberar agora e apertar depois — quando o checklist entrar, a conclusão dele passa a ser exigida nessa transição, em uma linha.

Ficou a segunda. Está **comentada no código da migração**, para que quem implementar a F2-012 não esqueça de fechar o atalho.

## 6. Defeitos meus, achados pela prova

1. **Ordem das checagens** — o vazamento descrito no §3. Apareceu só porque testei por REST com contas reais: com identidade simulada a prova passou, porque o teste rodava como logística.
2. **Checagem do chamado comparava com a operação errada** — `<> 'carga'` na validação do `chamado_descarga`, o que **deixava passar chamado de descarga numa triagem de carga**. Corrigido para comparar o alvo com `'chamado_' || operação`. A prova que pegou usou triagem de verdade; com identificador inventado, os dois erros passavam batido.

## 7. O que ficou fora

- **A tela com os botões de avançar** — é a F2-010. Hoje o estado só anda por trás.
- **A chamada pela fábrica** — F2-016 (portal).
- **Exigir checklist concluído para `pronto`** — entra com a F2-012.

## 8. Migration

`supabase/migrations/20261216000002_f2_009_estados_triagem.sql`, versionada no projeto 62225.

- `triage_events.idempotency_key` (texto) + índice único por `(triage_id, chave)`, com `where idempotency_key is not null` para não travar eventos sem chave.
- `transition_triage(uuid, triage_status, text, text)` — `SECURITY DEFINER`, com `revoke` de `public` e `anon` e `grant` só para `authenticated`.
