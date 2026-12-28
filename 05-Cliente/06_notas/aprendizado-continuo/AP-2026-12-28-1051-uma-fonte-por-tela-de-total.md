# AP-2026-12-28-1051-uma-fonte-por-tela-de-total

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: F2-021 (impressão e relatórios) · spec-f2-05-acerto-saida-aceite.md
- Sinal: ao acrescentar uma tela de relatório **dentro** de uma tela que já mostrava totais, a aba passou a exibir dois números diferentes para o mesmo assunto — R$ 190,00 no recorte filtrado e R$ 500,00 nos blocos herdados da amostra inteira. Funciona, e é justamente por isso que passa: nenhum teste de campo quebra, só o dono do negócio desconfia.
- Evidência: aba Relatórios da prévia `92085` na v0.0.9 `aee8914` (print em `artifacts/impressao-patio/relatorio-no-ar.png`), corrigida na v0.0.10 `9565a31` ao renderizar apenas `RelatorioAcertos`.
- Regra reutilizável: uma tela que apresenta total tem **uma fonte de verdade**. Ao introduzir um bloco novo de números numa tela existente, decidir explicitamente se ele **substitui** ou **convive** com o antigo — e, se conviver, nomear o universo de cada um ("todo o período" × "recorte filtrado"). Cada bloco antigo que sobrevive precisa dizer a que período se refere, senão o usuário lê como contradição.
- Quando aplicar: qualquer tela de gestão com indicadores empilhados, sobretudo quando um recorte com filtro é adicionado depois.
- Quando não aplicar: comparativos propositais, em que universos distintos precisam aparecer lado a lado — e aí com o rótulo do universo visível em cada um.
- Confiança: alta — o defeito foi visto em print no link publicado e a correção foi reprovada por nova prova de tela.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
