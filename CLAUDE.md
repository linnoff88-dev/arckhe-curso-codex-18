# CLAUDE.md â€” curso-codex-18

Curso "Codex: os 18 conceitos essenciais" no formato `formato-curso-v2` (4 trilhas: 4 + 3 + 6 + 5 mÃ³dulos Ã— 6 tÃ³picos). courseId `cx18`.

- Regras, mapa congelado e fatos/comandos permitidos: `context/SPEC.md`. ConteÃºdo de cada conceito: `context/CONTEUDO.md`.
- **Sem citar fontes** (vÃ­deo, canal, autor): o curso Ã© autoral. O `lint.py` barra os termos mais Ã³bvios.
- Toda seÃ§Ã£o de tÃ³pico tem â‰¥1 SVG inline (o lint confere). Imagem de abertura por mÃ³dulo: `scripts/gerar-imagens.py` (ARCKHÉimg local, flux2-klein, sem texto na cena; conferir a imagem, o flux Ã s vezes escreve letras).
- As pÃ¡ginas sÃ£o **montadas**: edite `context/corpos/*.html`, rode `python3 scripts/montar.py` e `python3 scripts/lint.py` (precisa `LINT OK`). NÃ£o edite `curso/**/*.html` nem `index.html` Ã  mÃ£o.
- Navegador: `node scripts/checar-navegador.cjs http://127.0.0.1:PORTA` com servidor local numa porta livre.
- Sem API externa sem autorizaÃ§Ã£o explÃ­cita.
- Conta git: `linnoff88-dev <linnoff88-dev@gmail.com>`. Publicar = push; GitHub Pages serve da raiz (main).

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons

- flux2-klein escreve letras embaralhadas quando a cena tem placa, pergaminho ou livro: pedir sÃ³ pictogramas ("pure icons, no signs, no labels") e conferir a imagem antes de usar.
- `gh repo create --push` logo apÃ³s `git init` empurra `master`: rodar `git branch -M main` antes do primeiro push (senÃ£o o Pages recusa).
