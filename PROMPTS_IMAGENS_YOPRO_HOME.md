# Inventário e prompts — imagens da página inicial YoPRO

## Escopo

Levantamento da **home** em [yopro.com.br](https://www.yopro.com.br), em 27/11/2026, conferido com o print local `screencapture-yopro-br-2026-11-27-22_58_44.png`. A home tinha 49 elementos `<img>` e 48 arquivos de imagem distintos; o logo aparece duas vezes com o mesmo arquivo (versões de cabeçalho). Também há ícones e ilustrações vetoriais/canvas que não são arquivos `<img>`. As páginas internas não estão incluídas.

Para manter fidelidade exata, use a imagem original como arquivo de referência sempre que ela estiver disponível. Um prompt de texto cria uma imagem parecida, não a mesma fotografia nem a mesma embalagem. Em imagens de campanha, não peça à IA para desenhar textos, logotipos ou rótulos: aplique esses elementos no site com HTML/CSS ou use o asset original.

## Prompt-base para fotos

Copie este bloco e acrescente o prompt específico da tabela:

> Fotografia editorial publicitária para uma marca premium de nutrição esportiva. Aparência de foto real, atleta adulto em um momento natural de treino, esforço ou recuperação, diversidade de corpos e tons de pele, textura de pele e suor realista, luz ambiente cinematográfica, contraste alto com pretos profundos e cores naturais, acabamento de campanha esportiva contemporânea. Composição limpa, assunto principal reconhecível em miniatura e enquadramento preparado para corte vertical 3:4. Não incluir palavras, letras, logotipos, marca d’água, embalagem com texto legível ou elementos gráficos. Não imitar uma pessoa específica. Gerar uma imagem original.

**Ajustes de formato:** as capas de objetivos e artigos aparecem em 3:4 no site; para o hero usar retrato 3:4; para a faixa de portfólio usar composição panorâmica; para retratos usar 1:1. Aplique o texto das capas por cima da imagem no site.

## Prompts das imagens

### Abertura e objetivos

| # | Arquivo de referência / alt | Prompt específico (usar junto do prompt-base) |
|---|---|---|
| 1 | `yopro-brazil-OOH-Horizontal-kick.jpg` — hero | Mulher adulta atleta de boxe, cabelo preso, luvas pretas, em guarda ou terminando um soco; enquadramento de perfil em plano médio, tronco e braço em movimento, fundo de estúdio vermelho intenso e uniforme. Deixar a atleta ligeiramente à direita e uma área escura/livre à esquerda para o título grande. Retrato 3:4, sem texto nem marca. |
| 2 | `Endurance.jpg` — “Melhorar minha resistência e energia” | Mulher negra adulta correndo ou finalizando um exercício intenso ao ar livre, expressão concentrada, roupa esportiva escura, fundo natural desfocado; enquadramento vertical 3:4 com espaço inferior para título. |
| 3 | `Trendy_Diet.jpg` — “Moldar meu corpo e ficar em forma” | Homem adulto atlético de cabelo escuro em posição de exercício de força, inclinado para a frente e concentrado, academia ou área de treino externa escura, luz lateral; corte vertical 3:4. |
| 4 | `Energy_Boost.jpg` — “Condicionamento e fortalecimento muscular” | Mulher negra adulta com cabelo preso, segurando uma medicine ball escura junto ao ombro durante treino funcional ao ar livre; expressão determinada, enquadramento vertical e fundo desfocado. |
| 5 | `Health_Routine.jpg` — “Corpo forte e mente equilibrada” | Mulher adulta em roupa de treino fazendo alongamento ou exercício de mobilidade em parque, gesto tranquilo, vegetação ao fundo, luz natural suave; corte vertical 3:4. |
| 6 | `Shapping.jpg` — “Ganhar força e definição corporal” | Homem adulto musculoso fazendo pose de força ou contraindo os braços, sem camisa, expressão confiante, fundo escuro de academia, luz lateral que desenha os músculos; vertical 3:4. |

### Retratos e banners dos programas

Os retratos abaixo são miniaturas de 40 × 40 px na versão desktop. Para coincidência exata, usar os arquivos de origem; não gerar retrato de uma pessoa nomeada por texto.

| # | Arquivo / alt | Prompt específico ou ação |
|---|---|---|
| 7 | `YoPRO_THE_PUSH_TAG__MICHEL_ARLINDO_500X500.jpg` — Michel Arlindo | Se for necessário substituir: retrato quadrado de treinador adulto, aparência acolhedora e confiante, roupa esportiva preta sem logotipo, fundo neutro escuro, enquadramento de rosto e ombros. Pessoa fictícia. |
| 8 | `YoPRO_THE_PUSH_TAG__MA_LIMA_500X500.jpg` — Ma Almeida | Se for necessário substituir: retrato quadrado de treinadora adulta, expressão confiante, roupa esportiva preta sem logotipo, fundo neutro escuro, rosto centralizado. Pessoa fictícia. |
| 9 | `YoPRO_THE_PUSH_TAG_EDUR_BARBOSA_500X500.jpg` — Edu Barbosa | Se for necessário substituir: retrato quadrado de treinador adulto, cabelo curto, roupa esportiva preta sem logotipo, fundo neutro escuro, luz suave e rosto centralizado. Pessoa fictícia. |
| 10 | `YoPRO_THE_PUSH_TAG__BETH_PEDOTE_500X500.jpg` — Beth Pedote | Se for necessário substituir: retrato quadrado de profissional adulta de bem-estar, roupa esportiva preta sem logotipo, expressão tranquila e fundo neutro escuro. Pessoa fictícia. |
| 11 | `YoPRO_THE_PUSH_TAG_BETINA_500X500.jpg` — Betina Dantas | Se for necessário substituir: retrato quadrado de treinadora adulta, expressão animada, roupa de treino preta sem logotipo, fundo neutro escuro. Pessoa fictícia. |
| 12 | `YP_Giselle_Santos_Tag_500x500_v2.jpg` — Giselle Santos | Se for necessário substituir: retrato quadrado de nutricionista adulta, expressão profissional e acolhedora, roupa escura sem logotipo, fundo neutro escuro. Pessoa fictícia. |
| 13 | `YoPRO_THE_PUSH_SITE_720x968_Estatico.jpg` — peça The Push | Colagem editorial vertical de atletas adultos e treinadores em academia, fotos em painéis estreitos sobrepostos, roupa de treino preta, clima de equipe e esforço, predominância de preto, cinza e tons de pele; deixar uma área limpa ao lado para chamada e botão. Não desenhar nomes nem texto. |
| 14 | `Fe.jpg` — Fê Medeiros | Se for necessário substituir: retrato quadrado de treinador adulto, roupa esportiva escura sem logotipo, luz natural e fundo desfocado de academia. Pessoa fictícia. |
| 15 | `Manu.jpg` — Manu Rangel | Se for necessário substituir: retrato quadrado de profissional adulta de nutrição e bem-estar, roupa casual esportiva, expressão serena, luz natural e fundo neutro. Pessoa fictícia. |
| 16 | `UPGRADE_MOBILE.jpg` — peça The Upgrade | Composição editorial vertical sobre hábitos saudáveis: dois profissionais adultos em ambiente de treino ou bem-estar, painéis fotográficos de academia/parede em tons de cinza e terra, espaço negativo para título e descrição, sem letras ou logotipos. |

### Capas de artigos — Treino

| # | Arquivo / alt do site | Prompt específico (usar junto do prompt-base) |
|---|---|---|
| 17 | `131_hero-card.jpg` — “Mulher parada pensativa” | Close vertical de mulher adulta sentada após o treino, pensativa e respirando, cabelo preso, regata esportiva azul escura, fundo de academia em sombra suave; reservar espaço inferior para título. |
| 18 | `batch-4-art-41-card.jpg` — “Homem faz exercício abdominal” | Homem negro adulto fazendo exercício de força com peso corporal ao ar livre, tronco inclinado em flexão ou prancha, roupa preta, chão de concreto e fundo urbano desfocado; enquadramento 3:4. |
| 19 | `batch-4-art-43-card.jpg` — “Homem carrega bola sobre o ombro” | Mulher negra adulta atleta segurando uma medicine ball escura junto ao ombro, treino funcional externo, cabelo preso, luz natural contrastada; vertical 3:4. |
| 20 | `bat-5-art-57-card.jpg` — “Mulher chutando peso em kickboxing” | Mulher adulta fazendo chute de kickboxing em treino, corpo em movimento, roupa esportiva escura e equipamento de academia, luz lateral; composição que mantenha o gesto inteiro dentro do corte vertical. |
| 21 | `118_hero-card.jpg` — “Moça apoiada em argolas” | Mulher adulta atleta apoiada em argolas de ginástica, treinando em academia, foco nos braços e expressão concentrada, fundo escuro desfocado; composição vertical 3:4. |

### Capas de artigos — Bem-estar

| # | Arquivo / alt do site | Prompt específico (usar junto do prompt-base) |
|---|---|---|
| 22 | `bat-4-art-9-card.jpg` — “Yoga YoPRO” | Mulher adulta fazendo alongamento de yoga em parque no início da manhã, roupa esportiva escura, grama e árvores, luz dourada suave; vertical 3:4. |
| 23 | `batch-3-card_art27.jpg` — “Homem pratica corrida em área aberta” | Homem adulto correndo em parque arborizado, roupa de corrida cinza, passada natural, árvores e céu ao fundo, luz de manhã; vertical 3:4. |
| 24 | `batch-4-art-52-card.jpg` — “Mulher faz meditação em parque” | Mulher adulta sentada em meditação ao ar livre, olhos fechados, roupa preta, parque verde desfocado, luz suave e sensação de calma; vertical 3:4. |
| 25 | `batch-4-art-53-card.jpg` — “Mulher pratica yoga em parque” | Mulher adulta em postura de yoga em parque, cabelo claro preso, roupa de treino escura, vegetação ao fundo e luz natural; enquadramento vertical com corpo visível. |
| 26 | `card-art-114.jpg` — “Mulher fazendo yoga no parque” | Mulher adulta fazendo uma postura de yoga ou alongamento no gramado, vista lateral, parque com árvores, roupa esportiva escura, ambiente tranquilo de manhã; vertical 3:4. |

### Capas de artigos — Nutrição

| # | Arquivo / alt do site | Prompt específico (usar junto do prompt-base) |
|---|---|---|
| 27 | `2.6-card.jpg` — produto YoPRO 250 g | Atleta adulto em ambiente de academia segurando um copo individual de bebida proteica com embalagem escura e faixa de cor, mão e produto em primeiro plano, rosto ou corpo parcialmente visível; deixar o rótulo sem texto para aplicação posterior. |
| 28 | `bat-5-art-65-card.jpg` — “Homem segura garrafa de Smoothie YoPRO” | Mão de atleta adulto segurando uma garrafa escura de smoothie após o treino, academia desfocada ao fundo, luz contrastada; rótulo sem letras e sem marca. |
| 29 | `batch_6-art-77-card.jpg` — prato com carne, folhas, arroz e milho | Fotografia de refeição equilibrada em bowl: fatias de frango ou carne magra, folhas verdes, arroz, milho, tomate e abacate, vista superior, cores frescas e luz natural; sem texto. |
| 30 | `batch_6-art-79-card.jpg` — tabule, homus e pão sírio | Refeição de tabule, homus e pão sírio com pote individual de alimento proteico ao lado, mesa clara, luz natural e enquadramento superior; rótulo do pote vazio, sem texto ou marca. |
| 31 | `batch-7-art-93-card.jpg` — mulher consome YoPRO no parque | Mulher adulta sentada em parque consumindo alimento proteico com colher, roupa de treino, luz natural, cena cotidiana e vegetação desfocada; embalagem sem marca e sem texto legível. |

### Perfil, portfólio e identidade

| # | Arquivo ou elemento | Prompt específico ou ação |
|---|---|---|
| 32 | Canvas — silhuetas de perfil (não é `<img>`) | Duas figuras humanas adultas de corpo inteiro, vistas de costas, uma masculina e uma feminina, renderizadas como malha 3D branca formada por milhares de pontos/linhas finas sobre fundo preto puro; postura neutra e simétrica, sem roupa detalhada, sem texto. Criar em camada transparente quando a ferramenta permitir. |
| 33 | `3ce1c73e-76fd-4ea4-8546-c8819466b9c5.png` — linha de produtos | Composição panorâmica de uma linha extensa de bebidas e alimentos proteicos em embalagens individuais: garrafas pretas altas, copos e potes, fileiras alinhadas, tampas em cores distintas, fotografia frontal de estúdio sobre fundo preto. Deixar os rótulos limpos e sem texto; aplicar embalagens e marca reais separadamente para obter fidelidade. |
| 34 | `Logo_2x.png` — logo YoPRO (duas instâncias) | **Não gerar com IA.** Usar o arquivo original em PNG/SVG com fundo transparente; não redesenhar nem distorcer o logo. |
| 35 | `br-flag.png` — bandeira do Brasil | Preferir SVG simples ou o arquivo original: campo verde, losango amarelo, círculo azul com faixa branca; sem texto adicional. |

### Logos de varejistas — usar os arquivos oficiais

Estes 14 logos aparecem dentro de placas brancas arredondadas. **Não gerar logotipos com IA**: letras e marcas costumam sair incorretas. Inserir os arquivos oficiais indicados abaixo, centralizados e sem deformar.

| # | Arquivo de referência | Marca |
|---|---|---|
| 36 | `Mundo-Danone_Preferencial_Positiva.png` | Mundo Danone |
| 37 | `logomarca-pao-de-acucar.png` | Pão de Açúcar |
| 38 | `logomarca-clube-extra.png` | Clube Extra |
| 39 | `logomarca-carrefour.png` | Carrefour |
| 40 | `logo-stmarche.png` | St. Marche |
| 41 | `logo-mercadolivre.png` | Mercado Livre |
| 42 | `logo-amazon.png` | Amazon |
| 43 | `magalu.png` | Magalu |
| 44 | `mercado.png` | Site Mercado |
| 45 | `DrogaSP__1_.png` | Drogaria São Paulo |
| 46 | `drogaraia__1_.png` | Droga Raia |
| 47 | `panvel__1_.jpg` | Panvel |
| 48 | `Shopper_Logo__270x120___1_.png` | Shopper |
| 49 | `Justo_Logo__270x120___1_.png` | Justo |

## Ícones vetoriais da interface (não gerar como fotos)

- Menu hambúrguer e fechar do drawer.
- Carrinho.
- Setas dos carrosséis e indicador de navegação.
- Coração/curtida e contador.
- Instagram e YouTube.
- Ícone de informação da calculadora e chevron dos campos.
- Bandeira do Brasil, caso o site não use o asset raster já listado.

Desenhar esses itens em SVG/CSS para manter traço consistente, cor branca em fundo preto e escala nítida. O site também tem uma arte de silhuetas produzida em canvas; ela foi descrita separadamente acima.

## Prompt-base para montar o site no GPT

> Use o print anexado como referência visual da página inicial YoPRO. Recrie a composição observada com fundo predominantemente preto, tipografia Futura Std muito pesada, títulos brancos em caixa alta, hero vermelho com atleta de boxe, faixa branca de objetivos, carrosséis horizontais de fotos verticais, calculadora, arte de perfis, linha de produtos, grade de varejistas e rodapé. Preserve as medidas, ordem de seções e espaçamentos especificados no arquivo `SPEC_DESIGN_YOPRO_HOME.md`. Use as imagens originais fornecidas quando a correspondência precisa for necessária. Não invente texto dentro das imagens nem redesenhe logotipos; mantenha títulos, CTAs e rótulos como texto editável no layout. Gere imagens substitutas originais apenas para as cenas fotográficas descritas no inventário.

## Observações de uso

- Para gerar cada fotografia, combinar o prompt-base de fotos com o respectivo prompt específico.
- Não incluir o título do artigo, categoria, logotipo ou CTA no arquivo gerado; esses itens são camadas de interface.
- Para fotos originais e nomes de pessoas, utilizar os assets fornecidos/licenciados em vez de pedir que o modelo reproduza a identidade de alguém.
- Para campanhas, embalagens e varejistas, usar as imagens de origem quando houver exigência de semelhança exata; os prompts de texto servem para produzir alternativas visuais, não réplicas.
