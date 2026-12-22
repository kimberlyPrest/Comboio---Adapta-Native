# F2-020 — identificador da auditoria das tarifas

- Sintoma e causa: os eventos legados guardam a chave da versão do banco. A segunda migração passou a gravar o número de exibição em `entity_id`, permitindo reutilizar a chave de um evento antigo depois de um salto na sequência interna.
- RED: `node work/f2-020/prova-auditoria-historico.mjs --somente-red` reproduz duas entidades com chave `4`. Não existe colisão já gravada na base remota: os dois eventos legados conferidos referenciam suas chaves internas.
- Correção: `20261222165601_f2_020_chave_auditoria`. Só substitui a função `patio_salvar_tarifas_teste`, que passa a gravar `nova::text` em `entity_id`; o número de exibição e a resposta da função não mudam. Não atualiza nem exclui linhas, não muda grants, cálculo ou saída.
- GREEN: `node work/f2-020/prova-auditoria-historico.mjs` passa seis grupos, incluindo comparação integral do histórico antes/depois, chave 5 para a versão exibida 4, permissões, reversão e limites. Regressão: 21 verificações da primeira migração (além do RED), 9 de versionamento e 5 de interface.
- Implantação: autorizada pelo Jean em 22/12 às 13:54, **somente a função de teste no Supabase compartilhado**. Migração registrada em `supabase_migrations` (`20261222165601`), corpo da função conferido contra o SQL provado, OID, dono, permissões e `search_path` iguais, e comparações antes/depois idênticas para auditoria das tarifas, parâmetros, visitas, simulação e rotina de saída. Oito cenários de cálculo conferidos no banco depois da mudança; a gravação de uma tarifa nova (o caso da colisão) foi exercitada só no banco local.
- Limite conhecido: prévia e produção usam o mesmo Supabase, e só a prévia chama a função de teste. Por isso a mudança foi feita no banco compartilhado com autorização explícita, sem publicar o aplicativo.
- Teste humano aprovado pelo Jean em 22/12 ("ok"), depois de conferir na prévia 25 h = R$ 160 (duas diárias) e o histórico nas versões 1, 2 e 3.

Changelog — 2026-12-22 · DEBUG F2-020: colisão de chave de auditoria reproduzida → apenas a função de teste corrigida no Supabase autorizado → integridade e regressões passaram; testado e aprovado pelo Jean.
