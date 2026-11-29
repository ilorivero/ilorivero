# Como colocar o Pac-Man, o Breakout e o Galaga no seu perfil do GitHub

Este repositório usa a ação [abozanona/pacman-contribution-graph](https://github.com/abozanona/pacman-contribution-graph) para gerar três animações em SVG (Scalable Vector Graphics) a partir do seu gráfico de contribuições: o Pac-Man comendo os quadradinhos, o Breakout quebrando-os como tijolos e o Galaga atirando neles.

## 1. Crie o repositório de perfil

Crie um repositório **público** com o **mesmo nome do seu usuário** (ex.: `seu-usuario/seu-usuario`). O GitHub mostra o `README.md` desse repositório na sua página de perfil.

## 2. Adicione o workflow

Crie o arquivo `.github/workflows/arcade.yml` com o conteúdo do [arcade.yml deste repositório](.github/workflows/arcade.yml). Não é preciso alterar nada: o usuário é lido automaticamente de `github.repository_owner`.

O workflow:
- roda a cada 5 horas, a cada push no `main` e manualmente pela aba **Actions** → **Run workflow**;
- gera `pacman-contribution-graph.svg`, `breakout-contribution-graph.svg`, `galaga-contribution-graph.svg` e as versões `-dark.svg`;
- publica esses arquivos no branch `output` (o `main` não é alterado).

A permissão de escrita (`contents: write`) já está declarada no próprio arquivo, então não é preciso mudar nada em **Settings**.

> Seu branch principal se chama `master`? Troque `main` por `master` no bloco `push:` do workflow.

## 3. Mostre as animações no README

No `README.md`, cole o trecho abaixo trocando `SEU_USUARIO` pelo seu usuário:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/pacman-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/pacman-contribution-graph.svg" />
  <img alt="Pac-Man comendo o gráfico de contribuições" src="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/pacman-contribution-graph.svg" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/breakout-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/breakout-contribution-graph.svg" />
  <img alt="Breakout quebrando o gráfico de contribuições" src="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/breakout-contribution-graph.svg" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/galaga-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/galaga-contribution-graph.svg" />
  <img alt="Galaga atirando no gráfico de contribuições" src="https://raw.githubusercontent.com/SEU_USUARIO/SEU_USUARIO/output/galaga-contribution-graph.svg" />
</picture>
```

O elemento `<picture>` troca automaticamente entre a versão clara e a escura conforme o tema de quem visita o perfil.

## 4. Rode pela primeira vez

Faça um commit no `main` (ou vá em **Actions** → **Arcade Contribution Graphs** → **Run workflow**). Em menos de um minuto o branch `output` é criado e as animações aparecem no seu perfil.

## Quer menos jogos, ou outros?

Altere a linha `games:` do workflow (ex.: `'pacman'` ou `'pacman,galaga'`) e remova o `<picture>` correspondente do README. A ação também aceita `puzzle-bobble`, `bomberman` e `minesweeper`; os arquivos seguem o padrão `<jogo>-contribution-graph.svg` e `<jogo>-contribution-graph-dark.svg`.

## Créditos

- Animações: [abozanona/pacman-contribution-graph](https://github.com/abozanona/pacman-contribution-graph)
- Publicação no branch `output`: [crazy-max/ghaction-github-pages](https://github.com/crazy-max/ghaction-github-pages)
- Ideia original (cobrinha): [tutorial de Henrique Lopes no DEV](https://dev.to/henriquelopes42/como-adicionar-o-snake-game-jogo-da-cobrinha-no-seu-perfil-do-github-40m2)
