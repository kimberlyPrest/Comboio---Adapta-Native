# Debug Summary — F2-022 · Gerência mantém "saldo em aberto" depois do Pix

**Task e problema:** F2-022 (check-out condicionado ao acerto), prévia Skip 92085 v0.0.12 `5dceea7`. Jean testou: quitou no Caixa e a tela da Gerência continuou mostrando o veículo como "saldo em aberto".

**Reprodução (RED, no link publicado):** duas abas no mesmo navegador — Caixa quita TST2F14 em Pix e recebe "Acerto fechado"; a Gerência, em outra aba, mantém "saldo em aberto" **mesmo depois de clicar em "Atualizar fila"**. Recarregar a aba da Gerência mostra "Quitado": o pagamento **estava gravado**, a leitura é que vinha de outro lugar.

**Causa raiz:** o laboratório abria o PGlite (Postgres no navegador) **uma instância por aba** sobre o mesmo IndexedDB. Cada aba trabalhava com a própria cópia em memória, e a última a gravar sobrescrevia a outra — "Atualizar fila" só relia a cópia local. Um banco por origem, não por aba.

**Correção:** o banco passou a rodar num **worker compartilhado** (`PGliteWorker`, eleição de líder entre abas, mesmo `dataDir` `idb://comboio-f2-021-ambientes-v1`, portanto **sem perder os dados já gravados**). Toda escrita (abrir acerto, serviço, quitação/abono/isenção/exceção, A faturar, saída) emite um sinal `BroadcastChannel` **sem dados**; cada tela consulta o banco de novo com o próprio perfil. "Atualizar fila" passou a recarregar também os indicadores.

**Verificação automática:** 4 provas de duas abas no link v0.0.13 `f7403f4` (quitação reflete na fila, na revisão e nos indicadores; saída; bloqueio de outro veículo; persistência ao fechar a aba do Caixa, sem duplicar); 13 provas de banco da F2-022, 24 da F2-021, 11 da impressão; 13 provas de tela da F2-021, 10 da impressão e 10 do link da F2-022 — todas verdes.

**Gate atual:** aguardando teste humano do Jean no link.
