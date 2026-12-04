# CASA — Contexto, ADRs, Specs, Automação

**Versão CASA:** 1.13 · **Status:** accepted (2026-11-29) · **Mantenedor:** atplus-digital/maicon

Padrão de workflow de engenharia desenhado para times onde agentes de IA (Claude Code, Cursor, Opencode, Codex e similares) operam como executores de primeira classe ao lado de humanos. Critério de design: **complexidade sustentada por automação é barata; complexidade sustentada por disciplina humana apodrece.** Tudo aqui é validado por ferramenta ou custa quase nada. O que dependeria de disciplina sem validação está no Apêndice A — entra quando o sintoma aparecer.

**Regra de promoção (cumprida em 2026-06-09):** o padrão só seria promovido depois que um repo-piloto passasse verde no `docs-check` — o console-platon passou (66 docs migrados, 0 erros) e o próprio `casa-standard` passou a operar sob o padrão. O princípio permanece para toda mudança futura: um padrão desmentido pela própria referência ensina o agente a desconfiar de todas as suas garantias.

---

## 1. Princípios

1. **Contexto causal > estado atual.** O agente precisa saber *por que* as coisas são como são. Decisões estruturais viram documento, e documentos se referenciam.
2. **Um fato mora num arquivo só.** Onde dois documentos tratam do mesmo assunto, um aponta para o outro — nunca copia. Multi-arquivo sem essa regra é multi-fonte-da-verdade, pior que arquivo gigante.
3. **DECISÃO ≠ ESTADO ATUAL.** Decisão é datada e imutável (ADR). Estado atual é mutável e vive em capítulo de contexto. Misturar os dois é o que gera emenda inline em ADR aceito.
4. **Critério de aceite é comando, não parágrafo.** O agente fecha o próprio loop.
5. **Repo limpo é parte do padrão.** Duplicados e artefatos de sync confundem o agente — um glob de specs que acha `0039-x.md` e `0039-x 2.md` pode pegar o errado. Higiene é gate de CI, não boa vontade.

---

## 2. Estrutura de repositório

```
AGENTS.md                  # ROUTER: alto-ROI transversal + mapa de contexto (§4)
CLAUDE.md                  # ponte de host: importa o router para o Claude Code (ADR-0009)
docs/
  context/                 # capítulos de ESTADO ATUAL, carga sob demanda (§4)
    INFRA.md  TESTS.md  CONVENTIONS.md  ...   # um assunto por arquivo
  adr/                     # DECISÕES — se houver decisão estrutural
  specs/                   # COMPORTAMENTO — se houver feature com contrato
  templates/               # cópias dos templates oficiais
  BACKLOG.md               # pendências + reservas de NNNN — se houver (§5)
scripts/
  docs-check               # valida frontmatter, grafo e higiene (§8)
  pre-commit               # gate local quando não há remote (§3)
<subdir>/AGENTS.md         # opcional: regras que só valem naquele pacote (§4)
.agents/skills/casa-*/     # adotante T1: o ciclo do §9 como Agent Skills, da toolchain (ADR-0017)
.claude/skills/casa-*/     # cópia idêntica para o Claude Code, que não lê .agents/ (ADR-0017)
```

`AGENTS.md` e o DoD executável existem **sempre**. O resto só existe quando algum gatilho disparar.

---

## 3. Dois níveis, dois gatilhos

Cada repo declara seu nível no `AGENTS.md`:

- **T0 — leve** (script, POC, ferramenta descartável): só `AGENTS.md` + DoD mínimo (build/teste verde).
- **T1 — padrão** (todo o resto): tudo deste documento, com `docs-check` em **gate automatizado** — CI quando o remote é de host com adaptador (hoje: GitHub); pre-commit hook nos demais casos — sem remote ou host sem adaptador, com aviso para integrar o `docs-check` ao CI do host (referência: `scripts/pre-commit`; decisão: ADR-0006 do `casa-standard`). Gate documental ("está no DoD do router") não conta: é disciplina, não automação.

Dentro de T1, o que escrever é decidido por **gatilho**:

| Aconteceu isto… | …então escreve |
|---|---|
| Decisão estrutural (escolha de backend, modelo de acoplamento, estratégia de falha parcial) | **ADR** |
| Feature com contrato observável (API, fluxo de usuário, casos de borda que importam) | **Spec** |

Nada disparou? Não escreve nada. Documento sem gatilho é ruído.

> Agrupamento de entregas (épicos, milestones, rastreio de implementação) **não é papel de documento CASA** — é papel do PR, do issue tracker e do commit. Entrega que atravessa várias Specs se rastreia pelo PR/tracker, não por um documento agregador.

---

## 4. Contexto em camadas

O contexto operacional é organizado por **custo de contexto**, não por assunto solto:

**Camada 1 — Router (`/AGENTS.md`, carga sempre, teto de ~150 linhas e ~16 KB).** Só o alto-ROI transversal: metadados CASA (`casa-repo-id`, `casa-tier`, `casa-version`, `casa-standard-ref`), contexto em 5 linhas, DoD global, comandos de validação/deploy, gotchas transversais, e o **Mapa de contexto** — um índice dos capítulos onde cada entrada diz *quando carregar* ("mexeu em migration → leia `docs/context/INFRA.md`"). Estourou o teto de ~150 linhas ou de ~16 KB (cerca de 4.000 tokens — poucas linhas muito longas custam o mesmo que muitas curtas), o conteúdo desce para um capítulo; o router fica com o ponteiro. Gotcha de uma feature só nunca começa no router: vai direto para o capítulo daquela feature (ADR-0020). Host de agente que não lê `AGENTS.md` (hoje: Claude Code) acessa o router pela **ponte** `CLAUDE.md` — arquivo mínimo com `@AGENTS.md` que o `casa-init` cria quando ausente e nunca sobrescreve (ADR-0009); instrução específica desse host entra na ponte, abaixo do import, nunca duplicando o router.

**Camada 2 — Capítulos (`docs/context/*.md`, carga sob demanda).** Um assunto por arquivo (INFRA, TESTS, SECURITY, CONVENTIONS…). Conteúdo **imperativo e atemporal**: "rode X", "NUNCA use Y", "o estado atual é Z". É aqui que mora o ESTADO ATUAL — o que tira dos ADRs a pressão de serem emendados. Alguns capítulos são **reconhecidos** pelo `docs-check`: declarar o ponteiro no router dispara um invariante de conteúdo (hoje só `TESTS.md` — exige um comando canônico de teste; §8). O conjunto é **fechado** e versionado — capítulo reconhecido novo entra por ADR no `casa-standard` (ADR-0008), nunca por validação que o repo adotante traz consigo. Todo capítulo aparece no Mapa de contexto do router: capítulo que o mapa não cita nunca é carregado, e o `docs-check` avisa (§8).

**Camada 3 — AGENTS.md aninhado (`<subdir>/AGENTS.md`, lazy nativo).** Regras que só valem num pacote (ex.: `supabase/AGENTS.md`). O agente carrega só ao tocar o subtree (nearest-wins).

Duas regras que sustentam o modelo:

- **Fato técnico (load-bearing; semântica verificada no Claude Code — nos demais agentes, trate o lazy-loading do aninhamento como melhor esforço até verificar):** `@import` inline **não** economiza contexto — expande tudo no launch. Só AGENTS.md aninhado abaixo do CWD é lazy de verdade. Portanto: **proibido** colar capítulo grande via `@import` no router; composição pesada = ponteiro + leitura sob demanda + aninhamento. (A ponte `CLAUDE.md` é a exceção deliberada: importa o router inteiro de propósito, porque router é carga-sempre — ADR-0009.)
- **Fronteira anti-duplicação:** capítulo = imperativo/atemporal; ADR/Spec = decisão/comportamento datado e versionado. Onde sobrepõe, o capítulo aponta ("modelo de integração: ver ADR-0032") — nunca copia o corpo.

---

## 5. As duas camadas documentais

```
ADR (decisão, o porquê)  →  Spec (comportamento, o quê)  →  código + CI (a entrega)
```

Spec cita os ADRs que a fundamentam e não os redefine. Arquivos em `docs/<camada>/NNNN-titulo-kebab.md`; numeração **local por repo e por camada**. Reserve o próximo `NNNN` no PR que cria o doc: `scripts/docs-reserve adr|spec "título"` calcula o número (arquivos + ledger), cria o doc do template e registra a reserva na tabela de `docs/BACKLOG.md` (ADR-0013) — é o ledger que evita dois PRs paralelos alocando o mesmo número (o `docs-check` rejeita id duplicado, mas só pós-merge; renumerar depois cascateia nos `builds-on`). Linha de reserva que o comando não lê é apontada, nunca ignorada; worktrees paralelas colidem no **conflito textual da tabela** no merge — sinal cedo, não lock. Referência cross-repo usa `repo:ADR-0032` com o `casa-repo-id` do router.

### 5.1 ADR — a decisão

Base MADR 4.0 completa: contexto, direcionadores, opções com prós/contras, decisão, consequências e **`## Confirmação`** — como verificar que a decisão está sendo respeitada na prática (comando, query, inspeção). É a seção que fecha o loop para o agente. O contexto nomeia o **problema observado** (incidente, bug, pedido) que força a decisão, e as opções consideradas sempre incluem a **menor mudança** que o resolveria, mesmo quando a escolhida é outra (ADR-0020). Status: `proposed → accepted → deprecated | superseded`.

Regras de imutabilidade, agora sem a pressão que as quebrava:

- ADR carrega **só a decisão datada**. Estado atual decorrente dela vive em capítulo de contexto, que aponta para o ADR. Mudou o estado, edita o capítulo — o ADR fica em paz.
- **Critério mecânico emenda-vs-supersessão:** num ADR já aceito, só o frontmatter e o bloco `VERDADE ATUAL` podem mudar — é exatamente o que o lint de imutabilidade (§8, item 6) deixa passar. Qualquer alteração do corpo — da correção de digitação/link à mudança de critério, escopo ou condição — exige ADR novo que supersede. Não existe "correção crítica" nem "fix cosmético" inline.
- ADR superado recebe no topo o bloco de no máximo 3 linhas — única edição substantiva permitida:

```
> ⚠️ VERDADE ATUAL: <o que ainda vale; o que foi revogado; ADR fonte atual>
```

O `docs-check` exige o bloco **real** (fora de comentário HTML — o exemplo do template não conta) em todo ADR `superseded`, e que `superseded-by` (escalar, sem auto-referência) resolva para outro ADR. Não se inventa em ADR: decisão de negócio não tomada vira item no issue tracker — ou, em repo sem tracker, em `docs/BACKLOG.md` (fora de `docs/context/`: backlog é pendência, não estado imperativo). Nunca vira ADR.

### 5.2 Spec — o comportamento e a entrega

Fluxo, contrato, casos de borda e DoD **antes** de implementar. Status: `draft → accepted → implemented → deprecated`.

- **Chega decidida:** o que não dá pra decidir vai para `## Questões em aberto` e **bloqueia** aquele ponto — o agente não improvisa sobre questão aberta.
- **Casos de borda** preferencialmente em EARS, agnóstico de stack: "QUANDO ⟨gatilho⟩ o sistema DEVE ⟨resposta⟩". Formato sugerido, não mandato.
- **DoD executável obrigatório** (§7). Sem ele, não sai de `draft`.
- **Fechamento:** na transição para `implemented`, no mesmo commit: `implemented-by` recebe os paths reais (código, migrations, functions); a seção `## Verificação` recebe a evidência do DoD (comandos rodados + resultado); gotchas descobertos vão para onde serão carregados — os transversais para o `AGENTS.md`, os de uma feature para o capítulo de contexto correspondente (ADR-0020); estado atual novo vai para o capítulo de contexto pertinente. O `docs-check` valida o lado-Spec do fechamento (`implemented-by` preenchido, `## Verificação` sem placeholder); a propagação de gotchas→router ou capítulo e estado→capítulo **não** é mecanizável e fica na revisão humana do PR — é o ponto mais frágil do ciclo.
- **Entrega incremental divide a spec — ou corta o escopo** (ADR-0012): cada incremento entregável vira uma spec com fechamento atômico próprio, ou o incremento sai do contrato (`## Fora do escopo` decidido + registro em backlog/tracker). Spec guarda-chuva meio-implementada — `implemented` com parcela pendente — não existe: "o que conta como pronto" nunca é interpretação. Ao dividir uma spec já aceita, a original vira `deprecated` (spec não usa `superseded-by`, §6) e as partes novas a citam em `builds-on`.
- **Feature com UI** (ADR-0014): a decisão estrutural — design system, tokens, estados obrigatórios (loading/empty/error) — é ADR do repo, uma vez, herdado via `builds-on`; o comportamento visual da feature entra como casos de borda EARS comuns ("QUANDO a lista está vazia, o sistema DEVE exibir empty-state com CTA"), sob a mesma regra de DoD do §7 — com comandos **reais do repo** (regressão visual/a11y quando a toolchain existir; nunca comando de exemplo que o repo não tem). O link de design vai no campo `design-ref` (§6) — referência **não-normativa**: código+snapshot ganham em divergência, e conferir a estética é `## Revisão humana`, não gate.
- Convenções compartilhadas entre specs moram em `docs/context/CONVENTIONS.md` (capítulo de leitura obrigatória, apontado pelo router) — não no README de specs.

---

## 6. Frontmatter — mínimo e derivado

**`id` e `title` não existem no frontmatter — são derivados.** O `id` vem da pasta + filename (`docs/adr/0032-dns.md` → `ADR-0032`); o `title` vem do primeiro `# H1` do corpo. Determinístico, impossível de divergir, menos campo manual.

```yaml
---
status: accepted             # vocabulário fechado por camada (§5)
date: 2026-06-09
builds-on: [ADR-0005]        # referências a montante
superseded-by: null          # ADRs apenas; escalar; aponta para o ADR que o substitui
implemented-by: []           # Specs: paths reais, preenchido no fechamento
---
```

O frontmatter aceita só o subconjunto YAML do exemplo — escalar, lista inline e lista em bloco (`- item`). O `docs-check` **rejeita com erro** qualquer outra sintaxe em vez de ignorá-la em silêncio.

O vocabulário de campos é **fechado**: `status`, `date`, `builds-on`, `superseded-by`, `implemented-by`, `deciders`, `design-ref`. Campo fora dele sai como **aviso** — extensão é permitida, mas deliberada: registre o campo novo num ADR do repo ou remova-o. Campo fantasma (presente no arquivo, ausente do grafo) não fica. `design-ref` (escalar; URL ou path relativo) aponta a referência de design **não-normativa** de uma spec com UI — código e snapshot ganham dela em divergência (ADR-0014); o campo é exportado ao `docs/index.json` e não tem validação de forma.

Os `README.md` das pastas de docs (tabela id/título/status) são **gerados** pelo `docs-check` — nunca editados à mão.

---

## 7. Definition of Done executável

Toda Spec (e o repo, via router) define o DoD como comandos com critério binário:

```markdown
## Definition of Done
​```bash
npm run typecheck          # exit 0
npm test -- --run dns      # 36/36 verdes
deno check supabase/functions/dns/
​```
```

Cada linha é executável no ambiente descrito no router; sucesso é exit code ou asserção no comentário. Linha parametrizada (ex.: `deno check functions/<fn>/`) declara como enumerar o parâmetro ("para cada Edge alterada") ou vem em forma de loop — placeholder sem regra de enumeração não é executável. O que exige olho humano vai para `## Revisão humana`, separado — o agente sabe o que está e o que não está no loop dele.

**O DoD fecha o loop da spec, não só o do repo** (ADR-0012): cada caso de borda enumerado deve ter linha de DoD — ou teste referenciado por ela — que o exercite; cite os números dos casos no comentário da linha (`npm test -- --run dns   # casos 1–4`). DoD cujos comandos são todos genéricos do repo (subconjunto do DoD global do router) é sinal de spec sem fechamento próprio — o gate fica verde com o contrato mentindo (foi exatamente assim que campos definidos em spec viraram configuração morta em adotante). O vínculo caso↔comando não é mecanizável e fica na **revisão humana do PR**, como a propagação do fechamento (§5.2). Vale para specs novas e tocadas.

---

## 8. docs-check — o que o CI valida

`scripts/docs-check` roda no gate automatizado de todo repo T1 (§3 — CI ou pre-commit hook). **Erro = exit 1 por padrão**; `--warn-only` imprime tudo e sai 0, e existe só para a janela de adoção (§10). A partir da 1.11 (ADR-0019), o inglês passa a ser o idioma canônico do produto, mas o `docs-check`, o `docs-reserve` e o `casa-init` aceitam **tanto** os marcadores estruturais canônicos em inglês (`How to validate (global repo DoD)`, `CURRENT TRUTH`, `Open questions`, `Verification`, `ADR Reservations` / `Spec Reservations`) **quanto** os marcadores em português da 1.0–1.10 — sem quebra para adotantes PT-BR.

1. **Router íntegro**: `AGENTS.md` existe, declara `casa-repo-id`, `casa-tier`, `casa-version` e `casa-standard-ref` (escalares, não vazios) em bloco `yaml`, tem `## How to validate (global repo DoD)` (ou `## Como validar (DoD global do repo)`) com ao menos uma linha executável, e os ponteiros `docs/context/*.md` do mapa — entre crases ou como alvo de link markdown — resolvem. Comentário HTML não conta como conteúdo (o exemplo do template não vale), como no H1 e no `CURRENT TRUTH` / `VERDADE ATUAL`. Placeholder no DoD global, e DoD global igual ao exemplo `npm` do template antigo, saem como **aviso**. Capítulo **reconhecido** declarado no mapa dispara, além da existência, um invariante de conteúdo — hoje `docs/context/TESTS.md` exige ao menos um comando canônico em bloco de código; comando placeholder sai como aviso (registry fechado, §4; estender = ADR no `casa-standard`). Acima de ~150 linhas ou do orçamento de ~16 KB sai como aviso (mova conteúdo para capítulo), e capítulo `docs/context/*.md` que o router não referencia sai como **aviso** — capítulo fora do mapa nunca é carregado (ADR-0020). `casa-version` divergente da versão de contrato da toolchain instalada sai como **aviso** nas duas direções — declaração atrás pede leitura do CHANGELOG e atualização deliberada da promessa; toolchain atrás pede `casa-init` de snapshot atual (ADR-0010).
2. **Frontmatter válido**: sintaxe dentro do subconjunto suportado (§6 — linha não reconhecida e chave duplicada são erro, nunca ignoradas), campos obrigatórios (`status`, `date`; escalares — vazio conta como ausente), data de calendário real em `AAAA-MM-DD`, vocabulário de status por camada, e vocabulário fechado de campos — campo desconhecido sai como aviso (§6).
3. **Derivação íntegra**: filename no padrão `NNNN-kebab.md`, H1 presente no corpo (após o frontmatter; comentário não conta), id único.
4. **Grafo íntegro**: `builds-on`/`superseded-by` resolvem (referência cross-repo vira aviso); sem auto-supersessão (auto-referência em `builds-on` sai como aviso); `superseded-by` só em ADR e apontando para ADR; ADR `superseded` tem o bloco `CURRENT TRUTH` (ou `VERDADE ATUAL`) real, fora de comentário. Spec `accepted` ou `implemented` cujo `builds-on` aponta para ADR local ainda `proposed` sai como **aviso**: o contrato foi aceito sobre uma decisão que ninguém aceitou (ADR-0021).
5. **Spec consistente**: `accepted`/`implemented` tem `## Definition of Done` com comando real e sem placeholder (trecho entre aspas ou crases é literal: `-t "renders <Button>"` não é placeholder; `<escopo>` solto é), não mantém checkbox aberto em `## Open questions` (`## Questões em aberto`); `implemented` tem `implemented-by` não-vazio, sem placeholder e apontando para paths existentes, além de `## Verification` (`## Verificação`) sem o placeholder — uma Spec só chega a `implemented` no commit de fechamento, onde esses campos são preenchidos.
6. **Imutabilidade de ADR (CI)**: com `--check-adr-immutability --base-ref <ref>` (no workflow: o branch de destino do PR; na fila de merge, a base do grupo; no push, o commit anterior — sem base comparável, como no primeiro push ou num force-push, o workflow avisa que a imutabilidade não foi verificada naquele evento), compara cada ADR aceito/superado/deprecated da **merge-base** com o estado atual, **pelo número** derivado — renomear o arquivo não esconde edição. Rejeita **qualquer mudança de corpo** (o lint não distingue cosmético de semântico — typo/link também conta), a **exclusão** do ADR e a **regressão de status** — o status só avança: `accepted` → `deprecated` ou `superseded`, `deprecated` → `superseded`. Continua permitido mudar o frontmatter e o primeiro bloco `CURRENT TRUTH` / `VERDADE ATUAL` do topo (antes da primeira seção); citação em outro lugar é corpo. Bloco editado precisa ter até 3 linhas; bloco mais longo que já existia na base é tolerado enquanto não for editado (o `docs-check` avisa).
7. **Higiene de árvore**: `.orig`, `conflicted copy` e `.DS_Store` sempre; cópia numerada (`x 2.md`, `x copy.md`, `x (1).md`) quando o original existe ao lado — em **todo o repo**: num repo git, o que o git versiona ou versionaria (arquivo excluído pelo `.gitignore` não entra em commit e não reprova); fora de git, varredura do disco. Nos dois casos, diretórios de dependência e build (`node_modules`, `.venv`, `vendor`, `dist`, `build` e afins) ficam de fora. No gate local, o `pre-commit` roda `docs-check --staged`, que valida o **index** — o que vai entrar no commit —, não a working tree. Backlog fora do lugar — arquivo `backlog.md` (qualquer case) em `docs/context/` — sai como **aviso** com instrução de migração para `docs/BACKLOG.md` (§5.1; ADR-0011).
8. **Índices frescos**: compara os READMEs gerados (e `docs/index.json`, se existir) com os commitados e **falha** se divergirem; `scripts/docs-check --emit-index` regenera.

---

## 9. Ciclo de vida de uma entrega

1. Surge a necessidade; gatilhos da §3 dizem o que escrever.
2. Decisão estrutural? **ADR** `proposed` → revisão → `accepted`. Estado atual decorrente vai para capítulo de contexto.
3. Contrato observável? **Spec** citando os ADRs, questões resolvidas ou registradas em aberto, DoD definido → `accepted`.
4. O agente lê o router, carrega os capítulos que o mapa indicar, abre ADRs/Specs do subgrafo, implementa.
5. Agente roda o DoD até verde.
6. Fechamento atômico em um commit: Spec `implemented` + `implemented-by` + `## Verificação`; gotchas → router (transversais) ou capítulo (de uma feature); estado novo → capítulo; READMEs regenerados.
7. CI roda o `docs-check`. Divergiu, não entra.

Em repo T1, o `casa-init` instala o ciclo como skills do agente (ADR-0017): `casa-explore` (passo 4), `casa-propose` (1–3), `casa-review` (revisão independente da proposta antes do aceite, nos passos 2–3), `casa-apply` (4–5), `casa-verify` (revisão do §7/§5.2 antes do fechamento) e `casa-close` (6). As skills apontam para este documento e para a toolchain, sem regra própria; `casa-review` e `casa-verify` são **assistivos, nunca gate** — o gate segue sendo `docs-check` + DoD, determinísticos, e o aceite segue sendo decisão humana (ADR-0021).

Escolha a skill de acordo com a tarefa e a etapa em que o trabalho está.

| O que você precisa fazer? | Use |
| --- | --- |
| Investigar a mudança e descobrir se ela pede ADR, Spec ou só código e testes | `casa-explore` |
| Redigir ou revisar o texto de uma ADR ou Spec para avaliação humana | `casa-propose` |
| Avaliar uma proposta de ADR ou Spec antes do aceite humano | `casa-review` |
| Implementar comportamento coberto por uma Spec aceita | `casa-apply` |
| Conferir as evidências da implementação em relação à Spec | `casa-verify` |
| Fechar uma Spec totalmente entregue, com DoD verde, e registrar as evidências | `casa-close` |

Comece por `casa-explore` quando o contexto ou o escopo estiverem indefinidos. Se a tarefa já indicar uma etapa posterior e os pré-requisitos dela estiverem atendidos, comece por essa etapa.

---

## 10. Governança, versão e adoção

O contrato do padrão é versionado por `casa-version` no router e resumido em `CHANGELOG.md`.
`casa-standard-ref` continua
registrando o snapshot da toolchain copiada pelo `casa-init`; `casa-version` registra qual
contrato normativo o repo adotante promete seguir. **A promessa é do repo** (ADR-0010): o
`casa-init` a insere no bootstrap e nunca a altera depois — atualizá-la é ato deliberado de
quem leu o `CHANGELOG` e verificou que o repo cumpre o contrato novo; o `docs-check` avisa
enquanto declaração e toolchain divergirem (§8, item 1). Mudança compatível incrementa a
versão menor; mudança incompatível exige ADR no `casa-standard`, nota de migração nesta
seção e janela explícita para repos adotantes. O mantenedor do padrão é `atplus-digital/maicon`;
mudança no padrão é PR com conversa e, quando altera comportamento do `docs-check`, atualiza
esta seção, a §8 e a implementação no mesmo PR.

**A infraestrutura entra por ferramenta, não por checklist**: `scripts/casa-init <destino>` (do repo `casa-standard`) instala e atualiza validador, templates, router (se ausente), a ponte `CLAUDE.md` (se ausente; ADR-0009), as skills do ciclo em T1 (ADR-0017), o gate do §3 e — em remote GitHub — o `casa-update-check` agendado (ADR-0016: detecção de contrato desatualizado **fora do gate**, com aviso mantido como issue no tracker) em qualquer estado de repo — vazio, novo, legado, com docs ADR/SDD pré-existentes. Aditivo e idempotente: nunca toca conteúdo do repo, e rodar de novo atualiza a toolchain (`casa-standard-ref` diz de qual snapshot ela veio; `casa-version` diz o contrato). Sem clonar: `curl -fsSL https://raw.githubusercontent.com/atplus-digital/casa-standard/main/install.sh | sh -s -- <destino>` baixa o repo num temporário e roda o mesmo `casa-init` (pinável com `… | CASA_REF=<tag|sha> sh -s -- <destino>` — a variável é do `sh`; prefixada ao `curl`, não chega ao instalador). Projeto **novo** termina aqui: nasce verde.

Para o trabalho cotidiano em **T0**, siga o `AGENTS.md` aplicável e o DoD local. Se faltar uma skill do ciclo em **T1**, consulte o §9 na versão fixada pelo repositório. Para restaurar as skills instaladas, rode o `casa-init` dessa mesma versão.

Repo **existente**: o `casa-init` instala a base e o `docs-check` relata o que falta; a migração de **conteúdo** exige julgamento e segue incremental, nesta ordem: (1) **limpar a árvore** — os duplicados saem antes de qualquer outra coisa, é o gate mais barato e de maior efeito; (2) preencher o `AGENTS.md` router (pode parar aqui em T0); (3) declarar o tier; (4) extrair capítulos de contexto do que hoje está espalhado (convenções do README de specs → `CONVENTIONS.md`); (5) frontmatter mínimo nos docs existentes — doc tocado, doc migrado; status legado migra pelo estado **real verificado** (spec só vira `implemented` se a implementação está no ar), nunca por rename mecânico; template antigo em pasta de docs vai para `docs/templates/`; referência a conceito fora do padrão ou vira campo registrado (ADR do repo, §6) ou é removida; ADRs já emendados inline ganham `CURRENT TRUTH` / `VERDADE ATUAL` apontando para a verdade, sem reescrever histórico; (6) `docs-check --warn-only` enquanto o repo ainda não passa limpo — assim que passar sem a flag, o gate vale imediatamente (o gate em si — CI ou hook — o `casa-init` já instalou).

O padrão vive num repo simples (`casa-standard`) com este documento, os templates, o `docs-check` e o `casa-init` de referência. Mudança é PR com conversa.

---

## Apêndice A — Extensões futuras (adotar quando o sintoma aparecer)

**A.1 Tiers granulares (T2/T3).** Revisão de par obrigatória em ADR, evidência anexada por log/CI. Sintoma: incidente ou auditoria que o T1 não teria prevenido.

**A.2 `docs/index.json` machine-readable.** Grafo completo como ponto de entrada do agente. Sintoma: repo passar de ~30 docs. O `docs-check --emit-index` já emite o arquivo.

**A.3 Verificação cross-repo do grafo.** Resolver `repo:ADR-0032` contra índices remotos ou um índice federado. Sintoma: decisões compartilhadas começarem a quebrar por rename/supersessão em outro repo.

**A.4 Releases assinadas e canal de distribuição alternativo.** Tags assinadas, changelog publicado e possivelmente `create-casa` via registry. Sintoma: adoção fora do círculo interno ou auditoria exigindo proveniência formal.

**A.5 Cadência de atualização de adotantes.** Detecção de atraso **absoluto** está fora do alcance de qualquer check local por decisão (ADR-0010: sem rede no gate). Para remote GitHub, a metade "verificação externa ao gate" está paga: o `casa-init` instala o `casa-update-check` agendado (ADR-0016, SPEC-0008), que mantém uma issue de aviso enquanto o contrato declarado estiver atrás do vigente. O que resta em processo: host sem adaptador, e repo que nunca rodou `casa-init` nem uma vez — sintoma: adotante ≥2 minors atrás gerando migração custosa ou incidente de contrato.

---

## Anexos deste pacote

- `docs/templates/AGENTS.template.md` — router com mapa de contexto
- `docs/templates/CLAUDE.template.md` — ponte de host para o Claude Code (§4; ADR-0009)
- `docs/templates/adr.template.md` — MADR 4.0 + Confirmação + CURRENT TRUTH
- `docs/templates/spec.template.md` — Spec com DoD, EARS e fechamento (Verification)
- `docs/templates/context.TESTS.template.md` — capítulo de contexto reconhecido (TESTS; §4/§8)
- `docs/templates/skills/casa-*/SKILL.md` — o ciclo do §9 como Agent Skills (ADR-0017, SPEC-0010)
- `scripts/docs-check` — valida frontmatter, grafo e higiene; regenera índices (§8)
- `scripts/docs-reserve` — reserva NNNN e cria ADR/Spec do template (§5; ADR-0013, SPEC-0007)
- `scripts/test-docs-check` — cenários de regressão do validador (SPEC-0003)
- `scripts/test-docs-reserve` — cenários da reserva (SPEC-0007)
- `scripts/pre-commit` — gate local de referência para repo sem remote (§3)
- `scripts/casa-init` — instala/atualiza a infraestrutura CASA num repo adotante (§10; testado por `scripts/test-casa-init` no CI)
- `scripts/casa-update-check` — mantém a issue de contrato desatualizado (A.5; ADR-0016, SPEC-0008; testado por `scripts/test-update-check`)
- `install.sh` — bootstrap via curl|sh, sem clone (§10; testado por `scripts/test-install` no CI)
- `docs/templates/docs-check.workflow.yml` — workflow de CI distribuído pelo `casa-init`
- `docs/templates/casa-update-check.workflow.yml` — workflow agendado do update-check (ADR-0016)
- `scripts/build-site` — compila o site estático bilíngue das fontes canônicas (ADR-0018, ADR-0019, SPEC-0011, SPEC-0012; testado por `scripts/test-site` no CI)
