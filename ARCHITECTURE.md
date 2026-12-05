# ARCHITECTURE.md

> Documentação de alto nível da arquitetura deste vault Obsidian.
> Este arquivo descreve **como** o vault é organizado, **não o que** ele contém.
> Para regras de privacidade aplicadas a este documento, ver [`CLAUDE.md`](CLAUDE.md) desta pasta.

---

## 1. Propósito

Este vault funciona como **memória persistente** dos agentes assistentes (Claude Code e Antigravity CLI, que leem o mesmo contexto e as mesmas skills) e como sistema de pensamento e referência integrado, em português, para projetos pessoais e profissionais. Os objetivos são:

- Capturar informação rapidamente, em múltiplos canais.
- Reduzir fricção entre captura, revisão e arquivamento.
- Manter contexto reutilizável entre sessões com agentes, independentemente de qual CLI está em uso.
- Servir de base para automações de manutenção (logs diários, agregação de períodos, validação de metadados).

---

## 2. Taxonomia de pastas

A estrutura combina **prefixos numéricos `NN_NOME`** para ordenação determinística e uma adaptação do método **PARA** para a área de trabalho ativo:

```
vault/
├── 00_SISTEMA/                            # meta: documentação, templates, scripts, views e anexos
│   ├── 00_DOCUMENTACOES/
│   │   ├── 01_VAULT/
│   │   │   ├── PUBLICO/                   # esta pasta — espelhada em repo público
│   │   │   │   ├── README.md
│   │   │   │   ├── ARCHITECTURE.md
│   │   │   │   └── CLAUDE.md
│   │   │   └── PRIVADO/                   # documentação e prompts internos
│   │   └── 02_SISTEMA/                    # docs modulares de referência lidos sob demanda pelos agentes
│   ├── 01_TEMPLATES/                      # templates do Obsidian (Templater, {{VAR}}, Web Clipper JSON)
│   ├── 02_SCRIPTS/                        # scripts Python e shell de manutenção
│   │   ├── TESTS/                         # suíte automatizada isolada (nunca toca o vault real)
│   │   └── LEGADO/                        # utilitários históricos de importação/correção pontual
│   ├── 03_ANEXOS/                         # binários (Canvas, Excalidraw, PDFs, áudios)
│   ├── 04_ESTADO/SESSOES/                 # sessões de agente ATIVAS (um JSON por sessão; auto-gerado, não editar)
│   └── 05_VIEWS/                          # views DataviewJS reutilizáveis (painel-contexto, central-tarefas)
├── 10_CALENDARIO/                         # notas periódicas
│   ├── 01_DAILY/                          # YYYY/MM/YYYY-MM-DD.md
│   ├── 02_WEEKLY/                         # YYYY/YYYY-Www.md
│   ├── 03_MONTHLY/                        # YYYY/YYYY-MM.md
│   └── 04_YEARLY/                         # YYYY.md
├── 20_PROJETOS/                           # esforços com objetivo definido
│   ├── PESSOAL/<slug>/
│   ├── PROFISSIONAL/<slug>/
│   └── ARQUIVADOS/<categoria>/<YYYY>/<slug>/
├── 30_AREAS/                              # responsabilidades contínuas (sem data de fim)
│   ├── CARREIRA/                          # desenvolvimento profissional contínuo
│   │   └── CONCURSOS/                     # preparação para concursos (convenção de nomes própria — §3)
│   ├── FAMILIA/                           # contexto familiar (conteúdo de terceiros — sempre privado)
│   ├── FINANCAS/                          # planejamento financeiro
│   ├── HOME/                              # manutenção, reparos e organização da casa
│   ├── SAUDE/                             # métricas, exames, rotinas, análises
│   └── VAULT/                             # meta-manutenção do vault (sessões, tarefas, decisões, pesquisas)
├── 40_RECURSOS/                           # referências, biblioteca, material durável
│   ├── LEGADO/                            # destino de importações de outros sistemas
│   ├── LIVROS/                            # biblioteca de PDFs, subpastas por matéria
│   └── TI/                                # referências técnicas
├── 99_INBOX/                              # captura crua, antes da triagem
├── MOC-inicio.md                          # índice geral do vault
├── TAREFAS.md                             # Central de Tarefas nativa (§8.5)
├── BASE-home.base                         # base do plugin Bases (§7)
├── .claude/                               # CLAUDE.md do vault, skills locais e subagents (Claude Code)
├── .agents/                               # camada do Antigravity CLI: rule always_on, skills.json, custom agents (§7)
└── .vault-locks/                          # travas de escrita por máquina (dotfile; fora do Sync — §9)
```

**Justificativas:**

- Prefixos numéricos garantem ordenação previsível em qualquer cliente que liste alfabeticamente.
- `00_SISTEMA/` agrega o que é "sobre o vault" e separa visualmente do conteúdo de trabalho.
- Separação `20_PROJETOS/` / `30_AREAS/` segue PARA: projetos têm objetivo e fim; áreas, não.
- `99_INBOX/` único centraliza captura — toda entrada não classificada cai aqui antes de ser triada.
- Projetos arquivados são **movidos**, nunca apagados, e ganham um sufixo de ano para preservar o histórico.

---

## 3. Convenções de nomeação

### Pastas de sistema e de conteúdo

Padrão `NN_NOME` em caixa alta com underscore para o primeiro nível (`00_SISTEMA`, `10_CALENDARIO`, `20_PROJETOS`, `30_AREAS`, `40_RECURSOS`, `99_INBOX`). Subpastas dentro de cada categoria também seguem o padrão `NN_NOME`. Pastas de projeto usam `NN_slug-em-kebab-case` dentro de `20_PROJETOS/<categoria>/`.

**Subdiretórios estruturais — UPPERCASE obrigatório.** Todos os subdiretórios dentro de `00_SISTEMA`, `10_CALENDARIO`, `20_PROJETOS`, `30_AREAS`, `40_RECURSOS` e `99_INBOX` devem ser criados em caixa alta, com duas exceções: (1) slugs de projeto (ex. fictício: `01_exemplo-projeto`) permanecem lowercase, pois são usados como tags e no campo `projeto:` do frontmatter — convenção de tags exige lowercase; (2) `40_RECURSOS/LEGADO/` e seus subdiretórios são isentos (conteúdo histórico importado). Subdiretórios estruturais típicos: `SESSOES/`, `DECISOES/`, `TAREFAS/`, `PESQUISAS/`, `DOCUMENTACOES/`, `AUDITORIAS/`, `CONTROLES/`.

**Exceção — árvore de concursos.** `30_AREAS/CARREIRA/CONCURSOS/<ORGAO>_<ANO>[_PREVISTO]/` segue convenção própria, mantida por automação externa ao vault: estágios numerados em `NN-NOME` (hífen, não underscore), pastas especiais com prefixo `_` para conteúdo compartilhado entre cargos, sufixo `_PREVISTO` quando ainda não há edital publicado, e subpastas de conteúdo em lowercase. A regra UPPERCASE não se aplica nesse subtree — normalizá-lo à mão quebra a automação que mantém a árvore.

### Notas periódicas

| Tipo    | Caminho                              | Padrão            |
|---------|--------------------------------------|-------------------|
| Daily   | `10_CALENDARIO/01_DAILY/YYYY/MM/`    | `YYYY-MM-DD.md`   |
| Weekly  | `10_CALENDARIO/02_WEEKLY/YYYY/`      | `YYYY-Www.md`     |
| Monthly | `10_CALENDARIO/03_MONTHLY/YYYY/`     | `YYYY-MM.md`      |
| Yearly  | `10_CALENDARIO/04_YEARLY/`           | `YYYY.md`         |

### Notas de sessão

- **Sessão de manutenção do vault:** `30_AREAS/VAULT/SESSOES/YYYY-MM-DD-slug.md`.
- **Sessão de projeto técnico:** `20_PROJETOS/<categoria>/<slug>/SESSOES/YYYY-MM-DD-slug.md`. Cada projeto também possui um arquivo-índice `_PROJETO.md` na raiz da pasta, que carrega contexto do projeto para o agente.

### Particionamento por ano/mês em subpastas de alta volumetria

Subpastas de área que recebem uma nota por dia (ou frequência similar) seguem o padrão `YYYY/MM/<nota>.md`, espelhando o agrupamento usado em `10_CALENDARIO/01_DAILY/`. O propósito é evitar diretórios planos com milhares de arquivos e tornar a navegação cronológica explícita. Aplicável a qualquer subpasta cuja cardinalidade cresça por dia — exemplos vigentes incluem subpastas de métricas longitudinais na área de saúde.

### Slugs

- Kebab-case ASCII puro, sem caracteres reservados (`/ \ : * ? " < > |`).
- Exemplo *fictício*: `2025-03-14-revisao-trimestral.md`.

---

## 4. Frontmatter

Toda nota processada pelo Claude Code recebe ou preserva frontmatter YAML mínimo:

```yaml
---
# valores fictícios (ilustrativos)
data: 2025-03-14
data_atualizacao: 2025-03-14 09:30
tipo: daily | weekly | monthly | yearly | projeto | sessao | sessao-vault |
      decisao | pesquisa | tarefa | saude | analise-saude | legado |
      webclipper | moc | documentacao | auditoria | referencia | nota
status: ideia | pendente | planejamento | execucao | pausado | revisar |
        vigente | proposto | decidido | superado | concluido | arquivado
tags: []
---
```

**Matriz canônica `tipo × status` (fechada, masculino/neutro, sem sinônimos):**

| `tipo` | Status permitidos | Default |
|---|---|---|
| `tarefa` | `pendente`, `execucao`, `concluido`, `arquivado` | `pendente` |
| `decisao` | `proposto`, `decidido`, `superado`, `arquivado` | `decidido` |
| `pesquisa` | `revisar`, `concluido`, `superado`, `arquivado` | `revisar` |
| `documentacao` | `revisar`, `vigente`, `superado`, `arquivado` | `vigente` |
| `auditoria` | `revisar`, `concluido`, `arquivado` | `concluido` |
| `projeto` | `ideia`, `planejamento`, `execucao`, `pausado`, `concluido`, `arquivado` | `planejamento` |
| `moc` | `vigente`, `pausado`, `arquivado` | `vigente` |
| `sessao` / `sessao-vault` | `concluido` | `concluido` |
| `nota` / `referencia` / `webclipper` / `troubleshooting` / `poc` / `snippet` | `revisar`, `vigente`, `concluido`, `arquivado` | `revisar` |
| `daily` / `weekly` / `monthly` / `yearly` | *(sem campo `status`)* | — |

**Campos por tipo de nota:**

- **Daily:** acrescenta `dia_semana`.
- **Sessão de projeto e notas criadas durante sessões:** acrescentam `hora` (usada por `itens_hoje.py --apos` para listar itens criados na sessão), `session_id`, `branch`, `mensagens`, `projeto: <slug>`.
- **Notas dentro de `20_PROJETOS/...`:** **obrigatoriamente** `projeto: <slug>` no frontmatter. Slug = nome da pasta mais profunda do projeto. Tarefas inline (checkbox) usam as tags `#projeto/<slug>` + `#tipo/tarefa`. A tag `#projeto/<slug>` é obrigatória em toda tarefa inline, inclusive quando a tarefa já está dentro do path natural do projeto — requisito do `group by function` nas queries de MOC.
- **Arquivo-índice `_PROJETO.md`:** além dos campos comuns, carrega `painel: v1`, `estado`, `proximo_marco`, `ultima_sessao` (estado vivo lido no arranque da sessão), `repo_local` (caminho absoluto do repositório no FS local), `repo_git` (URL HTTPS do remote git, vazia quando não houver `.git` ou remote configurado), `claude_context` (caminho do `.claude/CLAUDE.md` do repositório) e `aliases: [<slug>]`. Projetos em `execucao` mantêm também uma seção `## Arquitetura` com diagrama Mermaid conciso (descontado do teto de linhas do painel). Projetos só-vault podem ter os campos de repo vazios. O alias é o que permite referenciar o hub como `[[<slug>]]` a partir de qualquer nota do projeto — é o mecanismo que liga sessões, decisões e tarefas ao hub sem caminho absoluto; um hub sem alias deixa todos esses links sem resolver. Emitido pelo template desde 2026-08-12.
- **Notas dentro de `30_AREAS/...`:** **obrigatoriamente** `area: <slug>` no frontmatter. Slug = nome da subpasta de área em minúsculas (ex.: `area: saude`, `area: vault`). Regra simétrica à de `projeto: <slug>`; aplica-se a notas operacionais (tarefas, decisões, pesquisas) dentro da área. Tarefas inline dentro de `30_AREAS/` usam `#area/<slug>` — mesma obrigatoriedade da regra de `20_PROJETOS/`. MOCs e sub-MOCs auto-gerados ficam isentos.
- **Pesquisa:** acrescenta `notebook_id`, `fontes`.
- **Saúde:** notas da área de saúde possuem campos numéricos para acompanhamento longitudinal (métricas físicas, sinais vitais, atividade). Os campos específicos não aparecem nesta documentação por convenção de privacidade.

**Proveniência de IA.** Toda nota criada por script registra qual agente a produziu: `engine` (`claude-code`, `antigravity`, `automacao`, ...), `modelo` (id do modelo vivo — **vazio quando desconhecido**), `engine_versao`, `session_id` (o mesmo id do registro de sessões ativas em `00_SISTEMA/04_ESTADO/SESSOES/`) e `host` (máquina que gerou a nota). Os valores são detectados exclusivamente a partir do ambiente do processo (sem arquivos `.env`): o caminho do vault vem de `$VAULT_ROOT` ou da posição do script (fail-closed em caso de divergência), `host` vem de `$VAULT_HOST` com fallback para o hostname da máquina, e o modelo só existe via cache alimentado pela statusLine do Claude Code, porque nenhum CLI o expõe em variável de ambiente. Em jobs determinísticos sem LLM, `VAULT_ENGINE=automacao` evita registrar `desconhecido` e grava `engine: automacao` (`origem/automacao`); o script `nota_nova.py` também grava proveniência (`engine`, `host`) e aceita o corpo via flag ou stdin (`--corpo` / `--corpo-arquivo -`) para criação atômica em uma única etapa. Campo vazio é proposital: melhor vazio que um chute gravado como fato. A tag `origem/<engine>` espelha `engine` e nunca é escrita fixa em template ou script.

**Princípio:** o frontmatter é a fonte de queries (Dataview, Tasks, Bases, Charts). Tags hierárquicas servem para filtragem visual; valores únicos por nota ficam no frontmatter, sem duplicação.

---

## 5. Fluxos de captura

```
                                       ┌──────────────────────────┐
                                       │  Editor Obsidian         │
                                       └─────────────┬────────────┘
                                                     │
                                       ┌──────────────────────────┐
                                       │  Web clipper             │
                                       └─────────────┬────────────┘
                                                     │
                                       ┌──────────────────────────┐
                                       │  Pesquisa externa        │
                                       │  (NotebookLM)            │
                                       └─────────────┬────────────┘
                                                     │
                                       ┌──────────────────────────┐
                                       │  Sessão do agente        │
                                       │  (Claude Code /          │
                                       │   Antigravity CLI)       │
                                       └─────────────┬────────────┘
                                                     │
                                                     ▼
                                       ┌──────────────────────────┐
                                       │       99_INBOX/          │
                                       │   (captura sem destino)  │
                                       └─────────────┬────────────┘
                                                     │
                                                  triagem
                                                     │
                                                     ▼
                                       ┌──────────────────────────┐
                                       │   destino na taxonomia   │
                                       │   (10/20/30/40)          │
                                       └──────────────────────────┘
```

### 5.1 Captura manual no Obsidian

Editor → template do tipo correspondente → grava em `99_INBOX/` quando a classificação ainda não está clara, ou direto na pasta de destino quando o tipo já é conhecido. Templates carregam frontmatter mínimo já preenchido.

### 5.2 Captura via web clipper

Extensão de navegador configurada via template JSON importável (`00_SISTEMA/01_TEMPLATES/WEBCLIPPER-BROWSER.json`) grava em `99_INBOX/NOTAS/` com `data`, `data_atualizacao`, `tipo: webclipper`, `status: revisar` e `tags: [origem/webclipper, tipo/webclipper, inbox]`, preservando URL de origem e timestamp.

### 5.3 Captura via pesquisa externa (NotebookLM)

Um script orquestra `pergunta → notebook → sumarização → nota Markdown` no projeto correspondente, criando `PESQUISAS/YYYY-MM-DD-slug.md` com `tipo: pesquisa` e `tags: [origem/notebooklm]`. A interação com o serviço externo fica no script; o vault só guarda o resultado em texto.

### 5.4 Captura por sessão de trabalho

Toda sessão do agente (manutenção do vault ou desenvolvimento de projeto técnico) gera duas escritas:

1. Uma nota de sessão padronizada (`tipo: sessao`), em pasta apropriada à modalidade.
2. Uma linha no Log do Dia da nota daily correspondente.

Skills locais do vault (`/vault-start`, `/vault-end`, `/vault-log`) e skills globais (`/session-start`, `/session-end`) automatizam o ciclo, e valem nos dois CLIs (§7). A nota de sessão carrega a lista **completa** dos itens criados (wikilinks); a daily recebe só resumo, destaques e o link para a sessão — cadeia navegável daily → sessão → itens, para que nada nasça órfão no grafo. Os scripts de sessão (`vault_session.py` e `project_session.py`) também suportam preenchimento atômico da lista de itens na criação (`--itens-apos` + `--itens-extra`, deduplicados pelo alvo do wikilink) e operação não-interativa sob `VAULT_HEADLESS=1` (§9).

### 5.5 Importação de legados

Utilitários pontuais migram conteúdo de outros sistemas de notas para `40_RECURSOS/LEGADO/`, preservando data e origem em frontmatter (`tipo: legado`, `origem_sistema: <nome>`). Esses scripts rodam sob demanda, fora do fluxo diário.

### 5.6 Captura rápida com contexto derivado

Skills `/capturar` (fato, ideia, tarefa) e `/decidir` (ADR) criam a nota já na pasta certa, com `tipo`, `status`, campo de contexto (`projeto:`/`area:`), tag de contexto e proveniência preenchidos a partir da pasta de destino — a nota nasce válida para o validador de metadados. Sem contexto claro, cai em `99_INBOX/` com `#inbox`.

---

## 6. Templates

`00_SISTEMA/01_TEMPLATES/` contém templates parametrizados para os tipos mais comuns:

| Template                       | `tipo`           | Papel                                                       |
|--------------------------------|------------------|-------------------------------------------------------------|
| `DAILY.md`                     | `daily`          | Nota diária; abre/encerra o dia                             |
| `WEEKLY.md`                    | `weekly`         | Resumo semanal agregando dailies                            |
| `MONTHLY.md`                   | `monthly`        | Resumo mensal agregando weeklies                            |
| `YEARLY.md`                    | `yearly`         | Resumo anual agregando monthlies                            |
| `PROJETO.md`                   | `projeto`        | Arquivo-índice `_PROJETO.md` de cada projeto                |
| `SESSAO-PROJETO.md`            | `sessao`         | Sessão de trabalho num projeto técnico                      |
| `SESSAO-VAULT.md`              | `sessao`         | Sessão de manutenção do próprio vault                       |
| `DECISAO.md`                   | `decisao`        | ADR — decisão arquitetural com alternativas e consequências |
| `PESQUISA.md`                  | `pesquisa`       | Resultado consolidado de pesquisa externa                   |
| `TAREFA.md`                    | `tarefa`         | Tarefa-nota com prazo e critério de pronto                  |
| `DOCUMENTACAO.md`              | `documentacao`   | Documento de referência vivo de um projeto                  |
| `AUDITORIA.md`                 | `auditoria`      | Revisão pontual / snapshot de estado                        |
| `SAUDE-DIARIO.md`              | `saude`          | Complemento manual na nota diária unificada de saúde        |
| `LEGADO.md`                    | `legado`         | Stub para conteúdo importado de outro sistema               |
| `MOC_PROJETO_GERAL.md`         | `moc`            | Mapa geral de projetos por contexto                         |
| `MOC_PROJETO_INDIVIDUAL.md`    | `projeto`        | Mapa individual de projeto com tarefas e queries            |
| `PAINEL-MOC.md`                | `moc`            | Hub enxuto no padrão Painel v1 para áreas e seções          |
| `VISAO.md`                     | `moc`            | Nota irmã `_VISAO.md` com queries completas e referência    |
| `WEBCLIPPER-BROWSER.json`      | `webclipper`     | Template importável da extensão Obsidian Web Clipper        |
| `CLAUDE-PROJETO-TECNICO.md`    | `documentacao`   | Modelo de `.claude/CLAUDE.md` com bloco `vault-gerenciado`  |

**Convenção — dois mecanismos.** Templater (`<% %>`) é resolvido pelo Obsidian na criação manual da nota, e é o único mecanismo nos templates de MOC e no modelo de `.claude/CLAUDE.md`. Placeholders `{{VARIAVEL}}` são resolvidos por um carregador embutido nos scripts e são **obrigatórios** em todo template consumido por automação — migrá-los para Templater quebraria a geração, já que os scripts não executam Templater. Os dois convivem no mesmo arquivo: o carregador também resolve as expressões de data mais comuns do Templater.

**Política de 3 Camadas de Memória IA e `CLAUDE.md` modular.** A memória dos agentes divide-se em três camadas sem sobreposição: (1) **Repo git** (`CLAUDE.md` enxuto + tabela de despacho + `AGENTS.md` + `docs/`) guarda contratos e invariantes do código; (2) **Vault Obsidian** (SSOT compartilhado entre Claude Code e Antigravity CLI) guarda estado vivo (`_PROJETO.md`), `_HANDOFF.md`, `ARMADILHAS.md`, `DECISOES/`, `SESSOES/` e `TAREFAS/`, lidos no arranque por `contexto_projeto.py` (< 1.500 tokens); (3) **Cache local do CLI** permanece efêmero e nunca é fonte única de verdade. O `.claude/CLAUDE.md` do próprio vault segue o mesmo princípio: núcleo inegociável enxuto (~70 linhas) com tabela de despacho apontando para os documentos modulares em `00_SISTEMA/00_DOCUMENTACOES/02_SISTEMA/`, garantindo paridade entre os dois CLIs sem depender de globs exclusivos de uma engine.

**Placeholders no frontmatter exigem aspas.** No frontmatter, todo placeholder vai citado (`campo: "{{VARIAVEL}}"`); no corpo da nota, sem aspas. Sem as aspas, `campo: {{VARIAVEL}}` é YAML ambíguo — o parser interpreta como um mapping cuja chave é outro mapping, e qualquer ferramenta que re-serialize o frontmatter corrompe o template em silêncio. O carregador consome as aspas ao substituir **apenas no frontmatter**, preservando o tipo nativo do valor (campo numérico continua numérico na nota gerada); no corpo da nota, aspas de blocos `dataviewjs` e consultas `FROM "..."` são preservadas intactas. Placeholder sem valor permanece literal e emite aviso, e as aspas garantem que o frontmatter siga válido mesmo nesse caso.

**Templates project-scoped e area-scoped injetam contexto.** `PROJETO`, `SESSAO-PROJETO`, `DECISAO` (default `status: decidido`), `PESQUISA`, `TAREFA` (suporta `projeto:` ou `area:`), `DOCUMENTACAO` e `AUDITORIA` emitem o campo e a tag de contexto (`projeto/<slug>` ou `area/<slug>`) e o link de retorno ao hub (`[[<slug>]]` ou `[[MOC-<area>]]`) no corpo, mantendo a nota fora do conjunto de órfãs no grafo. O carregador injeta também `{{ENGINE}}` e `hora:` por padrão, de modo que proveniência e ordenação intradiária saiam corretas em qualquer CLI.

**Tag de contexto derivada da categoria.** A tag `contexto/<valor>` dos templates de projeto é resolvida a partir da categoria da pasta (`PESSOAL` → `contexto/pessoal`, `PROFISSIONAL` → `contexto/profissional`), não fixada no template. Categoria não reconhecida cai em `profissional` com aviso explícito.

**Princípio:** templates são a **fonte da verdade do frontmatter**. Mudanças de convenção alteram o template antes das notas existentes.

**Saúde — fluxo unificado.** Toda nota diária de saúde nasce e vive em `30_AREAS/SAUDE/METRICAS/<subpasta-de-integração>/` (particionada em `YYYY/MM/`, com `tipo: saude` + tag granular `saude/<subarea>`). O pipeline automatizado escreve diretamente nessas notas via merge bidirecional preservando seções manuais adicionadas pelo usuário, e o template `SAUDE-DIARIO.md` cobre apenas preenchimento manual complementar nesse mesmo destino único — sem fluxo ou pasta paralela. Campos numéricos específicos não aparecem nesta documentação por convenção de privacidade.

**Ownership híbrido de skills.** Algumas skills locais (`.claude/skills/<nome>/`) têm fonte canônica fora do vault, em repositórios técnicos do próprio usuário. Nesses casos, a cópia versionada no vault carrega header `AUTO-GERADO` apontando para o repo de origem, e a propagação acontece via script de sync com detecção de drift por checksum (sem auto-commit). Edições devem ser feitas no repo de origem; o vault recebe a cópia revisada.

---

## 7. Integrações externas

| Componente                                | Papel                                                                  |
|-------------------------------------------|------------------------------------------------------------------------|
| Obsidian + Local REST API (plugin, com servidor MCP nativo) | Editor primário; endpoint local **e** servidor MCP consumido pelos agentes, sem ponte intermediária; transporte local, credencial por máquina |
| Obsidian — Daily Notes (core) + Calendar  | Criação e navegação de notas diárias em `10_CALENDARIO/01_DAILY/YYYY/MM/YYYY-MM-DD.md` a partir de `DAILY.md` |
| Obsidian — Templater                      | Engine de templates para criação manual (com hotkeys e exclusão de pastas geradas por automação) |
| Obsidian — Dataview                       | Queries em MOCs, views reutilizáveis (`00_SISTEMA/05_VIEWS/`) e listas dinâmicas |
| Obsidian — Tasks                          | Indexação de tarefas inline                                            |
| Obsidian — Bases                          | Banco de dados de notas; `BASE-home.base` (raiz) indexa projetos, tarefas-nota e áreas ativas, excluindo templates e arquivados |
| Obsidian — Charts                         | Gráficos longitudinais (séries temporais via DataviewJS)               |
| Obsidian — Contribution Graph             | Heatmaps anuais (consistência de hábitos, contagem por dia)            |
| Obsidian — Linter                         | Atualiza exclusivamente `data_atualizacao` em edições manuais (desktop), ignorando templates e pastas automáticas |
| Obsidian — Spaced Repetition              | Revisão espaçada de flashcards em subtrees de estudo (demais pastas ignoradas) |
| Obsidian Sync                             | Sync do conteúdo entre dispositivos (notas, scripts, templates e pasta de configuração ativa); **não** carrega outros dotfiles; mobile usa pasta de configuração separada (`.obsidian-mobile/`) com subset enxuto de plugins; conflitos como *conflict file*, nunca merge automático (§9) |
| Obsidian Headless (`ob`)                  | Sincronização sob demanda em servidor Linux sem interface gráfica (headless), serializada via `flock` + `timeout` + guarda anti-GUI (nunca executada na mesma máquina do app desktop) |
| Google Drive                              | Destino de backup externo e pontes de integração (fora do sync ativo do vault) |
| Claude Code (CLI)                         | Manutenção do vault e desta documentação; skills locais em `.claude/skills/`, subagents em `.claude/agents/` |
| Antigravity CLI                           | Segundo agente sobre o mesmo contexto: `.agents/rules/` aponta para o `CLAUDE.md` do vault, `.agents/skills.json` registra `.claude/skills/` (as skills viram slash commands), `.agents/agents/` carrega custom agents e repositórios técnicos consomem o respectivo `CLAUDE.md` via `AGENTS.md` com inclusão `@[...]`; scripts CLI operam diretamente sobre `$VAULT_ROOT` sem depender de MCP |
| Biblioteca base `vault_ops.py` + `TESTS/` | Núcleo Python stdlib pura (escrita atômica, travas, política fail-closed de privacidade e redação) coberto por suíte automatizada isolada em `00_SISTEMA/02_SCRIPTS/TESTS/` |
| Subagent `privacy-reviewer`               | Auditor isolado de privacidade para conteúdo candidato a publicação; existe nos dois CLIs (subagent no Claude Code, custom agent no Antigravity) com corpo idêntico |
| Repositório git privado (pastas de IA e configs) | Transporte entre máquinas de `.claude/`, `.agents/`, contexto global do usuário e snapshots sanitizados de configurações do Obsidian (perfis desktop e mobile, com bloqueio automático contra segredos e estado de janelas); script bidirecional com manifesto de checksums, bootstrap por máquina gravando variáveis em `~/.config/environment.d/` (sem `.env`, §9, incluindo modo `--headless`) e biblioteca + runner genérico de execução headless (`vault-run.sh`) |
| NotebookLM                                | Pesquisa externa cujo resultado é consolidado como nota                |
| GitHub (repositório público)              | Espelho de `00_SISTEMA/00_DOCUMENTACOES/01_VAULT/PUBLICO/`             |

Credenciais, tokens, hosts e endpoints internos **não** aparecem nesta documentação. Configurações por máquina (`$VAULT_ROOT`, `$VAULT_HOST`, `$VAULT_IA_REPO` e o opcional `$PUBLIC_REPO`) vivem exclusivamente em variáveis de ambiente fora do vault — com fonte única em `~/.config/environment.d/vault-as-memory.conf`, carregada pelo shell via `set -a`, sem arquivos `.env` — e documentação operacional sensível vive em `00_SISTEMA/00_DOCUMENTACOES/01_VAULT/PRIVADO/`.

**Espelhamento da pasta pública:** um script `rsync` (`00_SISTEMA/02_SCRIPTS/sync-publico.sh`) copia esta pasta para um clone local do repositório público, mantido **fora** do vault e fora de qualquer pasta sincronizada. O script roda obrigatoriamente em `--dry-run` antes de qualquer cópia real, e nunca executa `git commit` ou `git push` — a confirmação humana e a publicação ficam fora do script. A separação física do clone reduz risco de leak por filtro de path mal configurado em estratégias de submodule ou subtree.

---

## 8. Convenções de tags

- Tags em **português brasileiro**, minúsculas, **sem acento**.
- Hierarquia por `/`: `contexto/profissional`, `tipo/projeto`, `ti/<topico>` (ex. fictício: `ti/exemplo`).
- Famílias estabelecidas:
  - `contexto/{pessoal, profissional}`
  - `origem/{claude-code, antigravity, automacao, manual, webclipper, notebooklm, ...}` — espelha o campo `engine` quando a nota é gerada por agente ou por job determinístico (`automacao`)
  - `tipo/{...}` — espelha o frontmatter `tipo`
  - `status/{...}` — espelha o frontmatter `status`
  - `ti/{<linguagem>, <ferramenta>, ...}` (ex. fictício: `ti/exemplo`)
  - `pessoa/{...}`, `entidade/{...}`
  - `projeto/{slug}` — contexto de projeto (obrigatório em toda tarefa, mesmo dentro do path do projeto)
  - `area/{slug}` — contexto de área contínua (obrigatório em tarefas dentro de `30_AREAS/`)
  - `recurso/{slug}` — contexto de recurso em `40_RECURSOS/`
  - `inbox` — tarefa em transição sem contexto definido
- Tags servem para filtragem visual; valores únicos por nota ficam no **frontmatter**, sem duplicação.

**Tags de contexto obrigatórias.** Toda **nota** criada ou editada em `20_PROJETOS/`, `30_AREAS/` ou `40_RECURSOS/` deve carregar a tag de contexto correspondente (`projeto/<slug>`, `area/<slug>` ou `recurso/<slug>`) no frontmatter, **e** toda tarefa inline deve repeti-la na própria linha (`#projeto/<slug>` etc.). Requisito do `group by function` nas queries de MOC — sem a tag, a nota ou tarefa cai no grupo `(sem contexto)` em vez do agrupamento correto, mesmo estando no path certo. Notas em `40_RECURSOS/LEGADO/` são isentas. Os templates emitem a tag automaticamente; notas criadas fora deles precisam da tag manual.

**Convenção interna por hub.** Áreas com muitas subdivisões podem usar uma família de tag local fora das oficiais — por exemplo, uma família `<area>/<subarea>` (ex. fictício: `saude/registro`, `saude/rotina`) para recorte visual; queries quantitativas se apoiam em `tipo` + path scope, não em tag.

---

## 8.5 MOCs

Cada pasta de primeiro nível possui um arquivo-índice `MOC-<nome>.md` na sua raiz, e um `MOC-inicio.md` global vive na raiz do vault. Os MOCs concentram navegação, queries Dataview/Tasks e seções manuais.

| MOC                                | Papel                                                      |
|------------------------------------|------------------------------------------------------------|
| `MOC-inicio.md` (raiz)             | Navegação geral entre os hubs de 1º nível                  |
| `TAREFAS.md` (raiz)                | Central de Tarefas nativa (desktop/mobile, 1 clique a partir do `MOC-inicio.md`) |
| `00_SISTEMA/MOC-sistema.md`        | Navegação dos meta-recursos (templates, scripts, docs)     |
| `10_CALENDARIO/MOC-calendario.md`  | Atalhos para dailies/weeklies/monthlies/yearlies recentes  |
| `20_PROJETOS/MOC-projetos.md`      | Projetos por contexto e status                             |
| `30_AREAS/MOC-areas.md`            | Hub das áreas contínuas                                    |
| `40_RECURSOS/MOC-recursos.md`      | Biblioteca/Zettelkasten                                    |
| `99_INBOX/MOC-inbox.md`            | Resumo, tarefas de triagem e instruções de fluxo           |

Hubs de área seguem o mesmo padrão `MOC-<nome>.md` na raiz da subpasta. Exemplos vigentes: `30_AREAS/SAUDE/MOC-saude.md` (com sub-MOCs auto-gerados `_DASHBOARD.md` e `_INDICE.md` na subpasta de integração de `METRICAS/`); `30_AREAS/VAULT/MOC-vault.md` (hub de meta-manutenção do vault, com queries para tarefas/decisões/pesquisas internas e listagem das sessões de manutenção em `30_AREAS/VAULT/SESSOES/`); `30_AREAS/CARREIRA/MOC-carreira.md` (hub de desenvolvimento profissional, com queries para tarefas/decisões/pesquisas e sessões em `30_AREAS/CARREIRA/SESSOES/`); `30_AREAS/FINANCAS/MOC-financas.md` (hub de planejamento financeiro, com queries para tarefas/decisões/pesquisas e sessões em `30_AREAS/FINANCAS/SESSOES/`); `30_AREAS/HOME/MOC-home.md` (hub de manutenção, reparos e organização da casa, com subpasta `TAREFAS/` para notas de tarefa e queries Tasks/Dataview por tag `#area/home`). A estrutura interna de subpastas fica livre por área — cada uma organiza conforme a natureza do conteúdo (subáreas temáticas em SAUDE; subpastas por tipo de nota em VAULT, CARREIRA e FINANCAS, incluindo `SESSOES/` própria de cada área). Pastas em `40_RECURSOS/LEGADO/` provenientes de importação de outros sistemas podem manter MOCs próprios herdados da estrutura original, sem necessariamente seguir o padrão de hub de área.

**Padrão Painel v1 + `_VISAO.md`.** Todo MOC e `_PROJETO.md` segue um layout leve e padronizado (validado por `painel_check.py`):

1. **Hub enxuto (`painel: v1`, `≤ 90` linhas úteis descontando blocos Mermaid):** resumo de contexto, diagrama `## Arquitetura` (Mermaid, recomendado para projetos em `execucao`), bloco `## Painel` renderizado pela view reutilizável `00_SISTEMA/05_VIEWS/painel-contexto/view.js`, seção `## Foco agora` (Tasks com `limit 7`), seção `## Navegacao` com link para o `_VISAO.md` irmão e seção `## Recentes` (Dataview com `LIMIT 5`).
2. **Nota irmã `_VISAO.md`:** concentra as queries completas de tarefas inline (`group by function` pela tag de contexto), tarefas-nota (`tipo = "tarefa"`), decisões, pesquisas, documentação e histórico, mantendo o hub principal rápido para leitura humana e barato em tokens para os agentes.

**Central de Tarefas nativa (`TAREFAS.md`).** A gestão de tarefas é 100% nativa no Obsidian (sem integração externa), centralizada na nota `TAREFAS.md` da raiz e ligada em 1 clique no `MOC-inicio.md` para uso no desktop e mobile. Renderizada pela view compartilhada `00_SISTEMA/05_VIEWS/central-tarefas/view.js` (`modo: "central"` em `TAREFAS.md`; `modo: "foco"` no `MOC-inicio.md`), exibe apenas pendências ativas: projetos (`20_PROJETOS/`) com `_PROJETO.md` em `status: execucao`, áreas/subáreas (`30_AREAS/`) cuja cadeia de `MOC-*.md` esteja em `status: vigente`, itens de calendário (`10_CALENDARIO/`, respeitando filtros de tags de contexto inativo) e capturas em `99_INBOX/` — alinhada às regras de elegibilidade do `painel-contexto` e do `status_check.py`.

**Exclusão padrão.** Todas as queries (Tasks e Dataview) usam caixa exata UPPERCASE em `FROM "..."` e excluem `00_SISTEMA/`, `20_PROJETOS/ARQUIVADOS/`, `40_RECURSOS/LEGADO/` e subtrees de concursos (evitando misturar checklists didáticos com tarefas operacionais).

O `MOC-inicio.md` exibe o bloco `## Foco agora` via `00_SISTEMA/05_VIEWS/central-tarefas` (`modo: "foco"`, limite 7) com atalho em 1 clique para `TAREFAS.md`; o `MOC-calendario.md` mantém `group by tags` na seção Tasks, agrupando por todas as tags inclusive tarefas sem tag de contexto.

**Nome do índice raiz.** O índice geral da raiz chama-se `MOC-inicio.md`. O nome `MOC-home` fica reservado ao hub da área casa (`30_AREAS/HOME/MOC-home.md`), que o deriva da convenção `MOC-<slug-da-área>`. Os dois coexistiam com o mesmo nome até 2026-08-12, tornando `[[MOC-home]]` ambíguo — o Obsidian resolvia por proximidade, e links de área podiam cair no índice geral.

---

## 9. Manutenção

### Rotina recomendada

- **Diária:** triagem do `99_INBOX/` → mover para destino correto; encerrar o dia com nota de sessão e log.
- **Semanal/Mensal/Anual:** rodar os reviews periódicos via skills locais (`/weekly-review`, `/monthly-review`, `/yearly-review`), que agregam o nível imediatamente abaixo.
- **Sob demanda — área de saúde:** skills locais em ownership híbrido (`/saude-registrar` para sincronizar dados de saúde no fluxo unificado e registrar complemento manual na nota diária canônica; `/analise-saude` para gerar relatório informativo não-diagnóstico em janelas `7d/30d/6m/1y/all` com saída em `30_AREAS/SAUDE/METRICAS/ANALISES/`).
- **Sob demanda:** validação de metadados em `20_PROJETOS/` (script de validação roda em dry-run por padrão); arquivamento de projetos concluídos via skill local `/projeto-arquivar`, que move a pasta para `20_PROJETOS/ARQUIVADOS/<categoria>/<YYYY>/<slug>/` e marca `status: arquivado`.
- **Sob demanda — higiene e governança:** `/vault-auditar` (metadados + calendário/macros cruas, YAML, grafo + `FROM`, segredos/conflitos/sessões órfãs, status fora da matriz e projetos sem `## Arquitetura`; só leitura), `/status-revisar` (`status_check.py`, auditoria e normalização da matriz `tipo × status`), `/inbox-triar` (triagem assistida de `99_INBOX/`), `/conectar` (notas sem wikilink de saída → hub), `/area-review` (panorama de uma área), `vault_search.py` (busca read-only sem ruído), `painel_check.py` (conformidade Painel v1) e `atualizar_claude_projetos.py` (auditoria de limites e propagação do bloco `<!-- vault-gerenciado -->` + `AGENTS.md` nos repositórios de projetos).
- **Trimestral:** auditoria de convenções; rodar `/doc-update` (propõe edições nesta `ARCHITECTURE.md`) e `/doc-audit` (auditoria de privacidade).

### Papel dos agentes

Vale para Claude Code e Antigravity CLI: ambos leem o mesmo `CLAUDE.md` e as mesmas skills.

- Sugere classificação para itens em `99_INBOX/`.
- Mantém `_PROJETO.md` atualizado a cada sessão de projeto técnico.
- Propõe atualizações nesta `ARCHITECTURE.md` quando detecta mudanças estruturais (regra-gatilho descrita no `CLAUDE.md` raiz do vault).
- **Não move ou exclui notas sem confirmação explícita.** Reclassificações enviam para `99_INBOX/`, não deletam.

### Concorrência entre sessões

Mais de uma sessão pode rodar ao mesmo tempo (janelas, CLIs ou máquinas diferentes). Nomes de nota são **reservados** na criação e sufixados (`-2`, `-3`) em colisão; arquivos compartilhados (daily, `_PROJETO.md`) são escritos sob trava + escrita atômica, com travas em `.vault-locks/` (dotfile: fora do índice do Obsidian e do Sync — a trava vale por máquina). Entre máquinas **não há lock distribuído**: o registro de sessões ativas em `00_SISTEMA/04_ESTADO/SESSOES/` é aviso, não exclusão mútua, e usa um arquivo por sessão para que o Sync nunca tenha o que mesclar. Conflitos do Sync são resolvidos por script: o Log do Dia da daily é unido automaticamente (dedup + ordem por hora); qualquer outra nota só recebe diff — escolher um lado seria descartar trabalho em silêncio.

### Execução headless (servidor sem GUI)

Automações agendadas ou sob demanda em servidor Linux sem interface gráfica (headless) operam sob contrato próprio (`VAULT_HEADLESS=1`), reutilizando a biblioteca comum do repositório git privado de pastas de IA/toolkit (`vault-run.sh`):

- **Envelopamento padrão:** `ob sync` pré-execução (sob `flock` compartilhado, `timeout` de segurança e guarda anti-GUI que recusa execução se o app desktop estiver ativo) → execução determinística (`VAULT_ENGINE=automacao`, `engine: automacao` / `origem/automacao`) e/ou invocação de skill via CLI de IA em modo não-interativo (`-p`) → registro no Log do Dia (`vault_log.py --autor ia`) e criação de nota em `SESSOES/` sob demanda (`--com-sessao` ou quando gerar artefatos relevantes, abrindo `session_state.py --modo headless --pid <PID>` com preenchimento atômico de itens via `--itens-apos`) → `ob sync` pós-execução garantido em `trap EXIT` quando houver alteração.
- **Guardrails inegociáveis:** quando `VAULT_HEADLESS=1`, gravações dentro do escopo explícito do job dispensam confirmação interativa; permanecem **sempre proibidos** sem intervenção humana: deletar notas, tocar em `00_SISTEMA/00_DOCUMENTACOES/01_VAULT/PUBLICO/` ou executar `sync-publico.sh`, arquivar projetos (`/projeto-arquivar`), alterar `status:` de ADRs ou projetos sem flag explícita, forçar sync de dotfiles (`--force`) ou executar `git push` em repositórios de código.
- **Reuso por pipelines de domínio:** fluxos específicos — como o pipeline da área de saúde (ingestão read-only de origem externa via `rclone copy` + carga determinística + geração condicional de análises com pré-gate estatístico e pós-validação obrigatória de frontmatter e disclaimers) — consomem essa mesma base comum sem duplicar sincronização, travas ou registro de sessões.

### Pastas de IA e configurações entre máquinas

O Obsidian Sync ignora dotfiles fora da pasta de configuração ativa. `.claude/`, `.agents/` e o contexto global do usuário viajam por um repositório git privado, com script bidirecional que compara repo, máquina e manifesto de checksums e classifica cada arquivo (em dia / mudou no repo / mudou na máquina / conflito / só de um lado); rodar na direção errada bloqueia em vez de sobrescrever. `/vault-start` puxa e aplica; `/vault-end` captura, commita e empurra.

Para as configurações do Obsidian, adota-se replicação em duas camadas: (1) Obsidian Sync com os toggles de configuração do cofre padronizados por dispositivo desktop e uma pasta de configuração separada no mobile (`.obsidian-mobile/`, com apenas os plugins essenciais leves); (2) snapshot sanitizado dos perfis desktop e mobile no mesmo repositório git privado, com allowlist explícita e bloqueio automático contra credenciais de plugins e arquivos de estado de janelas. O que é por máquina (variáveis de ambiente, credenciais locais, permissões locais, workspaces confiáveis) nunca entra no repo nem em arquivos `.env` dentro do vault — scripts idempotentes de bootstrap gravam a fonte única em `~/.config/environment.d/vault-as-memory.conf` (reaproveitada pelo `~/.bashrc` via `set -a`), aposentando qualquer `<vault>/.env`, enquanto a sincronização local cuida das demais camadas por dispositivo.

### Sincronização com o repositório público

Ciclo padrão para publicar mudanças desta pasta:

1. `/doc-update` — propõe edições em `ARCHITECTURE.md` a partir de mudanças no vault.
2. Aplicar as edições aprovadas, seção a seção.
3. `/doc-audit` — auditoria de privacidade. Bloqueia se houver achados críticos.
4. `/doc-sync` — dry-run do script de sync, varredura final por padrões de risco e proposta de commit message.
5. Execução manual: rodar `sync-publico.sh` sem `--dry-run`, revisar `git diff` no clone do repo público, commitar e dar push.

---

## 10. Decisões registradas

Lista enxuta de decisões arquiteturais. Mudanças significativas geram nova entrada em vez de reescrever o histórico.

| Data       | Decisão                                                                                       | Motivo                                                                              |
|------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| 2025-12-14 | Adoção de PARA com prefixos `NN_NOME` em maiúsculas                                           | Ordenação previsível e separação visual entre conteúdo de trabalho e meta-pastas    |
| 2026-05-08 | Documentação do vault sob `00_SISTEMA/00_DOCUMENTACOES/01_VAULT/`                             | Manter docs do vault dentro do próprio vault, com camada pública separada           |
| 2026-05-08 | Pasta `PUBLICO/` em repo separado, sincronizada por cópia via `rsync`, sem auto-commit/push   | Defesa em camadas: separação física do clone + revisão humana antes de cada push    |
| 2025-12-14 | `_PROJETO.md` por projeto em vez de uma única lista global                                    | Cada projeto carrega contexto próprio para o agente, com escopo isolado             |
| 2026-04-12 | Metadado `projeto: <slug>` obrigatório em todas as notas dentro de `20_PROJETOS/`             | Garante rastreabilidade e queries determinísticas; vale também para arquivados      |
| 2026-05-06 | Estrutura de arquivados `20_PROJETOS/ARQUIVADOS/<categoria>/<YYYY>/<slug>/`                   | Preserva histórico de projetos concluídos sem poluir a área ativa                   |
| 2025-12-14 | Templates como fonte da verdade do frontmatter; mudanças no padrão começam pelo template      | Evita drift entre convenção e notas existentes                                      |
| 2026-05-03 | Tags hierárquicas em português, minúsculas, sem acento                                        | Compatibilidade entre clientes e consistência visual                                |
| 2025-12-14 | Skills separadas para sessão de vault (`/vault-*`) e sessão de projeto técnico (`/session-*`) | Manutenção do vault e desenvolvimento de software têm contextos distintos           |
| 2026-05-08 | Subagent dedicado de privacidade para conteúdo candidato a publicação                         | Auditor opera em contexto isolado, sem ler notas privadas que o agente principal viu |
| 2026-05-09 | Frontmatter dos relatórios `analise-saude` em PT, alinhado ao padrão do vault                 | Coerência com convenção PT do vault; caminho mais simples para queries futuras       |
| 2026-05-10 | `tipo: saude` uniforme em toda a área + tags granulares `saude/<subarea>` para discriminação  | Reusa enum oficial sem propor expansão; granularidade fica nas tags + path scope     |
| 2026-05-11 | Manutenção e governança do próprio vault tratadas como **área contínua** em `30_AREAS/VAULT/`; campo `area: <slug>` torna-se obrigatório em notas operacionais sob `30_AREAS/...` (simétrico a `projeto: <slug>`) | Trabalho recorrente, sem data de fim; sessões pontuais vivem em `30_AREAS/VAULT/SESSOES/`. Frontmatter explícito viabiliza queries determinísticas por área no Dataview/Tasks |
| 2026-05-11 | Sessões de manutenção do vault migradas de `10_CALENDARIO/01_DAILY/sessoes-vault/` para `30_AREAS/VAULT/SESSOES/`, com `area: vault` normalizado em todas as sessões existentes | Coerência com o modelo de área contínua: tudo ligado à governança do vault concentra-se no mesmo hub, simétrico a `20_PROJETOS/<slug>/SESSOES/` |
| 2026-05-13 | Campo `repo` no `_PROJETO.md` desdobrado em dois: `repo_local` (caminho absoluto no FS) e `repo_git` (URL HTTPS do remote git, vazia se não houver) | Semântica explícita habilita automações futuras (abrir no GitHub, validar remote, sincronizar status de PR) sem ambiguidade entre path local e URL remota |
| 2026-05-13 | Particionamento `YYYY/MM/<nota>` formalizado como convenção genérica para subpastas de área com alta cardinalidade diária | Espelha o agrupamento do calendário; evita diretórios planos; receita de migração já validada em três subpastas distintas da área de saúde |
| 2026-05-15 | Tags de contexto (`projeto/`, `area/`, `recurso/`) obrigatórias em toda tarefa inline e nota `tipo: tarefa`; padrão de duas seções (`## Tarefas pendentes` Tasks + `## Tarefas pendentes tipo notas` Dataview) em todo MOC e `_PROJETO.md`; `group by function` em MOCs de contexto; `pendente` como default em `TAREFA.md` | Garantia de agrupamento consistente no `group by function`; tarefas sem tag ficavam no grupo `(sem contexto)` em vez do contexto correto |
| 2026-05-16 | `30_AREAS/HOME/` criada como área contínua de manutenção, reparos e organização da casa | Área de responsabilidade sem data de fim; estrutura mínima com `MOC-home.md` + `TAREFAS/` segue o padrão de hub de área estabelecido |
| 2026-05-17 | Subdiretórios estruturais padronizados para UPPERCASE em todo o vault (`SESSOES/`, `DECISOES/`, `TAREFAS/`, `PESQUISAS/`, `CONTROLES/`); exceções: slugs de projeto (lowercase para compatibilidade com tags e campo `projeto:`) e `40_RECURSOS/LEGADO/` (conteúdo histórico isento) | Uniformidade na navegação; slugs de projeto permanecem lowercase por serem usados como tags e valores de frontmatter |
| 2026-07-21 | Placeholders `{{VARIAVEL}}` sempre entre aspas no frontmatter dos templates; `{{VARIAVEL}}` mantido (não migrado para Templater) em todo template consumido por script | `campo: {{VAR}}` é YAML ambíguo e era corrompido por qualquer round-trip de parser, quebrando a geração de notas em silêncio; as aspas tornam o template válido em repouso sem custo de tipo |
| 2026-08-12 | Índice geral da raiz renomeado de `MOC-home.md` para `MOC-inicio.md`; `MOC-home` reservado ao hub da área casa | Dois arquivos homônimos tornavam `[[MOC-home]]` ambíguo; o nome do hub de área é derivado da convenção `MOC-<slug>`, o da raiz não |
| 2026-08-12 | Tag de contexto obrigatória em toda nota dos contextos, não apenas em tarefas; templates project-scoped passam a emiti-la | Sem a tag, a nota some das queries `group by` do MOC mesmo estando no path correto |
| 2026-08-12 | Tag `contexto/<valor>` derivada da categoria do projeto em vez de fixa no template | O valor fixo `profissional` marcava incorretamente notas de projetos pessoais |
| 2026-08-12 | `aliases: [<slug>]` emitido pelo template `PROJETO.md` | O alias é o alvo de `[[<slug>]]`; hubs criados sem ele deixavam todos os links internos do projeto sem resolver |
| 2026-08-30 | Proveniência de IA (`engine`, `modelo`, `engine_versao`, `session_id`, `host`) em toda nota gerada por script; `modelo` fica vazio quando desconhecido | Vault multi-engine exige saber quem escreveu o quê; vazio é melhor que chute gravado como fato |
| 2026-08-30 | Sem lock distribuído entre máquinas: travas por máquina + registro de sessões ativas como aviso + conflitos do Sync como *conflict file* reconciliados por script | Lock distribuído sobre sync eventual é falso conforto; arquivo por sessão elimina o que haveria para mesclar |
| 2026-09-14 | MCP Obsidian servido pelo próprio plugin Local REST API, sem ponte intermediária | Uma dependência a menos; o plugin já é o endpoint que o agente consumia |
| 2026-09-15 | Pastas de IA (`.claude/`, `.agents/`) transportadas por repositório git privado, bidirecional, com manifesto | Obsidian Sync não carrega dotfiles; fluxo só-de-ida viraria drift porque as skills são editadas nas sessões |
| 2026-09-16 | Camada Antigravity CLI **apontada, não gerada**: `.agents/skills.json` → `.claude/skills/` e rule `always_on` → `CLAUDE.md` do vault | Dois donos para o mesmo texto viram drift; skills são o padrão aberto que os dois CLIs leem |
| 2026-09-17 | `privacy-reviewer` espelhado como custom agent do Antigravity (corpo idêntico, frontmatter próprio); contexto global do usuário entra no mesmo transporte git, substituindo espelhamento manual | Isolamento de contexto é o motivo de existir do auditor; espelho manual já havia divergido em silêncio |
| 2026-11-26 | Política de 3 Camadas de Memória IA (Repo git ↔ Vault SSOT ↔ Cache local efêmero) + modularização do `.claude/CLAUDE.md` com tabela de despacho para `00_SISTEMA/00_DOCUMENTACOES/02_SISTEMA/` e briefing `contexto_projeto.py` | Paridade real entre Claude Code e Antigravity CLI com baixo custo de tokens no arranque (< 1.500 tokens), sem depender de auto-memory local nem de MCP |
| 2026-11-26 | Padrão Painel v1 (`≤ 90L` úteis + view `painel-contexto`) + nota irmã `_VISAO.md` em todos os hubs + seção `## Arquitetura` (Mermaid) em `_PROJETO.md` de projetos ativos | Mantém hubs leves e navegáveis, reduz ruído em contexto de agente e preserva visão completa em `_VISAO.md` sem perda de informação |
| 2026-11-26 | Matriz canônica fechada `tipo × status` (masculino/neutro, sem sinônimos) + `status_check.py` e skill `/status-revisar` integrados ao ciclo de sessões | Elimina drift de status antigos/sinônimos e impede tarefas concluídas ou projetos em execução de ficarem com status defasado |
| 2026-11-26 | Biblioteca base `vault_ops.py` (stdlib pura, fail-closed, escrita atômica e travas) + suíte automatizada isolada em `00_SISTEMA/02_SCRIPTS/TESTS/` | Garante segurança contra regressões nos scripts críticos de manutenção sem tocar o vault real durante testes |
| 2026-11-29 | Padronização dos `CLAUDE.md` dos repositórios técnicos via `atualizar_claude_projetos.py` (tetos `≤ 180L` raiz / `≤ 60L` `.claude` / `≤ 120L` subpasta, extração para `docs/` do próprio repo, bloco `<!-- vault-gerenciado -->` e `AGENTS.md`) | Mantém um único dono para contratos de código (no repo git, sem duplicar no vault) e reduz custo de contexto por turno nos dois CLIs |
| 2026-12-01 | Padronização do conjunto mínimo de plugins (Core `Daily Notes` + `Calendar`, remoção de legados/órfãos), perfil mobile isolado (`.obsidian-mobile/`) e replicação de configs em 2 camadas (Obsidian Sync + snapshot sanitizado no repo privado) | Evita drift e sobrescrita acidental de `data.json` entre máquinas desktop, mantém o mobile leve sem conflitar com plugins desktop-only e elimina segredos do histórico git |
| 2026-12-01 | Central de Tarefas 100% nativa no Obsidian (`TAREFAS.md` + view `central-tarefas`), status `pausado` para `moc` e ausência de integrações externas de tarefas | Concentra pendências operacionais em 1 clique a partir do `MOC-inicio.md` (desktop e mobile), exibindo só projetos em `execucao`, áreas cuja cadeia de MOCs esteja `vigente`, calendário e inbox sem depender de serviços externos |
| 2026-12-02 | Aposentadoria do `<vault>/.env`, fonte única de ambiente em `~/.config/environment.d/vault-as-memory.conf` (com `set -a` no `~/.bashrc`), resolução do vault por `$VAULT_ROOT`/posição com fail-closed e inclusão `@[...]` via `AGENTS.md` | Evita vazamento acidental de `.env` de projetos técnicos para scripts do vault, garante herança uniforme entre sessões gráficas/CLI e mantém leitura única do `CLAUDE.md` no Claude Code e Antigravity CLI |
| 2026-12-04 | Unificação do fluxo de saúde em destino único particionado (preservando seções manuais no merge), aposentadoria do script manual legado e migração de `/saude-registrar` para ownership híbrido junto com `/analise-saude` | Elimina pasta paralela divergente do dashboard e análises, garante que anotações qualitativas sobrevivam a reprocessamentos e concentra a verdade das skills da área no mesmo repositório do pipeline |
| 2026-12-05 | Arquitetura de execução headless em servidor Linux sem GUI (`VAULT_HEADLESS=1`, `engine: automacao` / `origem/automacao`, runner reutilizável com `ob sync` sob `flock` e skills de sessão/registro compatíveis com modo não-interativo) | Viabiliza automações periódicas e sob demanda no vault e em projetos sem interação humana, com rastreabilidade de sessão, zero duplicação de lógica de sync/locks entre domínios e proteção contra concorrência com o app desktop |

---

## 11. Changelog

- **2026-05-08** — primeira versão pública desta `ARCHITECTURE.md`. Substitui o esqueleto inicial pela arquitetura real do vault.
- **2026-05-10** — atualização de §2 (subáreas reais de `30_AREAS/` e `40_RECURSOS/`), §4 (`analise-saude` no enum `tipo`), §6 (notas sobre fluxo dual de saúde e ownership híbrido de skills), §7 (Contribution Graph e subagent `privacy-reviewer`), §8 (formalização de convenção interna por hub), §8.5 nova (convenção de MOCs), §9 (skill `/analise-saude`), §10 (decisões 2026-05-09 e 2026-05-10). Auditoria de privacidade: 0 críticos.
- **2026-05-11** — adição de `30_AREAS/VAULT/` como subárea contínua (§2), `MOC-vault.md` no padrão de hub de área (§8.5) e regra obrigatória de `area: <slug>` em notas operacionais sob `30_AREAS/...` (§4). Nova decisão em §10. Auditoria de privacidade: conteúdo estritamente meta-estrutural — sem dados pessoais ou de terceiros. A família de tag `area/<slug>` foi adotada apenas em VAULT por enquanto; a generalização para outras áreas e a padronização de subpastas aguardam precedente em mais de uma área.
- **2026-05-11** — sessões de manutenção do vault movidas de `10_CALENDARIO/01_DAILY/sessoes-vault/` para `30_AREAS/VAULT/SESSOES/` (§3, §8.5) e nova entrada em §10 registrando a mudança. Frontmatter de todas as sessões existentes normalizado com `area: vault`. Auditoria de privacidade: mudança puramente estrutural — sem PII, sem credenciais, sem caminhos sensíveis novos.
- **2026-05-13** — desdobramento do campo `repo` em `repo_local` + `repo_git` no frontmatter do `_PROJETO.md` (§4) e nova entrada em §10. Convenção propagada para template, script de migração, script de arquivamento e notas existentes. Auditoria de privacidade: convenção descreve apenas o nome e a semântica dos campos; valores concretos (paths e URLs) permanecem em notas privadas.
- **2026-05-13** — particionamento `YYYY/MM/<nota>` documentado como convenção genérica em §3 e nova entrada em §10; nota acrescentada em §8.5 sobre MOCs herdados em pastas de legado; entrada de 2026-05-11 no changelog reescrita para refletir a adoção pontual de `area/<slug>` em VAULT. Auditoria de privacidade: 0 críticos.
- **2026-05-15** — §4: `pendente` adicionado ao enum `status`; nota sobre tag de contexto obrigatória em tarefas inline dentro de `20_PROJETOS/` e `30_AREAS/`. §8: famílias `area/{slug}`, `recurso/{slug}` e `inbox` formalizadas; regra de obrigatoriedade de tag em tarefas. §8.5: padrão de duas seções e `group by function` documentados; distinção entre Tasks (group by function) e Dataview (LIST+SORT, lista plana de links). §10: decisão de 2026-05-15 registrada.
- **2026-05-15** — `30_AREAS/CARREIRA/` materializada como área contínua de desenvolvimento profissional: `MOC-carreira.md` criado com subpastas `SESSOES/`, `DECISOES/`, `TAREFAS/` e `PESQUISAS/`; `30_AREAS/MOC-areas.md` atualizado com link direto ao hub; exemplos de hub de área expandidos em §8.5.
- **2026-05-15** — `30_AREAS/FINANCAS/` materializada como área contínua de planejamento financeiro: `MOC-financas.md` criado com subpastas `SESSOES/`, `DECISOES/`, `TAREFAS/` e `PESQUISAS/` (além da existente `CONTROLES/`); `30_AREAS/MOC-areas.md` atualizado com link direto ao hub; exemplos de hub de área expandidos em §8.5.
- **2026-05-15** — Subpastas de `30_AREAS/FINANCAS/CONTROLES/` renomeadas para caixa baixa seguindo convenção do vault; referências atualizadas nos arquivos de projeto afetados e nota de tarefa de normalização de metadados.
- **2026-05-15** — §2: `30_AREAS/FAMILIA/`, `/GARAGEM/`, `/TRABALHO/` e `40_RECURSOS/TI/` marcadas como placeholders intencionais (diretórios vazios). §7: plugin Obsidian Bases adicionado à tabela de integrações. §8.5: regra de exclusão de `00_SISTEMA/00_DOCUMENTACOES/` e `00_SISTEMA/01_TEMPLATES/` das queries Tasks e Dataview documentada.
- **2026-05-16** — `30_AREAS/HOME/` materializada como área contínua de manutenção e reparos da casa: `MOC-home.md` criado com subpasta `TAREFAS/`; `30_AREAS/MOC-areas.md` atualizado com link direto ao hub. §2 (árvore de `30_AREAS/`) e §8.5 (exemplos de hub de área) atualizados; nova decisão em §10.
- **2026-05-17** — §3: regra UPPERCASE obrigatório para subdiretórios estruturais documentada, com exceções (slugs de projeto e `40_RECURSOS/LEGADO/`); caminhos de sessão corrigidos de `sessoes/` para `SESSOES/`. §8.5: todos os caminhos de subpastas referenciados nos exemplos de hub de área corrigidos para UPPERCASE (`SESSOES/`, `DECISOES/`, `TAREFAS/`, `PESQUISAS/`, `CONTROLES/`). §10: entradas históricas com caminhos lowercase atualizadas para UPPERCASE; nova entrada registrando a decisão de 2026-05-17. §11: entradas históricas com caminhos lowercase atualizadas para UPPERCASE. Auditoria de privacidade: mudanças puramente estruturais — sem PII, sem credenciais, sem caminhos sensíveis novos.
- **2026-07-21** — §6: convenção de templates reescrita para distinguir os dois mecanismos (Templater para criação manual, `{{VARIAVEL}}` obrigatório em templates consumidos por script) e documentar a exigência de aspas em placeholders no frontmatter; a orientação anterior de "migrar para Templater oportunisticamente" foi removida por ser incompatível com a geração automatizada. Nova decisão em §10. Auditoria de privacidade: conteúdo estritamente técnico-estrutural — sem PII, credenciais ou caminhos; o projeto concretamente afetado pelo bug não é identificado.
- **2026-08-12** — §2: `FAMILIA/` e `TI/` deixam de ser placeholders; `LIVROS/` e `CONCURSOS/` adicionadas à árvore; índice raiz renomeado e `BASE-home.base` explicitado. §3: exceção de nomeação da árvore de concursos documentada; `DOCUMENTACOES/` e `AUDITORIAS/` acrescentados à lista de subdiretórios estruturais. §4: `auditoria` no enum `tipo`; `claude_context` e `aliases` documentados no `_PROJETO.md`. §6: templates `DOCUMENTACAO` e `AUDITORIA` na tabela; injeção de tag de contexto e link de hub pelos templates project-scoped; tag `contexto/` derivada da categoria. §7: referência corrigida para `BASE-home.base` (o arquivo antes documentado não existe). §8: obrigatoriedade da tag de contexto estendida de tarefas para toda nota. §8.5: `MOC-inicio.md` nas três referências e nota sobre a colisão desfeita. §10: quatro decisões de 2026-08-12. Auditoria de privacidade: conteúdo estrutural; instâncias concretas da árvore de concursos, nomes de pessoas em `FAMILIA/` e títulos da biblioteca não são citados.
- **2026-09-17** — §1 e §5.4: vault passa a ser multi-engine (Claude Code + Antigravity CLI). §2: `00_SISTEMA/04_ESTADO/`, `.agents/`, `.vault-locks/`; `.claude/commands/` removido da descrição. §4: bloco de proveniência de IA. §5: fluxo 5.6 (captura rápida por skill) e cadeia daily → sessão → itens. §6: `{{ENGINE}}` injetado pelo carregador. §7: Obsidian Sync ao lado do Google Drive, MCP nativo do plugin, Antigravity CLI, custom agent espelho, repositório de transporte das pastas de IA; clone público "fora de qualquer pasta sincronizada". §8: `origem/antigravity`. §9: skills de higiene, "Papel dos agentes", blocos de concorrência e de pastas de IA entre máquinas. §10: seis decisões (2026-08-30 a 2026-09-17). Auditoria de privacidade: 0 críticos. Changelog reordenado cronologicamente.
- **2026-11-29** — consolidação arquitetural (memória IA multi-engine, painéis leves e governança): §2 (`00_SISTEMA/00_DOCUMENTACOES/02_SISTEMA/`, `02_SCRIPTS/{TESTS,LEGADO}/`, `05_VIEWS/`, remoção das pastas vazias `GARAGEM/` e `TRABALHO/`), §4 (matriz canônica fechada `tipo × status`, campos vivos de `_PROJETO.md`, `## Arquitetura` Mermaid e `hora:`), §5.2 e §6 (template `WEBCLIPPER-BROWSER.json`, templates `PAINEL-MOC.md` e `VISAO.md`, Política de 3 Camadas e `.claude/CLAUDE.md` modular com tabela de despacho), §7 (`trigger_on_file_creation` no Templater, `vault_ops.py` + `TESTS/`, scripts operando direto sobre `$VAULT_ROOT`), §8 (exemplos genéricos em convenção de subáreas), §8.5 (Padrão Painel v1 + `_VISAO.md`), §9 (`/status-revisar`, `vault_search.py`, `painel_check.py`, `atualizar_claude_projetos.py` e checagens de segredos/calendário no `/vault-auditar`), §10 (cinco decisões de 2026-11-26 a 2026-11-29). Auditoria de privacidade: conteúdo estritamente estrutural, sem nomes de projetos, pessoas, hosts ou credenciais.
- **2026-12-01** — atualização de plugins, perfil mobile, saída do Google Drive como sync ativo e replicação de configurações: §4 (remoção de `Tracker`), §7 (remoção de `Tracker` e `Smart Connections`, inclusão de `Daily Notes (core) + Calendar`, `Charts`, `Spaced Repetition`, atualização de `Templater`, `Linter`, `Obsidian Sync` com `.obsidian-mobile/`, `Google Drive` como backup/pontes e repositório privado com snapshots sanitizados), §9 (replicação em 2 camadas de configurações do Obsidian) e §10 (decisão de 2026-12-01). Auditoria de privacidade: conteúdo estritamente estrutural, sem nomes de projetos, hosts, credenciais ou arquivos sensíveis.
- **2026-12-02** — Central de Tarefas nativa, aposentadoria do `<vault>/.env`, ambiente por `environment.d` + `AGENTS.md` e padronização de exemplos públicos: §2 (`TAREFAS.md` e `central-tarefas` em `05_VIEWS/`, simplificação da descrição de `FAMILIA/`), §4 (`# valores fictícios (ilustrativos)`, `moc: pausado`, proveniência de IA exclusivamente por ambiente/posição com fail-closed), §7 (`AGENTS.md` com `@[...]`, configuração por máquina em `environment.d/vault-as-memory.conf` via `set -a` sem `.env`), §8 (exemplos fictícios genéricos para `ti/`), §8.5 (`TAREFAS.md`, view compartilhada `central-tarefas`, bloco `## Foco agora` em `MOC-inicio.md`), §9 (aposentadoria do `<vault>/.env`), §10 (decisões de 2026-12-01 sobre tarefas e 2026-12-02 sobre ambiente). Auditoria de privacidade pós-edição: `0 críticos` (menções estruturais a `CONCURSOS/` mantidas conscientemente).
- **2026-12-04** — unificação do fluxo de saúde: §6 (`SAUDE-DIARIO.md` alinhado e parágrafo "Saúde — fluxo unificado" substituindo "fluxo dual" com preservação de seções manuais no merge), §9 (rotina sob demanda incluindo `/saude-registrar` em ownership híbrido junto a `/analise-saude`) e §10 (decisão de 2026-12-04).
- **2026-12-05** — execução headless em servidor Linux sem GUI: §4 (`engine: automacao`, `nota_nova.py` com proveniência e `--corpo`), §5.4 (`--itens-apos` atômico e `VAULT_HEADLESS=1`), §6 (consumo de aspas restrito ao frontmatter), §7 (Obsidian Headless `ob` e runner genérico `vault-run.sh` + `--headless`), §8 (`origem/automacao`), §9 (subseção "Execução headless (servidor sem GUI)" com envelopamento, guardrails e reuso por pipelines de domínio) e §10 (decisão de 2026-12-05).

---

*Este documento é mantido em conjunto com [`CLAUDE.md`](CLAUDE.md) desta pasta. Mudanças estruturais no vault devem gerar atualizações aqui antes do próximo sync com o repositório público.*
