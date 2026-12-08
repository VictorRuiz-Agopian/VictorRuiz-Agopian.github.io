# Portfólio — Victor Hugo Ruiz Agopian

Portfólio de Victor Hugo Ruiz Agopian, desenvolvedor júnior em Florianópolis/SC.

🌐 **Site no ar:** https://portfoliovictorruiz.com.br
💼 **LinkedIn:** https://www.linkedin.com/in/victor-ruiz-agopian-499857231/
🐙 **GitHub:** https://github.com/VictorRuiz-Agopian

## Estrutura do repositório

```
.
├── index.html                  # Site do portfólio (arquivo único, autocontido)
├── CNAME                       # Domínio próprio: portfoliovictorruiz.com.br
├── agenda-futura-tech/         # Agenda interativa de evento fictício
├── controle-financeiro/        # App full-stack de finanças pessoais
│   ├── index.html              # Demo do app (arquivo único)
│   └── server/                 # Backend em Python (FastAPI + SQLite)
├── dashboard-de-dados/         # Dashboard com dados do IBGE (PNAD Contínua)
├── landing-page-agendafacil/   # Landing page com demo de agendamento
└── demo-organizador-de-arquivos/  # Demo + script Python de automação
```

## Projetos

1. **Controle Financeiro** — App full-stack de finanças pessoais: cadastro, edição e exclusão de transações, categorias, saldo, resumo mensal e gráfico. Front-end em JavaScript (`index.html` único) e back-end em Python (FastAPI + SQLite). O demo online guarda os dados só no navegador de cada visitante (localStorage) e não depende de servidor. [`controle-financeiro/`](controle-financeiro/)
2. **Agenda Futura Tech** — Agenda interativa de um evento fictício de tecnologia (3 dias, 3 palcos, 48 itens), em HTML, CSS e JavaScript. [`agenda-futura-tech/`](agenda-futura-tech/)
3. **Dashboard de Dados** — Dashboard da taxa de desocupação no Brasil por região, com dados reais do IBGE (PNAD Contínua, 2012–2025), tabela completa e exportação em CSV. [`dashboard-de-dados/`](dashboard-de-dados/)
4. **Landing Page AgendaFácil** — Landing page responsiva para um serviço fictício de agendamento online, com demonstração interativa de agendamento. [`landing-page-agendafacil/`](landing-page-agendafacil/)
5. **Automação em Python — Organizador de Arquivos** — Script em Python puro que organiza arquivos por tipo e data, com demonstração interativa. O script está solto na pasta, pronto para usar. [`demo-organizador-de-arquivos/`](demo-organizador-de-arquivos/)

Cada projeto tem seu próprio `README.md` explicando o que é, a stack e como rodar.

## Como rodar localmente

```bash
# Clonar e servir o site
git clone https://github.com/VictorRuiz-Agopian/VictorRuiz-Agopian.github.io.git
cd VictorRuiz-Agopian.github.io
python -m http.server
# Abrir http://localhost:8000
```

Cada projeto também abre sozinho: basta abrir o `index.html` da pasta no navegador (ou servir aquela pasta com `python -m http.server`). O backend do Controle Financeiro roda separado — veja [`controle-financeiro/server/README.md`](controle-financeiro/server/README.md). O demo online não usa o backend: os dados ficam salvos só no navegador de cada visitante.

## Currículo

O botão "Baixar currículo" do portfólio baixa o arquivo `curriculo-victorruizagopian.pdf`, embutido no `index.html` do site.

## Tecnologias

HTML, CSS, JavaScript, Python, FastAPI, SQLite, SQL.

## Contato

- E-mail: victortchaos1903@gmail.com
- LinkedIn: https://www.linkedin.com/in/victor-ruiz-agopian-499857231/
- GitHub: https://github.com/VictorRuiz-Agopian
