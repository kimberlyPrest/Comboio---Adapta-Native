# Debug — F2-022: aviso de saldo após a quitação

- Recorte: SPEC-F2-05 · CA-F2-05-03 · S908, apenas prévia 92085.
- RED na v0.0.13 `f7403f4`: duas abas no mesmo perfil do navegador. Gerência tenta registrar saída antes do Pix; o banco recusa. O Caixa confirma Pix. A fila e a revisão mostram Quitado, mas o aviso vermelho ainda diz que há saldo em aberto.
- Causa: o aviso de recusa ficava em estado independente da situação atual da visita. Não era um saldo que o banco ainda cobrava nesse cenário.
- Correção na v0.0.14 `097c73a`: o aviso de saldo pertence à visita selecionada, inclui a placa e só permanece enquanto a situação retornada pelo banco for aberta. Outros erros não são ocultados. Nenhum SQL, pagamento, permissão ou operação real alterado.
- GREEN no link, `work/f2-021/previa/provas/f2022-abas.mjs --recusa`: recusa antes do Pix, aviso sai após quitação, saída confirmada, outro veículo sem quitação permanece bloqueado e recarga preserva o registro. 10 provas no link e 48 de banco/regressão verdes.
- Teste humano da F2-022 pendente; produção permanece `d8f3dbe`.
