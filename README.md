# portfoliovictorruiz.com.br

Exportação estática do portfólio de Victor Hugo Ruiz Agopian, gerada em 2026-12-07
a partir dos artefatos do Muse (site-portfolio + 5 projetos).

- `index.html` — portfólio (os 5 GIFs de demonstração estão embutidos; o CV em PDF
  e o script `.py` estão embutidos como data URI).
- `agenda-futura-tech/`, `dashboard-de-dados/`, `landing-page-agendafacil/`,
  `demo-organizador-de-arquivos/` — páginas estáticas de cada projeto.
- `controle-financeiro/` — app React (build estático `client/dist`); não usa backend:
  o estado vive só em memória e reinicia do zero a cada visita.
- `CNAME` — domínio personalizado do GitHub Pages.

Fonte da verdade: os artefatos no Muse. Para atualizar o site, exporte novamente
os artefatos e substitua os arquivos correspondentes aqui.
