# AP-2026-12-24-0800-sql-ordem-tabelas-antes-funcoes

- Status: candidato
- Escopo: projeto do cliente
- Task/SPEC: F2-021 · spec-f2-05-acerto-saida-aceite.md
- Sinal: um arquivo de migração com DDL e funções no mesmo script falha **no meio** quando uma função é criada antes das tabelas que ela referencia, e o erro aparece só na primeira execução (depois do primeiro trecho já aplicado). A prévia abriu com `relation "f2_021_teste.servicos" does not exist` e `function public.f2_021_servicos(uuid) does not exist` — sintomas de "o app está quebrado", não de "o SQL está fora de ordem".
- Evidência: `work/f2-021/previa/provas/sql.mjs` executa o arquivo comando a comando e aponta o primeiro que falha; 27 verificações de banco e 10 de tela em verde depois da reordenação; prévia v0.0.3 ref `aaf30bc` com o fluxo completo refeito no link.
- Regra reutilizável: ao versionar uma migração que mistura tabelas, índices, RLS e funções, ordenar sempre **schema → tabelas → índices → RLS/revokes → funções → grants**, e conferir com um executor que para no primeiro comando com erro, em banco limpo, antes de publicar.
- Quando aplicar: qualquer migração ou script de laboratório com mais de um objeto; obrigatório quando a prévia roda o SQL no navegador e o erro real fica escondido atrás de uma mensagem genérica de tela.
- Quando não aplicar: migrações de um único comando, ou quando as funções usam apenas `to_regclass`/SQL dinâmico e não dependem da existência prévia do objeto.
- Confiança: alta — a falha foi reproduzida isolada no PGlite e o mesmo arquivo reordenado passou inteiro.
- Privacidade: sem segredo, dado pessoal ou conteúdo bruto.
