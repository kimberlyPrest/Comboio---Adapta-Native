# Perfil de gerência — implementado e testado

**Data:** 22/12/2026 · **Origem:** pedido do Jean ("Criar o perfil de gerência e dar ao Raysson") · **Situação:** testado pelo Jean — *"ok, efetuado o teste"* (16:12). **Só na prévia.**

Pré-requisito da **F2-021** (quitação à vista, "a faturar", isenção e exceção). Jean escolheu criar o perfil em vez de usar a conta de Administração como gerência.

## O que entrou

**Banco** (migrações `20261222175902_perfil_gerencia_valor` e `20261222175923_perfil_gerencia_funcoes`):

- valor `manager` no tipo `public.user_role`;
- função `is_manager_active()`;
- `is_internal_active()` passa a incluir `manager`;
- `admin_register_internal` passa a aceitar `manager` no convite.

**App** (v0.0.134 ref `2d13874` e v0.0.135 ref `aa2b590`):

- `base.ts`: `Papel` com `manager`; `INTERNOS` inclui gerência;
- `shell.tsx`: menu da gerência com Pátio agora, Triagem, Agenda, Empresas e Motoristas; `INICIO.manager = '/patio'`; `PERMITIDAS.manager`; `PAPEL_NOME.manager = 'Gerência'`;
- `Equipe.tsx`: nome do perfil na lista;
- `sheets.tsx`: gerência como opção no convite;
- `use-auth.tsx`: `UserRole` com `manager`.

**Edge Function** `admin-manage-internal` republicada — **versão 8**, ACTIVE, `verify_jwt: false`, aceitando `manager` no convite.

## O limite, e por que ele existe

A gerência **não** tem Equipe, Configurações nem tarifas. Equipe e Configurações são onde se muda nível e se desativa conta; tarifa é o preço do pátio. Deixar a gerência ali permitiria a um gerente rebaixar o próprio CEO — o mesmo furo que a v1.4 fechou no sistema de patrimônio. **Abrir a tarifa para a gerência é uma linha**, mas só com pedido explícito do Jean; a F2-020 foi aprovada com a tarifa na administração.

## Conta do Raysson

- **E-mail:** `rayson@comboiologistica.com.br` (o domínio `comboiologistica.com.br` tem MX ativo — recebe e-mail)
- **user_id:** `772725ef-f35c-4924-a2eb-bd2e481d05c9`
- **Papel:** gerência · **status:** ativa · **e-mail confirmado:** sim · **1 identidade**
- **Senha provisória:** entregue ao Jean na conversa, não neste repositório
- **Login provado:** HTTP 200 com `access_token`; na prévia entrou em `/patio` com Pátio, Triagem, Agenda, Empresas e Motoristas, sem Equipe e sem Configurações.

## Defeitos meus no caminho

1. **Conta criada por SQL nasceu com as colunas de token em `NULL`** e o GoTrue recusou com `Database error querying schema`. Corrigido com `''` em `confirmation_token`, `recovery_token`, `email_change`, `email_change_token_new`, `email_change_token_current`, `phone_change`, `phone_change_token` e `reauthentication_token`.
2. **Quebrei o `shell.tsx`** ao inserir o bloco da gerência: a lista de `PERMITIDAS` colou dentro de `MENUS` e o cabeçalho da logística duplicou; as duas primeiras tentativas de correção pioraram o arquivo. Resolvido com leitura integral e correção em duas edições, com o build provando cada passo. **Lição:** ao patchar lista dentro de objeto grande, ancorar no bloco completo e conferir o `fileErrors` a cada edição em vez de seguir emendando.
3. **SHA de pasta usado como SHA de arquivo** no primeiro envio ao GitHub — recusado pela API com `SHA mismatch`; corrigido lendo o SHA do arquivo.

## Provas

- build v0.0.134 e v0.0.135 verdes em setup, análise estática, build e integrações;
- migrações registradas em `schema_migrations`;
- `is_internal_active()` inclui gerência; zero gerentes antes, um depois;
- login HTTP 200 e navegação conferida na tela publicada;
- teste humano: **Jean, 22/12/2026 16:12**.

## Pendências

1. **Publicar em produção** — só com autorização do Jean.
2. **Site URL do Auth segue em `localhost`**: o e-mail de acesso é aceito pelo servidor, mas o link de definir senha não abre. Corrigir é no painel do Supabase (Raysson).
3. A gerência **ainda não libera isenção nem abono**: isso é a própria F2-021.
4. **`fase.md` e `changelog.md` ainda não têm esta nota**: os dois passam do limite do conector do GitHub (27 KB e 54 KB) e o `git push` local está sem credencial. O STATUS está atualizado. Quando houver credencial de git, a nota entra nos dois arquivos.
