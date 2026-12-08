# Dashboard de Dados — Taxa de Desocupação no Brasil

Dashboard da taxa de desocupação no Brasil com dados reais da **PNAD Contínua/IBGE** — projeto demonstrativo do portfólio de Victor Hugo Ruiz Agopian.

## O que é

Visualização das **médias anuais da taxa de desocupação de 2012 a 2025**, para o **Brasil e as 5 regiões** (Norte, Nordeste, Centro-Oeste, Sudeste e Sul). Fonte: IBGE, PNAD Contínua — Retrospectiva 2012–2025.

## Recursos

- **Gráfico de linhas** — evolução anual da taxa, com botões para mostrar ou esconder cada região.
- **Gráfico de barras** — comparativo por região em um ano, com seletor de ano.
- **3 insights calculados** — "2025: o menor desemprego da série", "O pico de 2021 foi regionalmente desigual" e "A distância entre Sul e Nordeste persiste".
- **Tabela completa** — todos os valores anuais por região.
- **Exportação em CSV** — baixa o arquivo `taxa-desocupacao-brasil-2012-2025-pnad-continua.csv` com os dados da tabela.

## Stack

HTML, CSS e JavaScript (sem dependências, tudo em um único `index.html`).

## Como rodar

Abra o `index.html` direto no navegador, ou sirva a pasta com um servidor local:

```bash
python -m http.server
```

Depois acesse `http://localhost:8000` no navegador.
