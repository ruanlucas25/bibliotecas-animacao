# Kit de animação do Ruan — mais de 20 ferramentas

Só pra aprimorar a programação das animações. Nada aqui é pra fazer galáxia — aquilo era só exemplo.

## Como usar (regra simples)
1. Começa sempre no **modelo-base-pixel.html** (Canvas puro, 1 arquivo, tela cheia, sem @).
2. Só chama outra ferramenta quando ela resolve um problema de verdade.
3. Pra postar: sem @, sem crédito de terceiros, pixel nítido, movimento na velocidade do modelo.

## Qual ferramenta pra cada pedido
- **Personagem pixel / código-letra:** Canvas puro + matriz de pixels + Piskel (desenhar sprite)
- **Flores / buquê / jardim:** Canvas puro ou p5.js
- **Coração / confete / brilho:** canvas-confetti + GSAP ou Anime.js
- **Partículas (pétalas, estrelas):** tsParticles
- **Movimento suave (tchau, pulsar, entrar):** GSAP ou Anime.js
- **Muitos pixels sem travar:** PixiJS
- **Joguinho 2D:** Phaser + Tiled (mapa) + Howler.js (som)
- **3D:** Three.js ou Babylon.js; pseudo-3D fofo: Zdog
- **Física (cair, bater):** Matter.js
- **Animação pronta leve:** Lottie; personagem interativo: Rive; esqueleto 2D: Spine/DragonBones
- **Pixel art profissional (referência):** Aseprite; grátis no navegador: Piskel
- **Som / música por código:** Howler.js / Tone.js
- **Efeitos realistas (água, fogo):** Shaders GLSL
- **Gravar em vídeo pra baixar:** canvas-record/CCapture + FFmpeg + Playwright (frames)

## Lista completa (27)
Canvas puro, p5.js, PixiJS, GSAP, Phaser, Anime.js, tsParticles, canvas-confetti,
Three.js, Matter.js, Piskel, Lottie, Babylon.js, Zdog, Mo.js, Rive, Spine/DragonBones,
Aseprite, Tiled, Howler.js, Tone.js, Shaders GLSL, canvas-record/CCapture, FFmpeg,
Playwright, HTML+CSS pixel art, JavaScript (base de tudo).

## Técnicas que já estão no modelo-base
- Tela cheia no celular (`100dvh`), sem telinha
- Pixel nítido: `image-rendering: pixelated` + sem suavizar
- Leve no POCO: trava o DPR em 1.5 (não fica tela preta nem travando)
- Ritmo pixel: 10 fps em poses, não liso demais
- Velocidade num lugar só: `CONFIG.velocidade` e `CONFIG.fpsPixel`
- Piscar, coração pulsando, coração que sobe, brilhos — funções prontas pra reusar

## Front bonito + 2D (24/12/2026, itens 302-351 do README)
- Começa pelo **modelo-front-animacao.html**: front responsivo + 2D leve no celular.
- **Contra borrão:** escala inteira, posições inteiras (Math.round), `imageSmoothingEnabled=false`, DPR com teto.
- **Contra lag:** fundo e sprites pré-renderizados em cache, delta time com teto, pausa fora da tela/aba oculta, pool de partículas.
- **2D bonito:** proporção pixel-plush, piscar trocando sprite, squash leve, sombra de contato, parallax em camadas, luz por gradiente.
- Dos 50 itens novos, 20 estão testados no modelo e 30 estão só listados pra quando precisar.
- Lista completa atual: **351 itens** no README.

## Pesquisa ampla de textura e qualidade (24/12/2026, itens 352-773)
- Foram examinados mais de 500 candidatos no GitHub/web (frentes: ferramentas pixel, comida/texturas, personagem plush, cenário/front e bibliotecas HTML/Python/Java).
- Entraram **422 itens novos distintos** no README, total numerado **773**. Auditoria honesta: os 351 antigos tinham algumas duplicatas internas (Piskel, Zdog, Rive, Lottie etc.), então o total distinto real é um pouco menor que 773; os novos foram deduplicados entre si e contra os nomes antigos.
- Status: os 422 novos estão **listados** (pesquisados, com fonte/licença quando verificável), não baixados/instalados. Não copiar código/arte de terceiros sem conferir licença; reimplementar a técnica.
- Modelos novos testados no celular (Chromium/Playwright, sem erro de console, frames mudando): **modelo-comida-pixel.html**, **modelo-texturas-pixel.html**, **modelo-personagem-plush.html**, **modelo-cenario-piquenique.html**.

### Técnicas testadas nos modelos novos
1. Sombreamento 3 tons por material. 2. Dithering xadrez em transição. 3. Granulado com semente fixa. 4. Cristais de açúcar cintilando. 5. Forminha/creme de cupcake em camadas. 6. Cobertura de bolo escorrendo. 7. Fruta com brilho localizado. 8. Cesta trançada. 9. Vidro de suco com reflexo. 10. Sanduíche em camadas. 11. Água com onda senoidal. 12. Madeira com veio e reflexo em degraus. 13. Tecido/toalha com dobra por seno. 14. Vidro com reflexo diagonal. 15. Metal com faixa de luz. 16. Pedra com manchas/clusters. 17. Pelo em quadros cacheados. 18. Personagem sentado pixel-plush. 19. Olho fino com cílio e brilho. 20. Piscar trocando sprite em cache. 21. Bochecha suave. 22. Costura tracejada. 23. Contorno seletivo. 24. Sombra de contato. 25. Respiração leve de 1px. 26. Grama com tufos e manchas. 27. Ipê amarelo com muitas flores e pétalas caindo. 28. Nuvens em velocidades diferentes. 29. Sol com raios girando devagar. 30. Cabana com janela quente e fumaça. 31. Toalha xadrez com perspectiva leve. 32. Borboletas voando. 33. Parallax leve inteiro. 34. Escala inteira + pixelated. 35. Cache de fundo/sprites. 36. Delta time com teto e pausa fora da tela/aba oculta.

## Personagem 2D pixelado aprimorado (24/12/2026, itens 774-785)
- **modelo-personagem-plush.html v2** é a base nova de personagem: trio maior na tela, luz fixa topo-esquerda, anti-pillow-shading, sel-out por material, rampa com hue shifting, pelo em clusters/tufos (sem ruído no rosto), olho amêndoa fino com flick de cílio + brilho + olhar de 1px, bochecha em cluster, laço com nó/verso/dobras/caudas, costura tracejada e sombra de contato em 2 camadas.
- **Vida sem travar:** relógios separados de respiração e piscar (jitter + piscada dupla rara), squash ancorado na base com pés plantados, follow-through atrasado em laço/rabo, sprites/fundo em cache, escala inteira, delta time com teto, pausa em aba oculta e prefers-reduced-motion.
- **Melhores ferramentas de personagem (já na lista):** Pixelorama/LibreSprite/Besprited (desenhar com onion skin, tags idle/blink e paleta indexada), Aseprite/Piskel (sprite), Lospec (paleta), Baipix (componentes reutilizáveis no navegador), PixiEditor (nós procedurais), Spine/DragonBones/Rive (rig quando sair do frame-by-frame), Atlas Packer (pivot na base + extrude contra costura).
- **Novas distintas (774-785):** Pixgen (lint de pixel órfão), SpriteBuddy (timing por frame), idle-web-animation (camadas full-canvas + pivôs), Zoro-avatar (springs de plush), dotomata (blink overlay), sprite-forge (snap de grade em Python), oneko.js (máquina de estados idle), ZzSprite (variantes por seed), pixel-agents (manifesto JSON), Inochi2D (mesh, futuro não-pixel), subpixel por troca de tom e cels propagadas (testado no modelo v2).
- Contagem atual: **785 itens numerados** no README. Os 12 novos estão listados/pesquisados, exceto cels propagadas, testado no modelo; nenhuma biblioteca foi baixada/instalada.

## Expansão acima de 1000 (26/12/2026, itens 786-1038)
- Pesquisa em GitHub, web e Instagram público: **421 candidatos avaliados**, **253 itens novos distintos** e **168 descartados** por duplicidade, subfunção, licença, manutenção ou foco.
- Categorias: desenho pixel/cor/luz/textura **62**; movimento/física/partículas/câmera/efeitos **65**; programação/front/performance/testes/acessibilidade/publicação **64**; vídeo/áudio/tipografia/código animado/fluxo **62**.
- Contagem atual: **1038 itens numerados** no README. Dos 253 novos, **229 estão apenas listados** e **24 testados** nos modelos novos; nenhuma biblioteca de terceiros foi instalada e nenhum código/arte foi copiado.
- **modelo-desenho-pixel.html:** silhueta, estudo de valor, cor, construção, proporção, dither/textura e rampa.
- **modelo-luz-cor-pixel.html:** luz móvel, terminator, rim light, materiais e temperatura de cor.
- **modelo-movimento-performance.html:** timeline por fases, antecipação, arco, squash/stretch, ghost frames, easing, pool de partículas e orçamento de performance.
- Regra continua: item listado é referência pesquisada, não ferramenta instalada; conferir licença e reimplementar a técnica com código próprio.

## Expansão feições e personagem (28/12/2026, itens 1039-2173)
- Pesquisa em GitHub, web e Instagram público em 6 frentes: feições/expressões, cabeça/cabelo/corpo, animação/acting, cenário/natureza brasileira/comida, movimento/front/testes e vídeo/áudio/tipografia/fluxo.
- Entraram **1135 itens novos distintos** (deduplicados contra os 1038 e entre si), total numerado **2173**. Dos novos, **1107 estão apenas listados** e **28 testados** nos modelos novos; nenhuma biblioteca de terceiros foi instalada e nenhum código/arte foi copiado.
- **modelo-expressoes-pixel.html:** 9 emoções (alegria, apaixonado, vergonha, surpresa, tristeza, raiva, sono, medo, piscadela) mudando sobrancelha + olho + boca + símbolo juntos.
- **modelo-olhos-piscada-pixel.html:** olhar seguindo alvo, piscada fecha rápido/abre devagar, piscada dupla rara, fases da pálpebra, olho amêndoa com flick, ponto plush e arco feliz.
- **modelo-boca-emocoes-pixel.html:** 10 bocas (sorriso, risada, biquinho, O, triste, dentes, língua, trêmulo, gato ω, sem boca) e lip sync simples A E I O U M F + repouso.
- **modelo-cabelo-acessorios-pixel.html:** mecha com follow-through atrasado, laço, boné acenando, óculos, orelha de gato e cachecol, corpo/pose plush.
- Regra continua: item listado é referência pesquisada, não ferramenta instalada; conferir licença e reimplementar a técnica com código próprio.
