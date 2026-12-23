# CLAUDE.md, portfolio (fabianofilho.com)

Site estático do Fabiano (GitHub Pages, domínio em CNAME): index.html único na raiz, mais o blog Perspectives gerado de posts/*.md.
Branch padrão: master (não main). Push em master publica o site em produção.

## Estado e turno da noite
- Estado: ler TODO.md (EM PROGRESSO, depois PROXIMOS PASSOS NA ORDEM) e BACKLOG.md na raiz antes de agir. A /stop atualiza o TODO.md.
- Turno da noite (/night-review): branch noite/AAAA-MM-DD (criada a partir de master), relatório NOITE-AAAA-MM-DD.md na raiz, só commit local.
- Push de branch própria e PR em rascunho, quando o Fabiano pediu o trabalho: ok. Push na main, merge, deploy, publicação e envio externo: só com ok explícito dele (no turno da noite, nada disso). Aqui a "main" é a master.
- Segredo, .env e dado de paciente nunca entram em TODO, BACKLOG, CLAUDE.md ou relatório.

## Comandos
- `uv run scripts/build_blog.py`: gera perspectives/, feeds, sitemap e o link no menu.
- `uv run scripts/build_blog.py --check`: confere que o commitado bate com os posts.
- `uv run scripts/gera_favicon.py`: gera favicon.png, favicon-64.png e favicon.ico a partir de img/fermes-icone.png.

## Estrutura
- index.html: home.
- posts/AAAA-MM-DD-slug.md (inglês) e posts/AAAA-MM-DD-slug.pt.md (português): fonte do blog.
- perspectives/: saída gerada, não editar à mão.
- scripts/: build_blog.py, gera_favicon.py. img/: imagens.
- llms.txt, robots.txt, sitemap.xml e o .txt de chave de verificação (IndexNow) na raiz.
- README.md é o perfil do GitHub, não documentação do repo.

## Decisões
- Todo post do Perspectives sai em inglês e português: `AAAA-MM-DD-slug.md` e `AAAA-MM-DD-slug.pt.md`, mesmo slug e mesma data, `translation: true` na tradução. O build para com erro se faltar uma versão publicada (decisão de 23/12/2026).
- Depois de editar posts/*.md, rodar `uv run scripts/build_blog.py` e commitar o gerado junto.
- Mudou cargo, número de publicações ou data no index.html: conferir também README.md, llms.txt e o JSON-LD do head.
- Português com acentos, sem travessões, sem aspas tipográficas, sem reticências Unicode (site, posts e commits).
