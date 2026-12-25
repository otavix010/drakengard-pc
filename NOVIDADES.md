# Novidades do port

O Otavix Launcher mostra este arquivo na página "Novidades" do jogo. Cada atualização tem um título
"## <data> · <versão>" e o texto em português (### pt) e inglês (### en). As mais novas ficam em cima.

## 25/12/2026 · 0.1.9
### pt
- **Save state:** um pedido feito durante um vídeo lento agora é recusado, com aviso na tela; antes podia gravar um estado que ficava parado ao ser carregado.
- **Save state:** os estados salvos nas versões anteriores não carregam nesta: crie um novo depois de atualizar. O salvamento do próprio jogo continua valendo.
### en
- **Save states:** a save requested during a slow video is now refused, with an on-screen notice; it could previously store a state that froze when loaded.
- **Save states:** states saved in earlier versions do not load in this one: create a new one after updating. The game's own saves still work.
### es
- **Estados guardados:** si pides guardar durante un vídeo lento, ahora se rechaza con un aviso en pantalla; antes podía guardarse un estado que se quedaba parado al cargarlo.
- **Estados guardados:** los estados guardados en versiones anteriores no cargan en esta: crea uno nuevo después de actualizar. Las partidas guardadas del propio juego siguen sirviendo.

## 24/12/2026 · 0.1.8
### pt
- **Desempenho:** continuar a partida depois de um Game Over não deixa mais o jogo lento. A tela de Game Over também ficou fluida.
### en
- **Performance:** continuing after a Game Over no longer makes the game slow. The Game Over screen now runs smoothly too.
### es
- **Rendimiento:** continuar la partida después de un Game Over ya no deja el juego lento. La pantalla de Game Over también va fluida.

## 24/12/2026 · 0.1.7
### pt
- **Gerador:** quando falta o Visual Studio Build Tools ou o Windows SDK, a mensagem do gerador agora aparece em português, inglês e espanhol.
### en
- **Generator:** when Visual Studio Build Tools or the Windows SDK is missing, the generator message now appears in Portuguese, English and Spanish.
### es
- **Generador:** cuando falta Visual Studio Build Tools o el Windows SDK, el mensaje del generador ahora aparece en portugués, inglés y español.

## 22/12/2026 · 0.1.6
### pt
- **Gerador:** nas compilações longas, o aviso "ainda compilando" passa a mostrar o uso de processador e de memória do compilador e a memória livre do PC (no Windows).
- **Gerador:** ao escolher uma ISO que não tem o jogo, a mensagem agora explica o que houve e qual disco usar.
- **Gerador:** se o executável do jogo sumir da pasta do disco extraído, o gerador percebe e extrai o disco de novo.
- **Linux:** as ferramentas de compilação que não estiverem mais na pasta pessoal são refeitas na mesma tentativa.
### en
- **Generator:** during long compilations, the "still compiling" notice now shows the compiler's processor and memory use and the PC's free memory (on Windows).
- **Generator:** when the chosen ISO does not contain the game, the message now explains what happened and which disc to use.
- **Generator:** if the game's executable goes missing from the extracted disc folder, the generator notices and extracts the disc again.
- **Linux:** build tools no longer present in the home folder are set up again in the same attempt.
### es
- **Generador:** en las compilaciones largas, el aviso "todavía compilando" ahora muestra el uso de procesador y de memoria del compilador y la memoria libre del PC (en Windows).
- **Generador:** al elegir una ISO que no contiene el juego, el mensaje ahora explica qué pasó y qué disco usar.
- **Generador:** si el ejecutable del juego desaparece de la carpeta del disco extraído, el generador lo detecta y extrae el disco de nuevo.
- **Linux:** las herramientas de compilación que ya no estén en la carpeta personal se vuelven a preparar en el mismo intento.

## 13/12/2026 · 0.1.5
### pt
- **Motor PS2 0.1.46:** o relógio dos temporizadores do console deixa de perder tiques quando o PC compensa um atraso, e o gerador de números aleatórios do processador vetorial (VU0) passa a ser um só para o jogo todo, como no console (antes cada thread tinha o seu). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.46:** the console timers no longer drop ticks when the PC catches up after a delay, and the vector unit (VU0) random number generator is now a single one for the whole game, as on the console (each thread used to have its own). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.46:** los temporizadores de la consola ya no pierden tics cuando el PC recupera un retraso, y el generador de números aleatorios del procesador vectorial (VU0) pasa a ser uno solo para todo el juego, como en la consola (antes cada hilo tenía el suyo). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 13/12/2026 · 0.1.4
### pt
- **Motor PS2 0.1.45:** o motor passa a ler o processador de geometria (VU1) também de arquivos do disco, lê imagens da parte gráfica pelo canal de vídeo sem travar e corrige a leitura de arquivos do disco. Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.45:** the engine can now read the geometry processor (VU1) code from the disc's files too, reads images back from the graphics chip through the video channel without stalling, and fixes reading files from the disc. In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.45:** el motor ahora también lee el código del procesador de geometría (VU1) de los archivos del disco, lee imágenes de la parte gráfica por el canal de vídeo sin trabarse y corrige la lectura de archivos del disco. En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 08/12/2026 · 0.1.3
### pt
- **Motor PS2 0.1.43:** o motor ganha o que o Onimusha 3 precisou para rodar: blocos de código que o jogo carrega do disco, correções no processador de entrada e saída (IOP), na comunicação com ele (SIF), nos vídeos (IPU/MPEG) e nas transferências de memória (DMA). Neste jogo, nos testes (Windows e Linux), salvar e carregar seguem funcionando e o jogo segue igual.
### en
- **PS2 engine 0.1.43:** the engine gains what Onimusha 3 needed to run: code blocks the game loads from the disc, and fixes to the input/output processor (IOP), its communication channel (SIF), video playback (IPU/MPEG) and memory transfers (DMA). In this game, in testing (Windows and Linux), saving and loading still work and the game behaves the same.
### es
- **Motor PS2 0.1.43:** el motor gana lo que Onimusha 3 necesitó para funcionar: bloques de código que el juego carga del disco, y correcciones en el procesador de entrada y salida (IOP), en su comunicación (SIF), en los videos (IPU/MPEG) y en las transferencias de memoria (DMA). En este juego, en las pruebas (Windows y Linux), guardar y cargar siguen funcionando y el juego sigue igual.

## 07/12/2026 · 0.1.2
### pt
- **Linux / SteamOS:** o jogo passou no nosso teste no Linux, no mesmo estágio do Windows (em desenvolvimento). Ele pode ser gerado com `scripts/linux/gerar.sh --iso <a sua ISO>` e jogado pelo Proton com `jogar.sh`. Testamos num portátil com Linux (Legion Go S): gera do zero, passa pelos vídeos e pelo menu, joga, tem som, e o save state salva e carrega. Use o GE-Proton (testado: GE-Proton 11). No Windows nada muda.
### en
- **Linux / SteamOS:** the game passed our Linux test, at the same stage as Windows (in development). It can be generated with `scripts/linux/gerar.sh --iso <your ISO>` and played through Proton with `jogar.sh`. We tested on a Linux handheld (Legion Go S): it generates from scratch, gets through the videos and the menu, plays, has sound, and save states save and load. Use GE-Proton (tested: GE-Proton 11). Nothing changes on Windows.
### es
- **Linux / SteamOS:** el juego pasó nuestra prueba en Linux, en la misma etapa que Windows (en desarrollo). Se puede generar con `scripts/linux/gerar.sh --iso <tu ISO>` y jugar por Proton con `jogar.sh`. Lo probamos en una portátil con Linux (Legion Go S): se genera desde cero, pasa los videos y el menú, se juega, tiene sonido, y el save state guarda y carga. Usa GE-Proton (probado: GE-Proton 11). En Windows no cambia nada.

## 06/12/2026 · 0.1.1
### pt
- **Motor PS2 0.1.41:** o motor ganha funções novas usadas pelo Dirge of Cerberus (módulos carregados pelo próprio IOP, o modo MFIFO do DMA e a leitura de imagens do GS pela VIF1) e passa a gravar o registrador de erros da VIF1. Nos testes, este jogo segue igual.
- **Gerador:** com o Visual Studio em português, um código traduzido de novo podia ir para o executável com a versão antiga; agora o gerador recompila o jogo nesse caso.
### en
- **PS2 engine 0.1.41:** the engine gains new features used by Dirge of Cerberus (modules loaded by the IOP itself, the DMA MFIFO mode and reading GS images through VIF1) and now stores the VIF1 error register. In testing, this game behaves the same.
- **Generator:** with Visual Studio in Portuguese, retranslated code could end up in the executable as the old version; the generator now rebuilds the game in that case.
### es
- **Motor PS2 0.1.41:** el motor gana funciones nuevas usadas por Dirge of Cerberus (módulos cargados por el propio IOP, el modo MFIFO del DMA y la lectura de imágenes del GS por la VIF1) y ahora guarda el registro de errores de la VIF1. En las pruebas, este juego sigue igual.
- **Generador:** con Visual Studio en portugués, el código traducido de nuevo podía quedar en el ejecutable con la versión antigua; ahora el generador recompila el juego en ese caso.

## 06/12/2026 · 0.1.0
### pt
- **O port começa a rodar (em desenvolvimento).** Gerado a partir da sua ISO americana (SLUS-20732), com o motor PS2 0.1.40: nos nossos testes passa pelos vídeos e pelo menu e entra na primeira batalha do capítulo 1 com imagem e som; o save state salva e carrega.
- O motor 0.1.40 corrige duas falhas achadas neste jogo e no Drakengard 2 (o mundo 3D saía em triângulos lisos).
- Ainda não testado: o jogo inteiro, o salvamento pelo cartão de memória e as fases com o dragão. Linux: o gerador vem no port, mas ainda não foi validado com este jogo.
### en
- **The port starts running (work in progress).** Built from your US ISO (SLUS-20732) with PS2 engine 0.1.40: in our tests it goes through the videos and the menu and into the first battle of chapter 1 with picture and sound; save states save and load.
- Engine 0.1.40 fixes two bugs found in this game and in Drakengard 2 (the 3D world came out as flat triangles).
- Not tested yet: the whole game, saving to the memory card and the dragon stages. Linux: the generator is included, but not yet validated with this game.
### es
- **El port empieza a funcionar (en desarrollo).** Se genera a partir de tu ISO estadounidense (SLUS-20732) con el motor PS2 0.1.40: en nuestras pruebas pasa por los vídeos y el menú y entra en la primera batalla del capítulo 1 con imagen y sonido; el save state guarda y carga.
- El motor 0.1.40 corrige dos fallos encontrados en este juego y en Drakengard 2 (el mundo 3D salía en triángulos lisos).
- Aún sin probar: el juego entero, el guardado en la tarjeta de memoria y las fases con el dragón. Linux: el generador viene en el port, pero aún no se validó con este juego.

## 06/11/2026 · 0.0.2
### pt
- O port vai usar o **motor PS2 próprio** do projeto (tradutor e runtime feitos aqui), que o gerador vai baixar pronto.
### en
- The port will use the project's **own PS2 engine** (translator and runtime made here), which the generator will download prebuilt.

## 26/10/2026 · 0.0.1
### pt
- **Página criada.** O port ainda vai começar: primeiro estamos fortalecendo a base comum dos ports de PS2 com os quatro primeiros jogos. Você vai precisar da ISO da versão europeia (SLES-52322).
### en
- **Page created.** The port has not started yet: we are first strengthening the shared PS2 base with the first four games. You will need the European release ISO (SLES-52322).
