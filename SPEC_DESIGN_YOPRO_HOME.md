# Especificação visual — YoPRO, página inicial

## Escopo e referência

Esta especificação descreve a **página inicial** de [yopro.com.br](https://www.yopro.com.br), com base no print que já está nesta pasta (`screencapture-yopro-br-2026-11-27-22_58_44.png`) e na página renderizada em 27/11/2026. As páginas internas de Produtos, Explore, The Push, The Upgrade, PROTEAM e artigos não fazem parte deste levantamento.

As medidas abaixo foram lidas no navegador em **1280 × 720 CSS px, DPR 1**, e em **390 × 844 CSS px** para a leitura mobile. O navegador tinha scrollbar vertical; por isso, em desktop o conteúdo mede 1265 px enquanto a janela mede 1280 px. O print local é a referência visual principal.

Para uma cópia pixel a pixel, usar as mesmas imagens da página e a fonte original. Os prompts de imagem no outro Markdown produzem alternativas visuais; não reproduzem exatamente uma fotografia, logotipo ou embalagem.

## Direção visual

- **Base:** preto `#000000` e branco `#FFFFFF`; alternância pontual entre áreas totalmente pretas e uma faixa branca de objetivos.
- **Fotografia:** esportiva, editorial e de alto contraste. Predominam pessoas treinando em ambientes reais; o vermelho intenso aparece no banner de abertura. Tons verdes, cinza e terra vêm de parque, academia e alimentação. As embalagens acrescentam pequenas áreas coloridas.
- **Tipografia:** `Futura Std`, peso 700, com fallback `Helvetica, Arial, sans-serif`. Títulos grandes em caixa alta, letras muito pesadas e espaçamento negativo. Usar a fonte licenciada do projeto para coincidir com a referência.
- **Botões:** cápsulas brancas com texto preto e peso forte. Nas áreas escuras, não acrescentar cores de botão que não aparecem no original.
- **Imagens:** fotos em `object-fit: cover`, com foco no atleta ou no alimento. As capas de conteúdo escurecem a foto para manter o título branco legível.
- **Tom:** energia, treino e rotina. O contraste preto/branco organiza a leitura; o vermelho do hero e as cores naturais das fotos dão o foco visual.

## Medidas observadas

| Elemento | Desktop, 1280 px | Mobile, 390 px |
|---|---:|---:|
| Largura interna renderizada | 1265 px | 375 px |
| Hero | `y=0`, altura 924 px | imagem `x=24`, `y=120`, 327 × 559 px |
| Foto do hero | `x=286`, `y=0`, 694 × 924 px | 327 × 559 px |
| Título do hero | `x=32`, `y=175`, 694 × 516 px; 160/172 px, peso 700, tracking −6,4 px | `x=0`, `y=243`, 375 × 261 px; 80/87 px |
| Faixa branca dos objetivos | começa em `y=804`, altura 728 px | cartões começam em `y=761` |
| Cartões de objetivos | 189 × 252 px, proporção 3:4 | 135 × 179 px, proporção 3:4 |
| Cartões de artigos | 241 × 321 px, proporção 3:4 | 183 × 241 px, proporção 3:4 |
| Imagem de The Push | 600 × 793 px | 327 × 434 px |
| Título de calculadora | 48/52 px; seção começa em `y=4593` | 32/35 px; caixa de 299 × 70 px |
| Canvas dos perfis | 600 × 600 px em `x=80`, `y=5135` | 600 × 600 px em `x=−112` |
| Título Onde Comprar | 32/36 px | 24/26 px |
| Rodapé | começa por volta de `y=6934`, altura 347 px | 375 × 605 px |

`160/172 px` significa tamanho de fonte/altura de linha. As coordenadas são relativas ao topo da página. Como carrosséis são horizontais, seus itens posteriores podem estar fora da janela, embora continuem no DOM.

### Tipografia medida

| Uso | Desktop | Mobile |
|---|---:|---:|
| H1 do hero | 160/172 px, peso 700, tracking −6,4 px | 80/87 px, peso 700 |
| H2 de categoria | 48/52 px, peso 700, tracking −1,92 px | adaptar para caber sem reduzir a leitura |
| H2 de campanha | 64/70 px, peso 700, tracking −2,56 px | adaptar ao cartão vertical |
| H2 da calculadora | 48/52 px | 32/35 px |
| CTA / texto auxiliar em destaque | 16/18 px, peso 700 | manter contraste e quebra curta |

## Estrutura da página

1. **Cabeçalho sobre o hero:** botão hambúrguer à esquerda, logo YoPRO centralizado e carrinho à direita. No desktop, logo 100 × 23 px, área do menu 40 × 40 px e ícone do carrinho 32 × 32 px. O menu abre uma navegação lateral escura com Home, Produtos, Explore, The Upgrade, The Push, Sobre Nós e PROTEAM.
2. **Hero de campanha:** fundo preto, foto vertical central com atleta de boxe contra fundo vermelho, H1 grande sobreposto pela esquerda (“CADA YOPRO CONTA”) e frase curta abaixo. Manter a fotografia em `cover`; não tentar criar o texto como parte da imagem.
3. **Objetivos:** faixa branca que começa antes do fim do hero, criando sobreposição. Título preto “DEFINA SEU OBJETIVO” e cinco cartões verticais com foto, sombra escura e texto branco em caixa alta. No desktop, os cartões medem 189 × 252 px, com aproximadamente 16 px entre eles. É um carrossel com cinco opções.
4. **Programas:** bloco preto com duas peças em carrossel: The Push e The Upgrade. Cada peça associa foto/mosaico, retratos circulares dos especialistas, texto curto e CTA branco “CONHEÇA O PROGRAMA”. Setas de navegação em botões de 50 × 50 px.
5. **Conteúdo editorial:** três fileiras pretas — TREINO, BEM-ESTAR e NUTRIÇÃO — com cinco cartões por fileira. Cada cartão tem foto 3:4, categoria vertical junto à borda, título branco grande em caixa alta sobre a imagem e faixa inferior escura com coração/curtida. Os cartões são links e cada fileira desliza horizontalmente.
6. **Calculadora de proteínas:** fundo preto, título central branco, explicação curta e formulário por etapas. A primeira tela contém idade, gênero e peso; as etapas seguintes pedem frequência, duração e tipo de treino, objetivos e dieta. CTA branco “PRÓXIMO”. Preservar unidades e espaçamento de formulário compacto.
7. **Treinos focados / perfil:** canvas preto com silhuetas humanas em malha branca e chamada “SELECIONE SEU PERFIL”. A arte é vetorial/canvas, não um `<img>` da lista da página. O canvas é 600 × 600 px no desktop; no teste mobile aparece deslocado para `x=−112` e a largura total rolável chega a 488 px. Para copiar literalmente, esse deslocamento faz parte do comportamento observado; para uma versão mais utilizável, reduzir o canvas em telas estreitas e eliminar a rolagem lateral.
8. **Portfólio:** chamada “FULL PORTFOLIO” e imagem larga da linha de produtos. Preservar a imagem original para não deformar textos e rótulos das embalagens.
9. **Onde Comprar:** título central e grade de logos em placas brancas arredondadas. No desktop, cada placa mede 150 × 50 px e a grade usa quatro colunas; os arquivos de logos são ajustados dentro da placa sem esticar.
10. **Rodapé:** redes sociais, navegação e links legais em branco sobre preto; copyright à esquerda e seletor de idioma à direita.

## Comportamento e estados

- Menu abre/fecha; itens levam às páginas correspondentes.
- Objetivos, campanhas e artigos usam carrosséis com setas; no celular devem aceitar gesto de arraste.
- Cada artigo abre seu conteúdo. O botão de curtir fica abaixo da foto e mostra contagem.
- Calculadora mantém os dados ao avançar e oferece retorno claro entre etapas.
- CTAs de programa e logos de lojas são clicáveis; links de lojas abrem o destino correto.
- Manter foco de teclado e rótulos acessíveis nos botões sem alterar a aparência de referência.

## Propostas pontuais

1. **Objetivo conectado à calculadora:** ao selecionar um cartão, levar a pessoa à calculadora já com a categoria de objetivo selecionada. Isso une duas áreas existentes sem inserir uma nova seção.
2. **Resultado em etapas curtas:** mostrar “1 de 3”, “2 de 3” e “3 de 3” na calculadora e um resumo visual antes do resultado. Usar a mesma tipografia e CTA branco.
3. **Portfólio com acesso de compra:** tornar cada família de produto selecionável e aproximar a ação “Onde comprar” do portfólio, preservando a grade de varejistas já existente.

Estas melhorias são opcionais. A versão de referência deve seguir a ordem e a composição observadas antes de incluí-las.

## Referências de implementação

- Página observada: [YoPRO Brasil](https://www.yopro.com.br/)
- Print local: `screencapture-yopro-br-2026-11-27-22_58_44.png`
- Inventário e prompts de imagem: [PROMPTS_IMAGENS_YOPRO_HOME.md](PROMPTS_IMAGENS_YOPRO_HOME.md)
- O site carrega as imagens do Contentful (`images.ctfassets.net`). Preferir os arquivos originais do site para fidelidade; usar os prompts do inventário para criar imagens substitutas originais.
