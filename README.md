<p align="center">
  <img src="screenshots/logo.png" alt="Tecraft" width="420">
</p>

<h1 align="center">Tecraft <sup>BETA</sup></h1>

<p align="center">
  <strong>O guia de craft do Terraria direto no seu PC — grátis, offline e feito por fã.</strong><br>
  Chega de pausar o jogo pra abrir quinze abas da wiki.
</p>

<p align="center">
  <img src="screenshots/apresentacao.png" alt="Tela de apresentação do Tecraft" width="820">
</p>

## O que é o Tecraft

O Tecraft é um programa gratuito para Windows, feito por um fã brasileiro do Terraria, para ajudar quem joga a planejar crafts sem sair do jogo. Você pesquisa qualquer item, vê o mapa completo de tudo que precisa até chegar nele, marca o que já tem e o que já craftou, acompanha a ordem dos bosses e descobre onde encontrar cada mob — tudo offline, em português ou em inglês.

> **Versão beta:** o Tecraft está em testes. Pode ter bugs e coisas mudando de uma atualização pra outra. Se achar algum problema, avise — é assim que ele melhora.

## O que ele faz

- **Busca de itens em português e inglês** — mais de 6.300 itens e quase 3.950 receitas, com os nomes oficiais do jogo nos dois idiomas. Pesquise do jeito que você conhece o item.
- **Mapa de craft visual** — o item que você quer fica no centro e todas as peças se ligam em bolas e conexões, até os materiais mais básicos, com quantidades e estação de craft em cada etapa. Dá pra dar zoom, arrastar e clicar em qualquer peça pra ver onde ela é encontrada.
- **Marcação de progresso** — marque "já tenho" e "já craftei" em cada peça e veja a porcentagem do craft subir. Item não craftável abre a ficha de onde e como pegar.
- **Mundos com save próprio** — cada mundo guarda seus crafts, bosses e tema separados, sem bagunçar um com o outro.
- **Meu Progresso** — todos os crafts que você começou, com porcentagem. Completou tudo? O item ganha uma coroa. Dá pra reiniciar o craft quando quiser.
- **Ordem de bosses e eventos** — o mapa de progressão mostra qual é o próximo passo, o que cada boss libera e como invocar cada um.
- **Aba de mobs** — onde encontrar cada criatura (bioma, camada ou evento) e o que ela dropa.
- **Temas de bioma animados** — 11 temas com fundos do próprio jogo se movendo atrás da interface: Inferno, Overworld, Céu, Caverna, Shimmer, Oceano, Jungle, Gelo, Deserto, Corrupção e Carmesim.
- **Sons do jogo** — clique suave na navegação, rugido ao marcar um boss como vencido e moedas ao completar um craft. E tem um easter egg escondido no menu… clica no Calamity Mod pra ver.
- **4 modos de idioma** — tudo em português, só o sistema em português com itens em inglês, e os dois equivalentes em inglês.
- **100% offline e grátis** — sem login, sem cadastro, sem internet depois de baixar.

<p align="center">
  <img src="screenshots/mapa-de-craft.png" alt="Mapa de craft do Tecraft" width="820"><br>
  <em>O mapa de craft: todas as peças ligadas até o item final.</em>
</p>

<p align="center">
  <img src="screenshots/personalizar.png" alt="Personalização com tema Inferno" width="820"><br>
  <em>Temas de bioma com fundo animado do próprio jogo.</em>
</p>

## Como baixar e usar (Windows)

1. Vá até a aba **[Releases](../../releases)** aqui do GitHub e baixe o ZIP da versão mais recente (`tecraft-v2.6-windows.zip`).
2. Extraia a pasta inteira do ZIP em algum lugar do seu PC (não abra o programa de dentro do ZIP).
3. Abra o **`Tecraft.exe`**.
4. Se o Windows mostrar o aviso azul do **SmartScreen**, clique em **"Mais informações"** e depois em **"Executar assim mesmo"**. Isso acontece porque o programa é gratuito, feito por fã e não tem assinatura digital paga — não é vírus. Se ficar na dúvida, o código-fonte inteiro está aqui neste repositório pra qualquer um conferir.
5. Crie seu mundo, escolha o idioma nas configurações (engrenagem no canto superior) e comece a pesquisar.

Seus mundos e progresso ficam salvos no seu PC e continuam lá quando você atualizar o programa.

## Achou um bug? Tem uma ideia?

Abra uma **[Issue](../../issues)** aqui no GitHub contando:

- o que você fez,
- o que esperava que acontecesse,
- o que aconteceu de verdade (print ajuda muito),
- e a versão do Tecraft (fica em letras miúdas no canto da tela).

Sugestões de melhoria também são bem-vindas nas Issues.

## Apoie o projeto

O Tecraft é gratuito e vai continuar gratuito. Se ele te ajudou e você quiser apoiar o desenvolvimento, qualquer valor via Pix ajuda:

> **Chave Pix:** `silassousag17@gmail.com`

## Sobre o projeto e créditos

O Tecraft foi criado por **Sizinn**, fã brasileiro de Terraria, com a ajuda de inteligência artificial na programação e no design, a partir das ideias, testes e direção dele. A ideia é simples: ajudar a comunidade que ele faz parte.

- **Dados e imagens de itens, receitas, mobs e cenários:** [Terraria Wiki oficial](https://terraria.wiki.gg), com créditos à comunidade da wiki.
- **Logo e som do easter egg do Calamity Mod:** [wiki oficial do Calamity Mod](https://calamitymod.wiki.gg).
- **Terraria** é marca e propriedade da **Re-Logic**. **Calamity Mod** pertence à sua equipe de criadores.

> ⚠️ **Projeto de fã, sem afiliação:** o Tecraft não é afiliado, endossado nem patrocinado pela Re-Logic, pela 505 Games ou pela equipe do Calamity Mod. Toda a arte, ícones, sons e nomes do jogo pertencem aos seus respectivos donos. Veja os termos completos em [LICENSE](LICENSE).

## Para desenvolvedores

O código-fonte fica na pasta `app/` (HTML, CSS e JavaScript rodando em Electron). Para rodar localmente:

```bash
npm install
npx electron .
```

---

## Tecraft (English summary)

**Tecraft** is a free, offline Windows companion app for Terraria players, made by a Brazilian fan. Search any of 6,300+ items in Portuguese or English, see the full visual crafting map down to base materials, tick off what you already have and crafted, track boss progression and mob locations per world, and customize the interface with animated biome themes. Unofficial fan project — not affiliated with Re-Logic or the Calamity Mod team. Download the latest ZIP from the [Releases](../../releases) page, extract it and run `Tecraft.exe`.
