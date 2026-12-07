# GTK Gráfica: regras do projeto

Landing page da GTK Gráfica, uma gráfica de São Paulo. É um único `index.html`, com as imagens em `img/`, publicado pelo GitHub Pages a partir da branch `main`.

- Site: https://khevynetec.github.io/gtk-printi/
- WhatsApp de pedidos: (11) 95585-4425 (`5511955854425`)
- Instagram: @gtkprintieartes · E-mail: gtkprinti@gmail.com

## Regras obrigatórias

Toda mudança precisa cumprir as duas listas abaixo antes de ser publicada. Se falhar em algum critério, a mudança volta para ajuste.

### Acessibilidade (WCAG 2.2 AA)

- Contraste de texto de pelo menos 4,5:1. Para texto grande e para bordas de campos e botões, pelo menos 3:1.
- Tudo funciona só com o teclado, com foco visível e numa ordem que faça sentido.
- Botões, links e campos têm nome claro para o leitor de tela. Imagens têm `alt` ou são marcadas como decorativas.
- Quando algo muda na tela (item adicionado ou removido, por exemplo), o leitor de tela anuncia pela região `#live` (`aria-live`).
- Áreas de toque de pelo menos 44 px no celular.
- Nada alarga a página em telas de 320 px, e o zoom nunca fica bloqueado.
- Toda animação para quando o sistema pede menos movimento (`prefers-reduced-motion`).
- A cor nunca é a única forma de passar uma informação.

### Desempenho (sem lentidão nem atraso)

- Animações a 60 quadros por segundo (cerca de 17 ms por quadro), medidas com a CPU 4 vezes mais lenta numa tela de 1366 × 768.
- Clique, toque e digitação respondem em menos de 100 ms.
- Efeitos em canvas ficam só na área que usam, nunca na tela inteira, e desligam (`visibility: hidden`) quando param.
- Nada de filtros SVG, desfoque ou `mix-blend-mode` aplicados à tela inteira a cada quadro.
- Imagens no tamanho em que aparecem, com `loading="lazy"` quando ficam fora da primeira tela.
- Biblioteca externa só quando fizer algo que um código próprio curto não faz.

### Testes antes de publicar

1. Rodar o axe-core (tags `wcag2a`, `wcag2aa`, `wcag21aa`, `wcag22aa`) no computador e no celular, com o pedido vazio e com itens. O resultado precisa ser zero erros.
2. Rodar o detector da Impeccable (`.claude/skills/impeccable/scripts/impeccable detect index.html`). Corrigir os problemas reais e justificar os falsos positivos.
3. Navegar a página inteira só com Tab, Enter e Espaço.
4. Medir o tempo por quadro das animações com `Emulation.setCPUThrottlingRate` em 4.
5. Conferir a página em 320, 390, 768, 1366 e 1920 px de largura.
6. Conferir com o sistema pedindo menos movimento: nada pode se mexer.

## Processo de mudança

1. Fazer a mudança primeiro na versão de teste e passar pelos testes acima.
2. Mostrar a versão de teste e esperar a aprovação do dono do projeto.
3. Criar uma branch de backup com o site atual, no formato `backup-antes-<assunto>`.
4. Publicar na `main` e conferir se a publicação do GitHub Pages terminou com sucesso.

## Identidade visual

- Cores: ciano `#00a0e3`, magenta `#e0007f`, amarelo `#ffe500`, preto `#141414`, azul-marinho `#22266e`, verde do WhatsApp `#11703b`.
- Fonte: Archivo, larga e em itálico nos títulos, normal no texto.
- A ideia central da página é uma folha impressa saindo da impressora: marcas de corte, barra de cor CMYK e as tintas entrando em registro.
- A mensagem do WhatsApp segue a saudação automática do WhatsApp Business: 1. Serviço, 2. Quantidade, 3. Tamanho/Formato e Arte.
