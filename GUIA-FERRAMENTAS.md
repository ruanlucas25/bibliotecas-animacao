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
