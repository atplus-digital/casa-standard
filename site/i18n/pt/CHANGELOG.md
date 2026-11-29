# Changelog

## CASA 1.13 — 2026-11-29

- **O `casa-explore` mapeia sobre base fixada e por conteúdo** (ADR-0021, SPEC-0014): faz fetch e
  anota o commit do ramo padrão, busca no corpo de ADRs e Specs os nomes que a tarefa toca, para de
  subir pelo `builds-on` nas restrições aceitas, percorre um checklist de impacto (quem chama, telas
  usadas por pessoas, exclusão de dados, testes que travam o contrato, infraestrutura), roda o
  comportamento atual quando é barato e devolve fatos do código com `caminho:linha`, uma medição de
  base e as perguntas para o dono.
- **A `casa-propose` lista as decisões do dono e pede revisão independente:** toda escolha de
  produto ou negócio de que a proposta depende vira pergunta em aberto com recomendação, e a
  `casa-review` roda antes de pedir o aceite: em contexto novo para ADR, vários documentos ou Spec
  que muda contrato público, e na mesma sessão (marcada como não independente) para uma Spec
  pequena e isolada.
- **Escopo, aceite e evidência de runtime nas skills de entrega** (#43): o `casa-explore` aponta o
  caso da Spec existente ou o documento a propor e reavalia isso quando o escopo cresce; a
  `casa-propose` mantém caso de borda novo na Spec e liga a promoção para `accepted` à revisão
  humana daquela versão; a `casa-apply` confere se o texto que implementa é o aceito; a
  `casa-verify` e a `casa-close` registram o runtime testado e a evidência por plataforma.
  `evals/skill-handoffs.md` traz uma avaliação pareada de decisões, fora do CI.
- **Nova skill assistiva `casa-review`:** revisa a proposta contra o código do ramo padrão atual em
  quatro lentes (fatos, viabilidade, impacto colateral, prontidão), registra achados com evidência
  e gravidade e dá um parecer que nunca diz "aprovado". Nunca é gate.
- **Spec aceita sobre ADR proposta é sinalizada:** o `docs-check` avisa quando uma Spec `accepted`
  ou `implemented` se apoia numa ADR local ainda `proposed`. Avisos, redação e uma skill nova:
  evolução minor compatível.

## CASA 1.12 — 2026-11-27

- **O orçamento do router também é medido em bytes** (ADR-0020, SPEC-0013): o `docs-check` avisa
  quando o `AGENTS.md` passa de ~16 KB, além do teto de ~150 linhas. Um router feito de poucas
  linhas muito longas passava no teto de linhas custando várias vezes mais tokens.
- **Gotcha de feature mora em capítulo:** no fechamento, os gotchas transversais vão para o router
  e os de uma feature vão para o capítulo `docs/context/` correspondente (`casa-close`, §5.2, §9 e
  o template do router).
- **Capítulo fora do mapa é sinalizado:** o `docs-check` avisa sobre capítulo `docs/context/*.md`
  que o router não referencia, porque nenhum agente o carregaria.
- **A proposta nomeia o problema e a menor mudança:** o template de ADR e a `casa-propose` pedem o
  problema observado e listam sempre a menor mudança entre as opções; o template de Spec ganha a
  seção `## Out of scope` que o §5.2 já prescrevia; a `casa-propose` pede que afirmações sobre
  código existente citem um caminho que o autor abriu. Só avisos e redação: evolução minor
  compatível.

## CASA 1.11 — 2026-11-19

- **Inglês como idioma canônico do produto; compatibilidade total com adotantes em português**
  (ADR-0019, SPEC-0012): `STANDARD.md`, `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, todos
  os templates (`docs/templates/*`, incluindo as 5 skills `casa-*`) e scripts da toolchain
  (`docs-check`, `casa-init`, `docs-reserve`, `casa-update-check`, `pre-commit`, `install.sh`)
  passam a ter o inglês como fonte canônica.
- **Compatibilidade retroativa bilíngue na toolchain:** `docs-check`, `docs-reserve` e
  `casa-init` continuam aceitando todos os marcadores estruturais em português do CASA 1.0–1.10
  (`## Como validar (DoD global do repo)`, `> ⚠️ VERDADE ATUAL`, `## Questões em aberto`,
  `## Verificação`, `AAAA-MM-DD`, `(preencher no fechamento)`, `## Reservas ADR` /
  `## Reservas Spec` e cabeçalhos antigos do `pre-commit`). Repositórios em português seguem
  verdes sem reescrever ADRs ou Specs aceitos; rode `python3 scripts/docs-check --emit-index`
  uma vez após atualizar a toolchain para atualizar o cabeçalho gerado dos `README.md`.
- **Site oficial bilíngue (`/` EN + `/pt/` PT-BR):** o `scripts/build-site` passa a publicar o
  inglês na raiz (`/`) e o português completo em `/pt/`, com seletor de idioma página-a-página,
  tags `hreflang`, índices de busca por idioma, traduções de apresentação em `site/i18n/`
  (preservando os ADRs históricos em português intocados no git) e testes de paridade no
  `scripts/test-site`. Mudança compatível.

## CASA 1.10 — 2026-11-18

- O `casa-init` instala, em repo T1, as skills `casa-explore`, `casa-propose`,
  `casa-apply`, `casa-verify` e `casa-close` em `.agents/skills/` e `.claude/skills/`
  (formato aberto Agent Skills; ADR-0017, SPEC-0010): o ciclo do §9 vira procedimento que o
  agente executa, com links cravados no `casa-standard-ref` do adotante. O `casa-verify`
  audita caso de borda × teste ("em que situação este teste passaria com a entrega
  quebrada?") — assistivo, nunca gate. Mudança compatível.

## CASA 1.9 — 2026-11-18

Gate confiável (SPEC-0009): a toolchain passa a cumprir o que o STANDARD prometia e fecha
casos em que o gate ficava verde com a garantia falsa — ou instalava um hook que o git
nunca executa. Mudança compatível.

**Migração** — rode o `casa-init` de novo e então:
1. compare o seu `.github/workflows/docs-check.yml` com `docs/templates/docs-check.workflow.yml`
   e incorpore a base de comparação por evento, o `merge_group` e as `permissions` — o
   `casa-init` avisa a divergência, mas nunca sobrescreve o workflow (repo com `master`: sem
   isso, o PR compara com um `origin/main` que não existe);
2. marque o check `docs-check` como obrigatório na proteção do branch padrão;
3. corrija os erros que o `docs-check` novo revelar e atualize `casa-version: 1.9`.

- **Imutabilidade de ADR** sem brechas: compara pelo número contra a merge-base (renomear não
  esconde edição), exclusão de ADR aceito e regressão de status são erro; o primeiro bloco
  `VERDADE ATUAL` do topo é isento, e bloco editado precisa ter até 3 linhas (bloco antigo
  maior é tolerado enquanto não for editado).
- **Gate local**: o `pre-commit` valida o index (`docs-check --staged`, lido da árvore que o
  commit gravaria); checkout com validador antigo roda no modo dele em vez de bloquear; o
  `casa-init` instala no diretório de hooks do próprio repo (`core.hooksPath` local,
  worktree), nunca num `hooksPath` global nem no repo pai de uma subpasta, e atualiza hook
  CASA de versão anterior em vez de tratá-lo como alheio.
- **Workflow**: base por evento (PR, fila de merge, push), `merge_group`,
  `permissions: contents: read`; o `casa-init` usa o branch padrão real.
- **Router**: comentário HTML não conta como DoD/comando; link markdown também é ponteiro;
  o template nasce com `python3 scripts/docs-check` no DoD.
- **Frontmatter**: chave duplicada, status vazio e status em lista são erro (antes: silêncio
  ou traceback); `<Tag>` entre aspas não é placeholder.
- **Higiene** segue o git: arquivo ignorado pelo `.gitignore` não reprova.
- `docs-reserve spec` volta a pôr o título no H1 (quebrado desde a 1.7);
  `casa-update-check` opera no root lido e não cria issue duplicada quando a consulta falha;
  a pinagem documentada passa `CASA_REF` ao `sh`.
- **Proibições novas desta versão saem como AVISO** (viram erro numa versão futura):
  placeholder no DoD global e no `TESTS.md`, `builds-on` apontando para o próprio doc. Erros
  que podem aparecer num repo que não mudou — chave duplicada, ponteiro quebrado em link,
  DoD só em comentário — eram proibidos desde antes (§6, §8.1): são problemas reais.

## CASA 1.8 — 2026-07-06

- **Detecção agendada de contrato desatualizado, fora do gate** (ADR-0016, SPEC-0008):
  novo `scripts/casa-update-check` + workflow cron semanal, distribuídos pelo `casa-init`
  a remotes GitHub (adaptador por host, ADR-0006). Mantém **uma issue** com label
  `casa-update` no tracker do repo — criada quando o contrato declarado fica atrás do
  vigente, editada enquanto durar, fechada sozinha quando o repo alcança.
- Regras duras: exit 0 sempre que o mundo externo falhar (rede, versões ilegíveis) — o
  job nunca fica vermelho; comparação por versão de contrato, nunca por SHA; rede no
  `docs-check`/gate continua proibida (ADR-0010).
- A.5 atualizado: a metade "verificação externa ao gate" está paga para GitHub; resto
  segue processo.

## CASA 1.7 — 2026-07-05

- **UI tem endereço no método** (ADR-0014): decisão estrutural (design system, tokens,
  estados obrigatórios) → ADR do repo, uma vez; comportamento visual da feature → casos de
  borda EARS comuns na Spec, sob a regra de DoD do §7 (comandos reais do repo — nunca
  exemplo fictício); estética → `## Revisão humana`. Sem quinto pilar, sem template novo.
- **`design-ref` entra no vocabulário fechado central** (§6): escalar, URL ou path
  relativo, **não-normativo** (código+snapshot ganham em divergência), exportado ao
  `docs/index.json`, sem validação de forma. Bloco de orientação de UI no
  `spec.template.md`.

## CASA 1.6 — 2026-07-05

- **Novo `scripts/docs-reserve`** (ADR-0013, SPEC-0007): reserva o próximo `NNNN` e cria a
  ADR/Spec do template (data de hoje, H1 = título, slug ASCII), registrando a reserva no
  ledger. Distribuído pela toolchain do `casa-init`.
- O ledger (`docs/BACKLOG.md`) ganha formato de tabela por seção (`## Reservas ADR` /
  `## Reservas Spec`, `| NNNN | título | data | situação |`) — o formato que os adotantes
  já praticavam; primeira célula com prefixo (`ADR-NNNN`) também é aceita. Linha ilegível
  na seção é **apontada**, nunca lida em silêncio. A linha "Próximo livre" morre.
- O comando recusa operar com backlog em `docs/context/` (ADR-0011) — não cria segundo
  ledger — e não coordena worktrees paralelas (escopo honesto: a proteção é o conflito
  textual da tabela no merge).
- `CONTRIBUTING.md` e §5 recomendam o comando; reserva manual continua válida.

## CASA 1.5 — 2026-07-05

- **§7: o DoD fecha o loop da spec, não só o do repo** (ADR-0012): cada caso de borda
  enumerado exige linha de DoD ou teste que o exercite (números citados no comentário);
  DoD subconjunto do DoD global é sinal de spec sem fechamento próprio. Verificação humana
  do PR — a heurística mecânica foi avaliada e rejeitada por falso-positivo no
  repo-referência (registrada como extensão futura na issue #16).
- **§5.2: entrega incremental divide a spec ou corta o escopo** (ADR-0012): spec
  guarda-chuva meio-implementada não existe; ao dividir, a original vira `deprecated`.
- Aplicabilidade: specs novas e tocadas. Doc-only — o `docs-check` não muda (só o bump de
  `CONTRACT_VERSION`/`CASA_VERSION`).

## CASA 1.4 — 2026-07-05

- **`casa-version` é promessa do repo** (ADR-0010): o `casa-init` deixa de re-carimbá-la em
  router existente (insere apenas se ausente; downgrade automático deixa de existir).
  Atualizar a declaração é ato deliberado, com CHANGELOG lido.
- O `docs-check` ganha `CONTRACT_VERSION` e **avisa** quando a declaração do router diverge
  da toolchain instalada — nas duas direções (SPEC-0006). Aviso, nunca erro.
- O `docs-check` **avisa** quando existe `backlog.md` (qualquer case) em `docs/context/` —
  mecaniza a Confirmação do ADR-0002 (ADR-0011); mover para `docs/BACKLOG.md`.
- Fixtures das suítes de teste passam a derivar a versão das constantes dos scripts.
- Apêndice A.5 registra a dívida de cadência de atualização de adotantes.

## CASA 1.3 — 2026-07-05

- O `casa-init` cria, quando ausente, a **ponte `CLAUDE.md`** (`@AGENTS.md`): o Claude Code
  não lê `AGENTS.md`, e sem a ponte o router fica invisível para ele (ADR-0009, SPEC-0005).
- `CLAUDE.md` existente é identidade do repo — nunca sobrescrito; sem `@AGENTS.md` no corpo,
  o `casa-init` emite AVISO. Pontes por host formam conjunto **fechado** no `casa-init`
  (hoje: só Claude Code); host novo entra por ADR.
- Novo template distribuído: `docs/templates/CLAUDE.template.md`.
- Mudança compatível; o `docs-check` não muda — a ponte não é validada pelo gate (contrato
  agnóstico de host; restaurá-la é papel do `casa-init`).

## CASA 1.2 — 2026-06-20

- Introduz **capítulos de contexto reconhecidos** (registry fechado): declarar o ponteiro
  no router dispara um invariante de conteúdo que mora no `docs-check` (ADR-0008, SPEC-0004).
- Primeiro membro: `docs/context/TESTS.md` declarado exige ao menos um comando canônico.
- Adiciona o template `docs/templates/context.TESTS.template.md`, distribuído pelo `casa-init`.
- Mudança compatível: o gatilho é a **declaração no router**, nunca a presença do arquivo;
  a regra é central e versionada — repo adotante nunca traz a própria validação.

## CASA 1.1 — 2026-06-13

- Define mantenedor do padrão: atplus-digital/maicon.
- Adiciona `casa-version` ao router para separar contrato CASA de snapshot da toolchain.
- Valida metadados mínimos do `AGENTS.md`, DoD global e ponteiros de contexto.
- Endurece Specs `accepted`/`implemented`: sem questões abertas, DoD sem placeholder e
  `implemented-by` apontando para paths existentes.
- Adiciona lint de imutabilidade de ADR aceito para CI.

## CASA 1.0 — 2026-06-09

- Promove o CASA após piloto verde no `docs-check`.
- Estabelece router, ADRs, Specs, automação, `casa-init` e bootstrap `install.sh`.
