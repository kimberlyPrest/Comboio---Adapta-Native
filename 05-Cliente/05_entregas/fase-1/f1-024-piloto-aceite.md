# F1-024 — Piloto e aceite da fase 1

Registro feito na F2-001 (18/11/2026), conforme a pergunta 1 da SPEC-F2-01.

## Ata de aceite

- **Data do piloto:** 22 a 28/10/2026.
- **Ata assinada:** 28/10/2026, decisão **"usar com ajustes"** (nenhum ajuste pendente é defeito do sistema).
- **Produção da época:** v0.0.50, ref `ca29144`.
- **Assinaturas:** Jean Borges Tavares (CEO), assinou em 28/10 13:35. **Raysson (gerente administrativo): assinatura pendente** — pendência administrativa, não impede o uso nem a abertura da fase 2.
- **Fonte original:** `artifacts/ata-aceite-f1-024-assinada.docx` (workspace da operação).

## Jornadas testadas (com trilha no banco)

| # | Jornada | Resultado |
| --- | --- | --- |
| 1 | Motorista real faz cadastro, veículo e previsão confirmada com chegada | OK (22/10) |
| 2 | Motorista vincula-se à empresa pelo CNPJ 11.222.444/0001-81 e a empresa confirma | OK (28/10) — pessoas reais, no celular |
| 3 | Previsão de triagem criada e confirmada, janela 15:00–19:00 de 28/10 | OK como ciclo parcial: a chegada/saída ficaria para a janela |
| 4 | Chegada espontânea (TESTE22), vínculo ao motorista e saída com exceção motivada | OK (28/10, 13:05–13:07), 3 eventos de auditoria |
| Extra | Correção da tela branca do motorista e da empresa, provada nos 3 perfis | OK (v0.0.49/v0.0.50) |

## Dificuldades registradas

1. Tela branca no acesso do motorista e da empresa — causa identificada (variáveis fora de escopo no código) e corrigida no mesmo dia. **Tratamento definitivo entrou na F2-001** (anteparo de erro global e por seção).
2. Banco Supabase pausado por inatividade (plano free) causou erro de conexão; restaurado sem perda. **Recomendação mantida: avaliar plano pago antes do uso contínuo** — voltou a ocorrer em 18/11/2026.
3. Nenhuma outra dificuldade nas 4 jornadas.

## Pendências de painel (não são defeito do sistema)

| Pendência | Responsável | Observação |
| --- | --- | --- |
| Site URL e Redirect URLs do Auth (hoje com `.ap` em vez de `.goskip.app`) | Raysson | Quebra a confirmação de e-mail de contas novas — precisa estar resolvido antes de criar as contas de logística, caixa e fábrica da fase 2 |
| Leaked-password protection do Auth | Raysson | Recomendação de segurança |
| Decidir plano pago do Supabase | Raysson + Jean | O banco dorme por inatividade no plano free |

## Decisão

Fase 1 aceita e encerrada em 24/24. A fase 2 está liberada e começou pela F2-001.
