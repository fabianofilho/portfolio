# TODO, portfolio (fabianofilho.com)

Site estático do Fabiano (GitHub Pages) com home em index.html e blog Perspectives gerado de posts/*.md. Objetivo atual: manter o site consistente com o perfil público; sem trabalho em andamento registrado.

---

## STATUS ATUAL DO ROADMAP

### Concluido e deployado
- [x] **Blog Perspectives: estrutura em /perspectives/** (commit `e6f43b0`, PR #15)
- [x] **Perspectives em PT e EN, botão de idioma e hreflang** (commit `b2e375c`, PR #17)
- [x] **Posts publicados: The paper got cheap, The feature ceiling, A new seed** (commits `017fe8e`, `9414f24`, `ae6c318`)
- [x] **Perspectives em destaque na home (selo no menu e faixa)** (commit `d627c77`, PR #20)
- [x] **Cargo alinhado ao LinkedIn** (commit `19e9b16`, PR #23)
- [x] **Favicon PNG/ICO com o retrato do Fermes** (commit `789ad0c`, PR #25)

### EM PROGRESSO (parado aqui, para retomar)
- Nada registrado. Estado inferido do git: último commit 789ad0c (merge do PR #25).

### PROXIMOS PASSOS NA ORDEM
- [ ] **Conferir as branches remotas ainda não mergeadas na master**
  - Por que é o próximo: `git branch -r --no-merged origin/master` lista claude/add-aiscribr-project-APiM1, conteudo/livros-ajustes, fix/datas-perspectives-linkedin, perspectives-ferramenta-acerta, post-fc-data, post-fc-sem-updated e post-feature-ceiling. Algumas podem ter sido squash-mergeadas (inferido, não verificado); decidir o que fica e o que se apaga.
- [ ] **Conferir os números de destaque do README contra o site**
  - Por que: README.md tabela de destaque mostra "4+ artigos publicados", e os commits f97ab7c e 62a463b falam em 8+/9+ (inferido, não verificado contra o index.html). Conferir também llms.txt e o JSON-LD do head.

---

## INFRA
- Hospedagem: GitHub Pages, domínio em CNAME. Push em master publica.
- Build do blog: `uv run scripts/build_blog.py` (`--check` confere). Favicon: `uv run scripts/gera_favicon.py`.

## HISTORICO
- Não havia TODO.md, PROGRESS.md nem ROADMAP; este arquivo foi criado em 2026-12-13 a partir do git log e do README.
