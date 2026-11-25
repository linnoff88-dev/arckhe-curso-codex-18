# CLAUDE.md ê¢â¬â curso-codex-18

Curso "Codex: os 18 conceitos essenciais" no formato `formato-curso-v2` (4 trilhas: 4 + 3 + 6 + 5 mêÂ³dulos êâ 6 têÂ³picos). courseId `cx18`.

- Regras, mapa congelado e fatos/comandos permitidos: `context/SPEC.md`. ConteêÂºdo de cada conceito: `context/CONTEUDO.md`.
- **Sem citar fontes** (vêÂ­deo, canal, autor): o curso êÂ© autoral. O `lint.py` barra os termos mais êÂ³bvios.
- Toda seêÂ§êÂ£o de têÂ³pico tem ê¢â°Â¥1 SVG inline (o lint confere). Imagem de abertura por mêÂ³dulo: `scripts/gerar-imagens.py` (ARCKHêimg local, flux2-klein, sem texto na cena; conferir a imagem, o flux êÂ s vezes escreve letras).
- As pêÂ¡ginas sêÂ£o **montadas**: edite `context/corpos/*.html`, rode `python3 scripts/montar.py` e `python3 scripts/lint.py` (precisa `LINT OK`). NêÂ£o edite `curso/**/*.html` nem `index.html` êÂ  mêÂ£o.
- Navegador: `node scripts/checar-navegador.cjs http://127.0.0.1:PORTA` com servidor local numa porta livre.
- Sem API externa sem autorizaêÂ§êÂ£o explêÂ­cita.
- Conta git: `linnoff88-dev <linnoff88-dev@gmail.com>`. Publicar = push; GitHub Pages serve da raiz (main).

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons

- flux2-klein escreve letras embaralhadas quando a cena tem placa, pergaminho ou livro: pedir sêÂ³ pictogramas ("pure icons, no signs, no labels") e conferir a imagem antes de usar.
- `gh repo create --push` logo apêÂ³s `git init` empurra `master`: rodar `git branch -M main` antes do primeiro push (senêÂ£o o Pages recusa).
