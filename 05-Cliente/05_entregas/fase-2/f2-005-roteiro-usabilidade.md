# F2-005 — Roteiro de usabilidade (L5, L6, L10)

**Data:** 21/12/2026 · **Produção:** https://login-posto-comboio-a8a05.goskip.app · **Versão:** v0.0.119 · **ref:** `519f841`
**SPEC:** [F2-01](../04_fase-atual/specs/spec-f2-01-layout-usabilidade.md) · **Critérios:** CA-F2-01-02 (S501) e CA-F2-01-05 (S503)
**Status:** ◐ aguardando o teste do Jean. É o último item aberto das tasks F2-001 a F2-005.

## 1. O que falta e por quê

As regras L5 (resultado no lugar), L6 (busca fixa) e L10 (`homes.tsx` dividido) já estão no ar; o que a SPEC exige para fechar a task é **o roteiro aprovado pelo cliente**. Este documento é esse roteiro: ele é curto de propósito — 6 minutos, com resultado visível em cada passo.

**A pergunta que a SPEC faz na F2-005 continua aberta** e muda o roteiro: *quem valida as telas novas — Jean, Rayson ou os dois? Em que celular a equipe usa o sistema?* Se a resposta for "os dois", cada um roda os passos 3 a 6 no próprio aparelho.

## 2. Como testar

**Acesso:** `logistica.teste@comboio.teste` · senha `F2006-Teste!`
**Sempre:** Ctrl+F5 antes de começar (o navegador guarda a versão anterior da tela).

São duas rodadas: **no computador** (passos 1 a 3) e **no celular** (passos 4 a 6). No celular, use o aparelho de verdade — não a janela estreita do computador.

### Rodada 1 — computador (1440 px ou a tela cheia do seu monitor)

| # | O que fazer | O que deve aparecer |
| --- | --- | --- |
| 1 | Abrir `/triagem` | A fila por etapa, com a placa de cada veículo **grande e em destaque** (não em letrinha). A página usa a largura do monitor, sem faixa estreita no meio. |
| 2 | Olhar a barra de ações de qualquer linha | Botões **separados do texto**, com altura confortável para o mouse, e o último é só um ícone de três pontos ("Mais ações"). Nada encavalado. |
| 3 | Clicar em **"Mais ações"** numa linha | Abre a gaveta lateral com **"Cancelar triagem"** e o aviso de que pede motivo. Clicar nele abre o campo de motivo; clicar em "Cancelar triagem" **sem escrever nada** deve recusar com "Escreva o motivo do cancelamento." (a gaveta continua aberta). Fechar sem cancelar. |

**S503 (30 veículos presentes):** a busca por placa fica fixa no topo e continua alcançável depois de rolar a fila.

### Rodada 2 — celular

| # | O que fazer | O que deve aparecer |
| --- | --- | --- |
| 4 | Abrir `/triagem` no celular | Texto legível sem dar zoom: o nome/placa em **16 px** e os detalhes em **15 px**. Nada de letra fina. |
| 5 | Olhar a barra de ações de uma linha | Botões **empilhados em duas colunas**, cada um com **46 px** de altura (alvo confortável para o dedo), com uma linha separando a barra do texto. Sem botão colado no outro. |
| 6 | Registrar uma chegada (S501) — ou abrir a **Portaria** e usar o botão de vínculo | O resultado aparece **na própria linha/card**, sem precisar rolar para o topo. A página não rola para o lado em nenhum momento. |

### O que eu quero que você me diga

1. Conseguiu fazer os 6 passos **sem zoom e sem rolar para o lado**?
2. Em algum momento o botão que você queria ficou **escondido** ou pequeno demais para o dedo?
3. **Quem valida** (você, o Rayson ou os dois) e **em que celular** a equipe usa o sistema? — é a resposta que fecha a F2-005.

## 3. O que já está provado por medição

Não depende do seu teste, mas fica registrado:

| Regra | Medida |
| --- | --- |
| L4 alvo de toque | 44 px no computador, 46 px no celular, em `.need-r`, `.acts-i`, `.card-head` e `.arow` |
| L3 placa em destaque | componente `Placa` na linha (antes `mono` de 12 px) |
| L2 texto base | 14/13,5 px no computador, 16/15 px no celular |
| L1 largura útil | sem `max-w-[560px]`; conteúdo usa a largura do monitor |
| L10 arquivos | nenhum arquivo de página acima de 600 linhas |
| Rolagem horizontal | nenhuma em 1440, 1280 e 390 px |
| Sobreposição | nenhuma nas três larguras |

## 4. O que este teste não cobre

- **Tempo de resposta da rede** — é percepção, não layout; mede-se em outro lugar.
- **Fábrica e telão** — têm roteiro próprio (F2-015 e F2-018, ambos aprovados).
- **Contraste em TV de parede** — é do telão, não desta task.

## 5. Quando fechar

Com as respostas acima, a F2-005 passa de `◐` para `☑` e as cinco primeiras tasks da fase 2 ficam concluídas. A próxima da ordem é a **F2-010** (tela de trabalho da logística), que já está em teste humano desde 16/12 e agora roda na v0.0.119.
