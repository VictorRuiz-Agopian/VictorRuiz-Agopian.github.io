# Agenda Futura Tech

Agenda interativa (fictícia) de um evento de tecnologia — projeto demonstrativo do portfólio de Victor Hugo Ruiz Agopian.

## O que é

Uma agenda de 3 dias — **quarta-feira, 17 de março, quinta-feira, 18 de março e sexta-feira, 19 de março de 2027** — com **48 itens na programação**: 36 palestras, painéis, keynotes e workshops distribuídos em 3 palcos (**Palco 1, Palco 2 e Palco 3**), mais o painel de encerramento de cada dia e os intervalos compartilhados (credenciamento, almoço e happy hour).

Todos os nomes, eventos e horários são fictícios: os temas aparecem como "Tema palestra" e os palestrantes como "Palestrante 1", "Palestrante 2" etc. (16 palestrantes no total).

## Recursos

- **Abas por dia** — Dia 1, Dia 2 e Dia 3.
- **Filtros por palco e por formato** — Palestra, Painel, Workshop e Keynote.
- **Busca** — por título, palestrante ou tema.
- **Favoritos ("Minha agenda")** — marque as sessões com estrela e veja só as suas; os favoritos ficam salvos no navegador (localStorage).

## Stack

HTML, CSS e JavaScript (sem dependências, tudo em um único `index.html`).

## Como rodar

Abra o `index.html` direto no navegador, ou sirva a pasta com um servidor local:

```bash
python -m http.server
```

Depois acesse `http://localhost:8000` no navegador.
