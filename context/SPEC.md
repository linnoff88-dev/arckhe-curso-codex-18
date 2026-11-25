# SPEC ê¢â¬â Codex: os 18 conceitos essenciais (formato-curso-v2)

Curso ARCKHê AI (aberto e gratuito). TêÂ­tulo exato: **Codex: os 18 conceitos essenciais**. courseId = `cx18`.
Skill de formato: `~/.claude/skills/formato-curso-v2/` (erros crêÂ­ticos #1ê¢â¬â#31 valem).
Modelos congelados para copiar a estrutura: `~/projetos/curso-agent-runtime/context/corpos/modulo-1-1.html` (mêÂ³dulo) e `.../trilha1.html` (index de trilha). Copiar a ESTRUTURA e as classes, nunca o conteêÂºdo.

## REGRA DURA ê¢â¬â sem fontes

- **NêÂ£o citar nenhuma fonte**: nenhum vêÂ­deo, canal, autor, criador, post, "segundo fulano", "num vêÂ­deo que circulou". Nenhum link para YouTube. O curso êÂ© autoral.
- NêÂ£o citar nomes de projetos ou pessoas de terceiros.
- Exemplos usam sêÂ³ as personagens abaixo.

## PêÂºblico e tom

- Comunidade ARCKHê AI, 30+, jêÂ¡ usa ChatGPT/Claude no navegador, **nunca usou o Codex**, nêÂ£o êÂ© programador. Cada termo têÂ©cnico êÂ© definido na 1êÂª vez (box "ê°Å¸â â¢ Novo aqui?").
- Tom: direto, frases curtas, parêÂ¡grafos de 2ê¢â¬â4 linhas, sem coachzinho, portuguêÂªs correto com acentos. Imperativo nos têÂ­tulos dos têÂ³picos.
- Personagens fixos:
  - **Paula, 45, consultora de RH**, trabalha sozinha. O projeto dela no Codex êÂ© a pasta `paula-escritorio` (clientes, propostas, modelos de e-mail, posts do LinkedIn).
  - **Rui, 52, dono de uma loja de materiais de construêÂ§êÂ£o**. Projeto `loja-rui` (planilha de estoque em CSV, catêÂ¡logo, promoêÂ§êÂµes da semana, site simples da loja).

## Tese (atravessa o curso)

O Codex deixa de ser "um chat" quando vocêÂª dêÂ¡ a ele **uma pasta (projeto), regras (AGENTS.md), receitas (skills) e conexêÂµes (plugins)**. A partir daêÂ­ ele trabalha num **ciclo** (pensa ê¢â â usa ferramenta ê¢â â responde) e vocêÂª escolhe **quanto ele pode fazer sozinho** (permissêÂµes) e **quanto gastar** (modelo + esforêÂ§o). Os 18 conceitos sêÂ£o as peêÂ§as desse sistema, em 4 partes.

## VocabulêÂ¡rio fixo (um nome por conceito)

- **projeto** = a pasta aberta no Codex êÂ· **AGENTS.md** = regras da casa êÂ· **ciclo do agente** = pensar ê¢â â agir (ferramenta) ê¢â â responder, repetindo
- **harness** = o programa que dêÂ¡ ferramentas e o ciclo ao modelo (o Codex êÂ© um harness)
- **objetivo** = o que se passa no `/goal` êÂ· **local** = sêÂ³ na sua mêÂ¡quina êÂ· **nuvem** = num computador da OpenAI
- **worktree** = cêÂ³pia de trabalho paralela do projeto êÂ· **`.codex/`** = configuraêÂ§êÂµes (projeto ou usuêÂ¡rio) êÂ· **`.agents/`** = skills (projeto ou usuêÂ¡rio)
- **skill** = receita reutilizêÂ¡vel (`SKILL.md`) êÂ· **plugin** = conexêÂ£o pronta com um aplicativo êÂ· **subagente** = ajudante que o agente principal dispara
- **cota** = o limite semanal da assinatura (nêÂ£o êÂ© dêÂ³lar) êÂ· **token** ê¢â°Ë 4 caracteres ou êÂ¾ de palavra

## FATOS VERIFICADOS (Codex CLI 0.159.2 nesta mêÂ¡quina, 2026-10-05) ê¢â¬â sêÂ³ isto entra como comando

| Fato / comando (verbatim) | Uso no curso |
|---|---|
| `codex` (abre na pasta atual) êÂ· `codex "pedido"` | abrir um projeto |
| `codex exec "pedido"` | rodar sem tela (sem interaêÂ§êÂ£o) |
| `codex -C <pasta>` | usar outra pasta como raiz |
| `codex --worktree` | abrir a sessêÂ£o numa worktree nova gerenciada |
| `codex -m gpt-6-astra` êÂ· `codex -m gpt-6-luna` | escolher modelo ao abrir |
| `codex -c model_reasoning_effort="high"` | mudar o esforêÂ§o por uma sessêÂ£o |
| `codex -s read-only` êÂ· `-s workspace-write` êÂ· `-s danger-full-access` | sandbox: sêÂ³ ler êÂ· editar na pasta êÂ· acesso total |
| `codex -a on-request` êÂ· `-a never` | quando pedir aprovaêÂ§êÂ£o |
| `codex --approve-for-me` | aprovaêÂ§êÂµes passam por revisêÂ£o automêÂ¡tica (com sandbox workspace-write) |
| `codex resume` êÂ· `codex resume --last` | retomar conversa |
| `codex mcp list` êÂ· `codex mcp add <nome> -- <comando>` | conexêÂµes MCP |
| `codex plugin list` êÂ· `codex plugin add <nome>` êÂ· `codex plugin remove <nome>` | plugins pelo terminal |
| `codex doctor` | diagnêÂ³stico da instalaêÂ§êÂ£o |
| `codex login` | entrar com a conta ChatGPT (assinatura) |
| `~/.codex/config.toml` com `model = "gpt-6-astra"` e `model_reasoning_effort = "medium"` | config global |
| Modelos no catêÂ¡logo: **GPT-6-Astra** (mais forte, mais cota), **GPT-6.1-Sol** (o "cavalo de trabalho" do dia a dia), **GPT-6-Luna** (rêÂ¡pido e barato, tarefas fêÂ¡ceis); geraêÂ§êÂ£o anterior: GPT-5.6-Sol/Terra/Luna | mêÂ³dulo 3.1 |
| EsforêÂ§o: `low`, `medium`, `high`, `xhigh`, `max`, `ultra` (ultra = raciocêÂ­nio mêÂ¡ximo com delegaêÂ§êÂ£o automêÂ¡tica de tarefas; Luna vai atêÂ© `max`) | mêÂ³dulo 3.2 |
| Modo rêÂ¡pido ("Fast"): **2êâ mais velocidade, mais consumo de cota** | mêÂ³dulo 3.2 |
| Recursos estêÂ¡veis: metas (`/goal`), modo rêÂ¡pido, uso de navegador | mêÂ³dulos 1.4, 3.2, 4.1 |
| App desktop: projetos na barra lateral, seletor de modelo/esforêÂ§o/permissêÂ£o embaixo da caixa de mensagem, Plugins, navegador embutido, Sites, Agendadas, modo de voz, acesso remoto pelo app do ChatGPT no celular | descrever sem prometer o nome exato do botêÂ£o: "o nome do botêÂ£o pode mudar entre versêÂµes" |
| PermissêÂµes no app: **Pedir aprovaêÂ§êÂ£o** (pergunta antes de editar fora da pasta e de usar a internet) êÂ· **Aprovar por mim** (sêÂ³ pergunta quando a aêÂ§êÂ£o parece arriscada: apagar, chamadas externas) êÂ· **Acesso total** (nêÂ£o pergunta nada) | mêÂ³dulo 3.3 |

**Proibido:** inventar comando, flag, preêÂ§o em dêÂ³lar ou saêÂ­da de terminal. PreêÂ§o de API: sêÂ³ dizer que a API cobra por milhêÂ£o de tokens, que tokens de saêÂ­da custam mais que os de entrada, que o modelo mais forte custa mais, e que **assinatura sai muito mais barata que API para uso pessoal**. Prompt copiêÂ¡vel êÂ© sempre um **pedido em portuguêÂªs para colar no Codex** (isso nêÂ£o tem risco de ser inventado). Comando de terminal sêÂ³ da tabela acima.

## IlustraêÂ§êÂ£o (pedido do usuêÂ¡rio)

- **Todo têÂ³pico tem ê¢â°Â¥1 ilustraêÂ§êÂ£o SVG inline** (6 têÂ³picos = ê¢â°Â¥6 SVGs por mêÂ³dulo), no estilo de `SVG-FUTURISTA.md`: cor da trilha + ciano `#38bdf8`, grid, glow, `role="img"` + `aria-label` que descreve, `class="w-full h-auto"`, seguido de `<p class="text-sm text-neutral-400 mb-6"><strong class="text-neutral-300">Como ler o desenho:</strong> ê¢â¬Â¦</p>`.
- IDs de `<pattern>/<filter>/<marker>` êÂºnicos na pêÂ¡gina: prefixo `m<T><M><letra>-` (ex.: `m31a-grid`, `m31b-glow`).
- Variar o tipo de desenho: ciclo, fluxo, comparaêÂ§êÂ£o lado a lado, pasta/êÂ¡rvore de arquivos, mock de tela do app (janela com barra lateral e caixa de mensagem), escada, fan-out, linha do tempo, painel de controle (sliders), etc. Nada de desenho repetido.
- AlêÂ©m dos SVGs, cada mêÂ³dulo tem uma imagem de abertura em `curso/trilhaN/assets/img/modulo-N-M.png` (gerada êÂ  parte pelo orquestrador; o autor sêÂ³ coloca a tag, ver abaixo).

Tag da imagem de abertura (logo depois do `</header>`, antes do grid principal):
```html
  <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-10">
    <figure class="rounded-2xl overflow-hidden border border-<cor>-500/30">
      <img src="assets/img/modulo-N-M.png" alt="<descriêÂ§êÂ£o do que a cena mostra e o que ensina>" class="w-full h-auto" loading="lazy" width="1536" height="640">
    </figure>
  </div>
```

## Estrutura de cada mêÂ³dulo (copiar do modelo congelado)

`<!--TITLE: têÂ­tulo -->` na 1êÂª linha êÂ· breadcrumb êÂ· header com `data-ARCKHê-module`/`-track`, 4 stats, meter êÂ· figura de abertura êÂ· `<main>` com 6 `<section id="topico-N" data-ARCKHê-topic="modulo-T-M#topico-N">` (h2 `text-2xl font-bold flex-1` com o têÂ­tulo EXATO do mapa, botêÂ£o dêÂºvida, parêÂ¡grafos com `data-ARCKHê-block="mT-M-tN-pK"`, ê¢â°Â¥1 SVG, legenda, componentes variados, marcar-lido) êÂ· resumo êÂ· aside TOC êÂ· `<!--CHECKS-->` com `ARCKHê.registerCheck` do teste rêÂ¡pido.
Profundidade: 500ê¢â¬â850 linhas por arquivo de corpo montado; ê¢â°Â¥2 grids ê¢Åâ/ê¢Åâ, ê¢â°Â¥1 timeline (passos numerados), ê¢â°Â¥2 tip boxes, ê¢â°Â¥1 code box "copia e cola" com **Objetivo / bloco / Como verificar** (rêÂ³tulo literal "Como verificar"), ê¢â°Â¥1 "ê°Å¸â â¢ Novo aqui?", 1 teste rêÂ¡pido de 3 opêÂ§êÂµes.
êÅ¡ltimo mêÂ³dulo de cada trilha: botêÂ£o final aponta para a trilha seguinte (`../trilha<N+1>/index.html`); o 4.5 aponta para `../../index.html`.

## MAPA CONGELADO (têÂ­tulos exatos dos h2)

### Trilha 1 ê¢â¬â Fundamentos (emerald)
- **1.1 [Projetos: a pasta que lembra de vocêÂª]** ê°Å¸ââê¯Â¸Â
  1. Entenda o problema do chat que esquece
  2. Veja que um projeto êÂ© sêÂ³ uma pasta
  3. Abra sua primeira pasta no Codex
  4. Organize a pasta para o Codex achar tudo
  5. PeêÂ§a um resumo do que vocêÂªs jêÂ¡ fizeram
  6. Evite os erros comuns com projetos
- **1.2 [AGENTS.md: as regras da casa]** ê°Å¸âÅ
  1. Descubra o que êÂ© um arquivo .md
  2. Entenda quando o Codex lêÂª o AGENTS.md
  3. Escreva quem vocêÂª êÂ© e o que o agente faz
  4. Monte o mapa de rotas do projeto
  5. Use um AGENTS.md por projeto
  6. Revise e melhore suas regras
- **1.3 [O ciclo do agente]** ê°Å¸ââ
  1. Entenda o que êÂ© um harness
  2. Siga o ciclo pensar, agir, responder
  3. Abra o registro do que ele fez
  4. Aprenda olhando o agente trabalhar
  5. Diferencie regras de memêÂ³rias
  6. FaêÂ§a um pedido e acompanhe o ciclo
- **1.4 [/goal: um objetivo atêÂ© o fim]** ê°Å¸Å½Â¯
  1. Entenda o que muda com um objetivo
  2. Escreva um objetivo verificêÂ¡vel
  3. Use objetivos subjetivos com cuidado
  4. Rode seu primeiro /goal
  5. Saia do caminho sem perder o controle
  6. Saiba quando nêÂ£o usar /goal

### Trilha 2 ê¢â¬â Ambientes (blue)
- **2.1 [Local, nuvem e celular]** ê¢ËÂê¯Â¸Â
  1. Entenda o que êÂ© local
  2. Desvende o localhost
  3. Compare tarefa local e tarefa na nuvem
  4. Controle o Codex pelo celular
  5. Escolha onde rodar cada tarefa
  6. Evite o link que sêÂ³ abre na sua mêÂ¡quina
- **2.2 [Worktrees: cêÂ³pias para testar sem medo]** ê°Å¸ÅÂ¿
  1. Entenda o risco de mexer no original
  2. Veja o que êÂ© uma worktree
  3. ConheêÂ§a branch e main sem medo
  4. Crie uma worktree no Codex
  5. Junte o resultado de volta
  6. Saiba quando vocêÂª nêÂ£o precisa disso
- **2.3 [A pasta .codex: configuraêÂ§êÂµes]** ê¢Å¡â¢ê¯Â¸Â
  1. Encontre a pasta .codex
  2. Separe projeto de usuêÂ¡rio
  3. Leia o config.toml sem medo
  4. Saiba o que fica na pasta global
  5. PeêÂ§a ao Codex para ajustar a configuraêÂ§êÂ£o
  6. Proteja o que nêÂ£o deve sair da mêÂ¡quina

### Trilha 3 ê¢â¬â Controle e personalizaêÂ§êÂ£o (purple)
- **3.1 [Modelos: forêÂ§a e custo]** ê°Å¸Â§Â 
  1. Entenda que cada modelo tem forêÂ§a e preêÂ§o
  2. ConheêÂ§a a famêÂ­lia de modelos do Codex
  3. Entenda tokens de entrada e de saêÂ­da
  4. Diferencie assinatura de API
  5. Troque de modelo no meio da conversa
  6. Escolha o modelo pela tarefa
- **3.2 [EsforêÂ§o e modo rêÂ¡pido]** ê°Å¸Å½Å¡ê¯Â¸Â
  1. Entenda o que êÂ© nêÂ­vel de esforêÂ§o
  2. ConheêÂ§a a escada de low a ultra
  3. Veja por que mais esforêÂ§o gasta mais cota
  4. Use o modo rêÂ¡pido com consciêÂªncia
  5. Combine modelo e esforêÂ§o
  6. Monte sua tabela pessoal
- **3.3 [PermissêÂµes: quanto ele faz sozinho]** ê°Å¸Å¡Â¦
  1. Entenda por que o agente pede licenêÂ§a
  2. ConheêÂ§a os trêÂªs modos de permissêÂ£o
  3. Comece pedindo aprovaêÂ§êÂ£o para tudo
  4. Passe para a aprovaêÂ§êÂ£o automêÂ¡tica
  5. Saiba quando usar acesso total
  6. Bloqueie aêÂ§êÂµes especêÂ­ficas na configuraêÂ§êÂ£o
- **3.4 [Skills: receitas reutilizêÂ¡veis]** ê°Å¸ÂÂ³
  1. Entenda a skill como receita
  2. Abra um SKILL.md por dentro
  3. Crie sua primeira skill
  4. Chame a skill por texto ou por barra
  5. Melhore a skill com feedback
  6. Encadeie skills num fluxo maior
- **3.5 [A pasta .agents e a vinda do Claude Code]** ê°Å¸Â§Â³
  1. Encontre a pasta .agents
  2. Separe skills do projeto e skills globais
  3. FaêÂ§a a skill usar outros arquivos
  4. Traga seu projeto do Claude Code
  5. Mantenha um projeto que serve a qualquer agente
  6. Organize sua biblioteca de skills
- **3.6 [Plugins: conecte seus aplicativos]** ê°Å¸Â§Â©
  1. Entenda o que êÂ© um plugin
  2. Conecte seu primeiro aplicativo
  3. Busque o plugin que vocêÂª precisa
  4. Use o plugin numa conversa
  5. Saiba o que fazer quando nêÂ£o hêÂ¡ plugin
  6. Cuide da seguranêÂ§a das conexêÂµes

### Trilha 4 ê¢â¬â Ferramentas e escala (amber)
- **4.1 [Navegador: o Codex usa sites por vocêÂª]** ê°Å¸ÅÂ
  1. ConheêÂ§a o navegador dentro do Codex
  2. FaêÂ§a login uma vez e reutilize
  3. PeêÂ§a uma tarefa num site sem integraêÂ§êÂ£o
  4. Entenda como o agente enxerga a tela
  5. Escolha entre plugin, API e navegador
  6. Use o navegador com regras
- **4.2 [Sites: do localhost para o mundo]** ê°Å¸Å¡â¬
  1. Entenda o que êÂ© publicar um site
  2. Transforme um localhost em site
  3. Decida quem pode abrir
  4. Acompanhe as visitas
  5. Ligue um domêÂ­nio e um banco de dados
  6. Publique com responsabilidade
- **4.3 [Subagentes: delegue em paralelo]** ê°Å¸ÂÂ
  1. Entenda o que êÂ© delegar
  2. Veja o agente principal e os ajudantes
  3. Use um modelo mais barato nos ajudantes
  4. Acompanhe cada subagente
  5. Junte os resultados
  6. Saiba quando dividir e quando nêÂ£o
- **4.4 [Tarefas agendadas: o Codex no piloto]** ê¢ÂÂ°
  1. Entenda o que êÂ© uma tarefa agendada
  2. Veja que a tarefa êÂ© um pedido com horêÂ¡rio
  3. Crie sua primeira tarefa
  4. Escolha projeto, conversa e frequêÂªncia
  5. PeêÂ§a ao Codex para criar a tarefa
  6. Coloque limites no que roda sozinho
- **4.5 [Modo de voz: tudo junto]** ê°Å¸Å½â¢ê¯Â¸Â
  1. Entenda o modo de voz
  2. Comece uma conversa por voz
  3. Mande trabalho para outras conversas
  4. Use a voz no celular
  5. Veja os 18 conceitos num pedido sêÂ³
  6. Monte sua rotina com o Codex
