# AP-2026-12-28-1051-impressao-primeira-via-carimba

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: F2-021 (impressão) · spec-f2-05-acerto-saida-aceite.md
- Sinal: "emitir o comprovante" e "imprimir o comprovante" não são o mesmo ato, e tratá-los como um só produz dois defeitos juntos — a segunda via inventa um documento novo (e pode duplicar cobrança) ou reescreve a original e perde o horário verdadeiro. O sintoma na tela é sutil: o recibo aparece correto, só o histórico não fecha.
- Evidência: `f2_021_imprimir` na prévia `92085` — 1ª impressão carimba `impresso_em` na própria linha; a 2ª insere uma linha nova com `via = 2` e `original` apontando a primeira; a 3ª devolve a mesma 2ª via em vez de criar outra. Prova em `work/f2-021/previa/provas/impressao.mjs` (verificações 4, 5 e 6: contagem de `eventos` e `cobrancas` igual antes e depois de imprimir, e ausência de 3ª via) e no link publicado (etiqueta "Segunda via · impressão original em …").
- Regra reutilizável: separe **emissão** (registro do fato: entrada, baixa, pagamento) de **impressão** (leitura do fato). A impressão grava apenas um carimbo na linha original; a reimpressão é **linha nova que aponta a original** e copia os dados dela, com índice único por original para o segundo pedido devolver o mesmo documento. Documento emitido nunca é atualizado por impressão, e o horário exibido sai de uma função única do banco (aqui `f2_021_instante`, seis casas de segundo) para tela e papel não divergirem.
- Quando aplicar: qualquer comprovante, recibo, laudo ou relatório que tenha 1ª via e reimpressão, sobretudo quando a tela também oferece PDF e A4.
- Quando não aplicar: quando o documento é gerado na hora e nada dele fica registrado (um relatório de consulta que se refaz a cada pedido) — ali basta o filtro correto, sem via.
- Confiança: alta — as três situações (1ª impressão, 2ª via, pedido repetido) foram provadas em banco e no link.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
