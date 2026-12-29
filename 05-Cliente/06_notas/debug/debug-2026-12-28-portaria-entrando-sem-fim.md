# Debug — 28/12/2026 · F2-022 · Portaria presa em "Entrando…"

- **Task e problema:** F2-022 (recorte sem equipamento). No link da prévia, o login da Portaria ficava em "Entrando…" indefinidamente.
- **Reprodução:** login com a conta de Portaria no link; o botão não voltava e nenhuma mensagem aparecia. Console do navegador mostrava `relation "f2_021_teste.impedimentos_f2022" does not exist`; a tela não recebia o erro.
- **Causa raiz (duas):** (1) a prévia não tinha a tabela de impedimento operacional nem as colunas de origem/operador, porque `f2022Cancela.sql` e `f2021Impressao.sql` no projeto do Skip tinham a versão anterior às alterações; (2) a biblioteca de banco em worker não repassa falha de inicialização às abas que aguardam — o login esperava para sempre.
- **Correção:** reaplicados os quatro arquivos no Skip; `f2021Worker.ts` avisa a falha por mensagem e `f2021Db.ts` desiste em 20 s com texto claro; o worker passou a usar um banco por navegador (sem `id` explícito), o que permite várias abas de perfis diferentes.
- **Verificação automática:** 8 provas de tela no link + regressões do laboratório (11 banco da Portaria, 9 de tela, 11 impressão, 13 F2-022, 24 ambientes).
- **Gate atual:** aguardando teste humano.
