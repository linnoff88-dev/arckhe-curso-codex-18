# SPEC â€” Codex: os 18 conceitos essenciais (formato-curso-v2)

Curso ARCKHÉ AI (aberto e gratuito). TÃ­tulo exato: **Codex: os 18 conceitos essenciais**. courseId = `cx18`.
Skill de formato: `~/.claude/skills/formato-curso-v2/` (erros crÃ­ticos #1â€“#31 valem).
Modelos congelados para copiar a estrutura: `~/projetos/curso-agent-runtime/context/corpos/modulo-1-1.html` (mÃ³dulo) e `.../trilha1.html` (index de trilha). Copiar a ESTRUTURA e as classes, nunca o conteÃºdo.

## REGRA DURA â€” sem fontes

- **NÃ£o citar nenhuma fonte**: nenhum vÃ­deo, canal, autor, criador, post, "segundo fulano", "num vÃ­deo que circulou". Nenhum link para YouTube. O curso Ã© autoral.
- NÃ£o citar nomes de projetos ou pessoas de terceiros.
- Exemplos usam sÃ³ as personagens abaixo.

## PÃºblico e tom

- Comunidade ARCKHÉ AI, 30+, jÃ¡ usa ChatGPT/Claude no navegador, **nunca usou o Codex**, nÃ£o Ã© programador. Cada termo tÃ©cnico Ã© definido na 1Âª vez (box "ðŸ†• Novo aqui?").
- Tom: direto, frases curtas, parÃ¡grafos de 2â€“4 linhas, sem coachzinho, portuguÃªs correto com acentos. Imperativo nos tÃ­tulos dos tÃ³picos.
- Personagens fixos:
  - **Paula, 45, consultora de RH**, trabalha sozinha. O projeto dela no Codex Ã© a pasta `paula-escritorio` (clientes, propostas, modelos de e-mail, posts do LinkedIn).
  - **Rui, 52, dono de uma loja de materiais de construÃ§Ã£o**. Projeto `loja-rui` (planilha de estoque em CSV, catÃ¡logo, promoÃ§Ãµes da semana, site simples da loja).

## Tese (atravessa o curso)

O Codex deixa de ser "um chat" quando vocÃª dÃ¡ a ele **uma pasta (projeto), regras (AGENTS.md), receitas (skills) e conexÃµes (plugins)**. A partir daÃ­ ele trabalha num **ciclo** (pensa â†’ usa ferramenta â†’ responde) e vocÃª escolhe **quanto ele pode fazer sozinho** (permissÃµes) e **quanto gastar** (modelo + esforÃ§o). Os 18 conceitos sÃ£o as peÃ§as desse sistema, em 4 partes.

## VocabulÃ¡rio fixo (um nome por conceito)

- **projeto** = a pasta aberta no Codex Â· **AGENTS.md** = regras da casa Â· **ciclo do agente** = pensar â†’ agir (ferramenta) â†’ responder, repetindo
- **harness** = o programa que dÃ¡ ferramentas e o ciclo ao modelo (o Codex Ã© um harness)
- **objetivo** = o que se passa no `/goal` Â· **local** = sÃ³ na sua mÃ¡quina Â· **nuvem** = num computador da OpenAI
- **worktree** = cÃ³pia de trabalho paralela do projeto Â· **`.codex/`** = configuraÃ§Ãµes (projeto ou usuÃ¡rio) Â· **`.agents/`** = skills (projeto ou usuÃ¡rio)
- **skill** = receita reutilizÃ¡vel (`SKILL.md`) Â· **plugin** = conexÃ£o pronta com um aplicativo Â· **subagente** = ajudante que o agente principal dispara
- **cota** = o limite semanal da assinatura (nÃ£o Ã© dÃ³lar) Â· **token** â‰ˆ 4 caracteres ou Â¾ de palavra

## FATOS VERIFICADOS (Codex CLI 0.159.2 nesta mÃ¡quina, 2026-10-05) â€” sÃ³ isto entra como comando

| Fato / comando (verbatim) | Uso no curso |
|---|---|
| `codex` (abre na pasta atual) Â· `codex "pedido"` | abrir um projeto |
| `codex exec "pedido"` | rodar sem tela (sem interaÃ§Ã£o) |
| `codex -C <pasta>` | usar outra pasta como raiz |
| `codex --worktree` | abrir a sessÃ£o numa worktree nova gerenciada |
| `codex -m gpt-6-astra` Â· `codex -m gpt-6-luna` | escolher modelo ao abrir |
| `codex -c model_reasoning_effort="high"` | mudar o esforÃ§o por uma sessÃ£o |
| `codex -s read-only` Â· `-s workspace-write` Â· `-s danger-full-access` | sandbox: sÃ³ ler Â· editar na pasta Â· acesso total |
| `codex -a on-request` Â· `-a never` | quando pedir aprovaÃ§Ã£o |
| `codex --approve-for-me` | aprovaÃ§Ãµes passam por revisÃ£o automÃ¡tica (com sandbox workspace-write) |
| `codex resume` Â· `codex resume --last` | retomar conversa |
| `codex mcp list` Â· `codex mcp add <nome> -- <comando>` | conexÃµes MCP |
| `codex plugin list` Â· `codex plugin add <nome>` Â· `codex plugin remove <nome>` | plugins pelo terminal |
| `codex doctor` | diagnÃ³stico da instalaÃ§Ã£o |
| `codex login` | entrar com a conta ChatGPT (assinatura) |
| `~/.codex/config.toml` com `model = "gpt-6-astra"` e `model_reasoning_effort = "medium"` | config global |
| Modelos no catÃ¡logo: **GPT-6-Astra** (mais forte, mais cota), **GPT-6.1-Sol** (o "cavalo de trabalho" do dia a dia), **GPT-6-Luna** (rÃ¡pido e barato, tarefas fÃ¡ceis); geraÃ§Ã£o anterior: GPT-5.6-Sol/Terra/Luna | mÃ³dulo 3.1 |
| EsforÃ§o: `low`, `medium`, `high`, `xhigh`, `max`, `ultra` (ultra = raciocÃ­nio mÃ¡ximo com delegaÃ§Ã£o automÃ¡tica de tarefas; Luna vai atÃ© `max`) | mÃ³dulo 3.2 |
| Modo rÃ¡pido ("Fast"): **2Ã— mais velocidade, mais consumo de cota** | mÃ³dulo 3.2 |
| Recursos estÃ¡veis: metas (`/goal`), modo rÃ¡pido, uso de navegador | mÃ³dulos 1.4, 3.2, 4.1 |
| App desktop: projetos na barra lateral, seletor de modelo/esforÃ§o/permissÃ£o embaixo da caixa de mensagem, Plugins, navegador embutido, Sites, Agendadas, modo de voz, acesso remoto pelo app do ChatGPT no celular | descrever sem prometer o nome exato do botÃ£o: "o nome do botÃ£o pode mudar entre versÃµes" |
| PermissÃµes no app: **Pedir aprovaÃ§Ã£o** (pergunta antes de editar fora da pasta e de usar a internet) Â· **Aprovar por mim** (sÃ³ pergunta quando a aÃ§Ã£o parece arriscada: apagar, chamadas externas) Â· **Acesso total** (nÃ£o pergunta nada) | mÃ³dulo 3.3 |

**Proibido:** inventar comando, flag, preÃ§o em dÃ³lar ou saÃ­da de terminal. PreÃ§o de API: sÃ³ dizer que a API cobra por milhÃ£o de tokens, que tokens de saÃ­da custam mais que os de entrada, que o modelo mais forte custa mais, e que **assinatura sai muito mais barata que API para uso pessoal**. Prompt copiÃ¡vel Ã© sempre um **pedido em portuguÃªs para colar no Codex** (isso nÃ£o tem risco de ser inventado). Comando de terminal sÃ³ da tabela acima.

## IlustraÃ§Ã£o (pedido do usuÃ¡rio)

- **Todo tÃ³pico tem â‰¥1 ilustraÃ§Ã£o SVG inline** (6 tÃ³picos = â‰¥6 SVGs por mÃ³dulo), no estilo de `SVG-FUTURISTA.md`: cor da trilha + ciano `#38bdf8`, grid, glow, `role="img"` + `aria-label` que descreve, `class="w-full h-auto"`, seguido de `<p class="text-sm text-neutral-400 mb-6"><strong class="text-neutral-300">Como ler o desenho:</strong> â€¦</p>`.
- IDs de `<pattern>/<filter>/<marker>` Ãºnicos na pÃ¡gina: prefixo `m<T><M><letra>-` (ex.: `m31a-grid`, `m31b-glow`).
- Variar o tipo de desenho: ciclo, fluxo, comparaÃ§Ã£o lado a lado, pasta/Ã¡rvore de arquivos, mock de tela do app (janela com barra lateral e caixa de mensagem), escada, fan-out, linha do tempo, painel de controle (sliders), etc. Nada de desenho repetido.
- AlÃ©m dos SVGs, cada mÃ³dulo tem uma imagem de abertura em `curso/trilhaN/assets/img/modulo-N-M.png` (gerada Ã  parte pelo orquestrador; o autor sÃ³ coloca a tag, ver abaixo).

Tag da imagem de abertura (logo depois do `</header>`, antes do grid principal):
```html
  <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-10">
    <figure class="rounded-2xl overflow-hidden border border-<cor>-500/30">
      <img src="assets/img/modulo-N-M.png" alt="<descriÃ§Ã£o do que a cena mostra e o que ensina>" class="w-full h-auto" loading="lazy" width="1536" height="640">
    </figure>
  </div>
```

## Estrutura de cada mÃ³dulo (copiar do modelo congelado)

`<!--TITLE: tÃ­tulo -->` na 1Âª linha Â· breadcrumb Â· header com `data-ARCKHÉ-module`/`-track`, 4 stats, meter Â· figura de abertura Â· `<main>` com 6 `<section id="topico-N" data-ARCKHÉ-topic="modulo-T-M#topico-N">` (h2 `text-2xl font-bold flex-1` com o tÃ­tulo EXATO do mapa, botÃ£o dÃºvida, parÃ¡grafos com `data-ARCKHÉ-block="mT-M-tN-pK"`, â‰¥1 SVG, legenda, componentes variados, marcar-lido) Â· resumo Â· aside TOC Â· `<!--CHECKS-->` com `ARCKHÉ.registerCheck` do teste rÃ¡pido.
Profundidade: 500â€“850 linhas por arquivo de corpo montado; â‰¥2 grids âœ“/âœ—, â‰¥1 timeline (passos numerados), â‰¥2 tip boxes, â‰¥1 code box "copia e cola" com **Objetivo / bloco / Como verificar** (rÃ³tulo literal "Como verificar"), â‰¥1 "ðŸ†• Novo aqui?", 1 teste rÃ¡pido de 3 opÃ§Ãµes.
Ãšltimo mÃ³dulo de cada trilha: botÃ£o final aponta para a trilha seguinte (`../trilha<N+1>/index.html`); o 4.5 aponta para `../../index.html`.

## MAPA CONGELADO (tÃ­tulos exatos dos h2)

### Trilha 1 â€” Fundamentos (emerald)
- **1.1 [Projetos: a pasta que lembra de vocÃª]** ðŸ—‚ï¸
  1. Entenda o problema do chat que esquece
  2. Veja que um projeto Ã© sÃ³ uma pasta
  3. Abra sua primeira pasta no Codex
  4. Organize a pasta para o Codex achar tudo
  5. PeÃ§a um resumo do que vocÃªs jÃ¡ fizeram
  6. Evite os erros comuns com projetos
- **1.2 [AGENTS.md: as regras da casa]** ðŸ“œ
  1. Descubra o que Ã© um arquivo .md
  2. Entenda quando o Codex lÃª o AGENTS.md
  3. Escreva quem vocÃª Ã© e o que o agente faz
  4. Monte o mapa de rotas do projeto
  5. Use um AGENTS.md por projeto
  6. Revise e melhore suas regras
- **1.3 [O ciclo do agente]** ðŸ”„
  1. Entenda o que Ã© um harness
  2. Siga o ciclo pensar, agir, responder
  3. Abra o registro do que ele fez
  4. Aprenda olhando o agente trabalhar
  5. Diferencie regras de memÃ³rias
  6. FaÃ§a um pedido e acompanhe o ciclo
- **1.4 [/goal: um objetivo atÃ© o fim]** ðŸŽ¯
  1. Entenda o que muda com um objetivo
  2. Escreva um objetivo verificÃ¡vel
  3. Use objetivos subjetivos com cuidado
  4. Rode seu primeiro /goal
  5. Saia do caminho sem perder o controle
  6. Saiba quando nÃ£o usar /goal

### Trilha 2 â€” Ambientes (blue)
- **2.1 [Local, nuvem e celular]** â˜ï¸
  1. Entenda o que Ã© local
  2. Desvende o localhost
  3. Compare tarefa local e tarefa na nuvem
  4. Controle o Codex pelo celular
  5. Escolha onde rodar cada tarefa
  6. Evite o link que sÃ³ abre na sua mÃ¡quina
- **2.2 [Worktrees: cÃ³pias para testar sem medo]** ðŸŒ¿
  1. Entenda o risco de mexer no original
  2. Veja o que Ã© uma worktree
  3. ConheÃ§a branch e main sem medo
  4. Crie uma worktree no Codex
  5. Junte o resultado de volta
  6. Saiba quando vocÃª nÃ£o precisa disso
- **2.3 [A pasta .codex: configuraÃ§Ãµes]** âš™ï¸
  1. Encontre a pasta .codex
  2. Separe projeto de usuÃ¡rio
  3. Leia o config.toml sem medo
  4. Saiba o que fica na pasta global
  5. PeÃ§a ao Codex para ajustar a configuraÃ§Ã£o
  6. Proteja o que nÃ£o deve sair da mÃ¡quina

### Trilha 3 â€” Controle e personalizaÃ§Ã£o (purple)
- **3.1 [Modelos: forÃ§a e custo]** ðŸ§ 
  1. Entenda que cada modelo tem forÃ§a e preÃ§o
  2. ConheÃ§a a famÃ­lia de modelos do Codex
  3. Entenda tokens de entrada e de saÃ­da
  4. Diferencie assinatura de API
  5. Troque de modelo no meio da conversa
  6. Escolha o modelo pela tarefa
- **3.2 [EsforÃ§o e modo rÃ¡pido]** ðŸŽšï¸
  1. Entenda o que Ã© nÃ­vel de esforÃ§o
  2. ConheÃ§a a escada de low a ultra
  3. Veja por que mais esforÃ§o gasta mais cota
  4. Use o modo rÃ¡pido com consciÃªncia
  5. Combine modelo e esforÃ§o
  6. Monte sua tabela pessoal
- **3.3 [PermissÃµes: quanto ele faz sozinho]** ðŸš¦
  1. Entenda por que o agente pede licenÃ§a
  2. ConheÃ§a os trÃªs modos de permissÃ£o
  3. Comece pedindo aprovaÃ§Ã£o para tudo
  4. Passe para a aprovaÃ§Ã£o automÃ¡tica
  5. Saiba quando usar acesso total
  6. Bloqueie aÃ§Ãµes especÃ­ficas na configuraÃ§Ã£o
- **3.4 [Skills: receitas reutilizÃ¡veis]** ðŸ³
  1. Entenda a skill como receita
  2. Abra um SKILL.md por dentro
  3. Crie sua primeira skill
  4. Chame a skill por texto ou por barra
  5. Melhore a skill com feedback
  6. Encadeie skills num fluxo maior
- **3.5 [A pasta .agents e a vinda do Claude Code]** ðŸ§³
  1. Encontre a pasta .agents
  2. Separe skills do projeto e skills globais
  3. FaÃ§a a skill usar outros arquivos
  4. Traga seu projeto do Claude Code
  5. Mantenha um projeto que serve a qualquer agente
  6. Organize sua biblioteca de skills
- **3.6 [Plugins: conecte seus aplicativos]** ðŸ§©
  1. Entenda o que Ã© um plugin
  2. Conecte seu primeiro aplicativo
  3. Busque o plugin que vocÃª precisa
  4. Use o plugin numa conversa
  5. Saiba o que fazer quando nÃ£o hÃ¡ plugin
  6. Cuide da seguranÃ§a das conexÃµes

### Trilha 4 â€” Ferramentas e escala (amber)
- **4.1 [Navegador: o Codex usa sites por vocÃª]** ðŸŒ
  1. ConheÃ§a o navegador dentro do Codex
  2. FaÃ§a login uma vez e reutilize
  3. PeÃ§a uma tarefa num site sem integraÃ§Ã£o
  4. Entenda como o agente enxerga a tela
  5. Escolha entre plugin, API e navegador
  6. Use o navegador com regras
- **4.2 [Sites: do localhost para o mundo]** ðŸš€
  1. Entenda o que Ã© publicar um site
  2. Transforme um localhost em site
  3. Decida quem pode abrir
  4. Acompanhe as visitas
  5. Ligue um domÃ­nio e um banco de dados
  6. Publique com responsabilidade
- **4.3 [Subagentes: delegue em paralelo]** ðŸ
  1. Entenda o que Ã© delegar
  2. Veja o agente principal e os ajudantes
  3. Use um modelo mais barato nos ajudantes
  4. Acompanhe cada subagente
  5. Junte os resultados
  6. Saiba quando dividir e quando nÃ£o
- **4.4 [Tarefas agendadas: o Codex no piloto]** â°
  1. Entenda o que Ã© uma tarefa agendada
  2. Veja que a tarefa Ã© um pedido com horÃ¡rio
  3. Crie sua primeira tarefa
  4. Escolha projeto, conversa e frequÃªncia
  5. PeÃ§a ao Codex para criar a tarefa
  6. Coloque limites no que roda sozinho
- **4.5 [Modo de voz: tudo junto]** ðŸŽ™ï¸
  1. Entenda o modo de voz
  2. Comece uma conversa por voz
  3. Mande trabalho para outras conversas
  4. Use a voz no celular
  5. Veja os 18 conceitos num pedido sÃ³
  6. Monte sua rotina com o Codex
