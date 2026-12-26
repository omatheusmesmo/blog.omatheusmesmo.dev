---
title: "Desktop em Java em 2027: a mesma tela em nove bibliotecas"
date: 2026-12-27T12:00:00-03:00
draft: false
tags: ["Java", "Desktop", "Quarkus", "JavaFX", "Swing", "SDL3", "GraalVM", "Spring"]
author: "Matheus Oliveira"
slug: "desktop-em-java-a-mesma-tela-em-nove-bibliotecas"
summary: "Escrevi o mesmo aplicativo em Swing, JavaFX, SWT, GTK 4, Qt, Compose, Dear ImGui, SDL3 e num Chromium embutido, alguns também com Quarkus e Spring Boot. Depois medi o tempo até a janela aparecer, a memória e as linhas de código."
description: "Comparação prática das opções para aplicativos desktop em Java 25: Swing com FlatLaf, JavaFX, SWT, GTK 4 com Java-GI, Qt Jambi, Compose Multiplatform, Dear ImGui, SDL3 com a FFM API e JCEF, com Quarkus Desktop, Quarkus FX e Spring Boot, screenshots, startup, memória e verbosidade."
cover:
  image: "cover.png"
  alt: "Desktop Java: a mesma tela em nove bibliotecas, com tempo de abertura, memória e linhas de código"
  relative: true
---

Construí o [SelfMat NES](https://github.com/omatheusmesmo/selfmat-nes), um emulador de Nintendinho em Java. A primeira janela dele era Swing. Depois troquei tudo por SDL3, chamado direto do Java pela Foreign Function & Memory API, e tudo passou a ser desenhado quadro a quadro na placa de vídeo:

![Biblioteca do SelfMat NES: a lista de jogos à esquerda e o jogo escolhido rodando como prévia à direita](emulator-library.png)

Gostei tanto do resultado que fiquei com uma pergunta: **se eu fosse começar um aplicativo desktop em Java hoje, o que eu escolheria?**

Para responder, escrevi o mesmo aplicativo em nove bibliotecas e medi. O código está em [`java/modern-desktop`](https://github.com/omatheusmesmo/demos/tree/main/java/modern-desktop), no meu repositório de demos.

## O aplicativo

O **heapscope** é um monitor de processos Java: uma lista com busca, o gráfico da memória no último minuto, um mapa com cada região do heap do G1 e um botão que roda o garbage collector. Os dados são inventados e saem de uma semente fixa, então todas as versões partem da mesma simulação.

![heapscope em Swing](swing.png)

Escolhi essa tela porque ela não cabe em componentes prontos. Tem gráfico com degradê, animação a cada segundo, 288 quadradinhos que mudam de cor em onda e uma fonte que não é a do sistema. Se a biblioteca aguenta isso, aguenta um CRUD.

A lógica é uma só, em Java puro, sem nenhum import de interface. Cada versão só desenha e avisa dos cliques.

## Quase todas chegam lá

Aqui está o primeiro resultado, e ele me surpreendeu: olhando os screenshots, é difícil dizer qual é qual.

![A mesma tela em Swing, JavaFX, SWT, GTK 4, Qt, Compose, Dear ImGui, SDL3 e Chromium](all-labs.png)

Os valores mudam de um quadro para outro porque cada captura é de um instante diferente da mesma simulação.

Isso derruba a ideia de que "Java desktop é feio". Feio é o padrão de algumas bibliotecas, não o que elas alcançam. Para ver o padrão, fiz uma segunda janela em cada uma, só com componentes prontos e sem estilo nenhum:

![Janela de preferências com os componentes padrão de cada biblioteca](preferences.png)

Agora dá para ver a personalidade de cada uma. O primeiro quadro é o Swing sem ajuda, com o tema Metal. O segundo é o mesmo código com uma linha a mais, `FlatDarkLaf.setup()`.

## As opções, uma a uma

### Swing com FlatLaf

Vem dentro do JDK, então não há nada para baixar nem para empacotar além do [FlatLaf](https://www.formdev.com/flatlaf/), que troca o visual inteiro e aceita estilo por componente:

```java
collect.putClientProperty("FlatLaf.style", Map.of(
        "background", Theme.color(Palette.CREMA),
        "foreground", Theme.color(Palette.GROUND),
        "borderWidth", 0, "focusWidth", 0, "arc", 24));
```

O Swing continua mantido e evoluindo no OpenJDK. O custo aparece no código: foi a versão com mais linhas da tela principal, porque gráfico, mapa e linha da lista são `paintComponent` com Java 2D.

### JavaFX com AtlantaFX

É a opção mais completa fora do JDK: grafo de cena, CSS, animação e propriedades observáveis. O [AtlantaFX](https://github.com/mkpaz/atlantafx) entrega um tema moderno. Fique de olho nas versões: o JavaFX 27 exige JDK 25 ou superior, e o AtlantaFX 3 exige JavaFX 27.

### SWT

Usa os widgets do sistema operacional, os mesmos do Eclipse. É a melhor escolha quando o aplicativo precisa parecer nativo sem esforço, e a pior quando você quer controlar o visual: no GTK, o canto do botão é decidido pelo tema, e os pixels da minha tela nunca bateram exatamente com os das outras.

Tropecei numa pegadinha: `display.loadFont(...)` devolve `true` no Linux, mas a fonte não aparece, porque o Pango já leu a lista de fontes antes. Resolvi avisando o Pango com uma chamada pela FFM API.

### GTK 4 com Java-GI

O [Java-GI](https://java-gi.org/) gera bindings Java para GTK e libadwaita em cima da FFM API, sem JNI. O código tem cara de Java:

```java
SwitchRow row = new SwitchRow();
row.setTitle(title);
row.setActive(active);
```

A libadwaita deu, para mim, a janela de preferências mais bonita sem estilo nenhum. Só que a versão que usei é a 1.0.0-RC3, e encontrei um defeito nela: os degradês saem com a cor errada. Contornei desenhando o degradê com cairo.

### Qt com Qt Jambi

O [Qt Jambi](https://github.com/OmixVisualization/qtjambi) traz o Qt 6 Widgets inteiro. O `QPainter` é o melhor pincel que usei nesta comparação. Leia a licença antes: LGPL 2.1 ou GPL, e a versão do Jambi precisa combinar com a do Qt instalado.

### Compose Multiplatform

É Kotlin, não Java, mas roda na JVM e chama as suas classes Java sem cerimônia. Foi a tela principal **mais curta**: 225 linhas. O estado muda, a tela se redesenha:

```kotlin
HeapMap(process) { region -> frame; transition.regionRgb(region) }
```

O preço é o build: o Compose depende do plugin do Gradle e do repositório Maven do Google. Não consegui resolver as dependências com Maven, então este é o único projeto Gradle do demo.

### Dear ImGui

O [imgui-java](https://github.com/SpaiR/imgui-java) redesenha a tela inteira a cada quadro, a partir do zero. Não existe widget guardado em memória, só chamadas:

```java
ImGui.sliderInt("Largest heap", heap,
        Preferences.HEAP_MIN_MB, Preferences.HEAP_MAX_MB);
ImGui.checkbox("Refresh every second", refresh);
```

É ótimo para ferramenta interna, editor de jogo e painel de depuração. Não espere acessibilidade nem aparência nativa.

### SDL3 com a FFM API

É o caminho do meu emulador. O SDL dá janela, entrada, áudio e controle. Não dá botão, nem texto, nem curva. A ligação com a biblioteca é Java puro:

```java
private static final Linker LINKER = Linker.nativeLinker();
private static final SymbolLookup LIBRARY =
        SymbolLookup.libraryLookup(libraryName(), Arena.global());

private static final MethodHandle INIT =
        function("SDL_Init", JAVA_BOOLEAN, JAVA_INT);
```

A tela ficou com 237 linhas, mais 263 só para declarar funções, montar uma imagem com as letras e desenhar triângulos. Para um jogo, vale cada linha. Para um formulário, não. No emulador, compilado como executável nativo, a primeira imagem aparece entre 76 e 90 ms. É outra medição, então não compare com as tabelas daqui.

![Tela de estados salvos do SelfMat NES, com a prévia do jogo sobre a partida em pausa](emulator-game.png)

### Chromium embutido com JCEF

O [JCEF](https://github.com/chromiumembedded/java-cef) coloca um Chromium dentro de uma janela Swing. A tela é HTML, CSS e JavaScript, e a página conversa com o Java por `cefQuery`. Se o seu time já faz web, é a curva de aprendizado mais curta.

Você leva um navegador inteiro junto: 360 MB em disco na minha máquina. E, no Linux com Wayland, a janela ficou preta até eu descobrir o motivo: o Chromium escolheu Wayland, mas a janela do Swing é X11.

```java
builder.addJcefArgs("--ozone-platform=x11");
```

## Com Quarkus

O [Quarkus Desktop](https://docs.quarkiverse.io/quarkus-desktop/dev/index.html) chegou à versão 1.0.0 com três extensões: AWT, Swing e SWT. Sua janela vira um bean, com injeção, configuração e eventos:

```java
@Singleton
public class MainWindow extends JFrame {

    @Inject
    Monitor monitor;

    void open(@Observes DesktopStartupEvent event) {
        Theme.install();
        add(new MonitorView(monitor));
        pack();
        setVisible(true);
    }
}
```

O observador já roda na thread certa. No SWT, a extensão também assume o laço de eventos, que todo aplicativo SWT precisa escrever:

```java
while (!shell.isDisposed()) {
    if (!display.readAndDispatch()) {
        display.sleep();
    }
}
```

Com `SwtStartupEvent`, esse trecho some.

Para JavaFX existe o [Quarkus FX](https://docs.quarkiverse.io/quarkus-fx/dev/index.html), com a mesma ideia e o evento `FxPostStartupEvent`.

### Executável nativo

Compilei três versões com o GraalVM: Swing e SWT, com Quarkus, e SDL3, sem framework. As três abrem com a tela completa e rodam sem JVM instalada.

O SDL3 foi o mais simples: bastou declarar as assinaturas das funções que chamo pela FFM API e a imagem com as letras. A compilação levou 35 segundos, e saiu um executável de 13 MB.

O SWT foi quase direto: precisei registrar os arquivos de fonte e as duas chamadas ao Pango que fiz pela FFM API. O resultado é um executável de 34 MB.

O Swing deu mais trabalho. O FlatLaf cria as classes de cada componente a partir do nome delas, e o GraalVM só inclui o que consegue ver no código. A saída é rodar o aplicativo uma vez com o agente do GraalVM, que anota o que foi usado:

```shell
java -agentlib:native-image-agent=config-output-dir=metadata -jar app.jar
```

Mesmo assim faltaram duas classes do próprio Swing, que acrescentei à mão. O executável ficou com 83 MB, mais uns 5 MB de bibliotecas do JDK ao lado dele. Passe por todas as telas enquanto o agente roda: o que você não abrir, ele não anota.

**Atenção à versão do GraalVM.** O Quarkus 4 não compila nativo com o Oracle GraalVM 25.0.5: o build para com `NoSuchMethodError: registerBuildTimeIndyIncludeList`. O GraalVM Community funciona, e a [issue do Quarkus](https://github.com/quarkusio/quarkus/issues/58350) diz que a correção chega ao Oracle GraalVM na 25.0.6, em janeiro.

## Com Spring

O Spring Boot não tem integração com biblioteca de interface. Procurei no código do projeto: JavaFX não aparece nenhuma vez. O que existe é uma opção no `SpringApplicationBuilder`, porque o Boot liga o modo `headless` por padrão, e nesse modo o Swing se recusa a abrir janelas:

```java
new SpringApplicationBuilder(SwingSpringMain.class)
        .headless(false)
        .run(args);
```

Funciona, e você ganha injeção de dependências, dados e tudo o mais do Spring. Mas thread de interface, ciclo de vida e empacotamento ficam por sua conta.

## Os números

| Biblioteca | Janela na tela | Com cache AOT | Memória (RSS) | Memória (PSS) |
|---|---|---|---|---|
| SDL3 | 340 ms | 280 ms | 210 MB | 150 MB |
| Swing | 470 ms | 270 ms | 140 MB | 130 MB |
| SWT | 530 ms | 440 ms | 140 MB | 110 MB |
| Chromium (JCEF) | 650 ms | 520 ms | 980 MB | 450 MB |
| Dear ImGui | 660 ms | 500 ms | 240 MB | 180 MB |
| Qt | 920 ms | 670 ms | 280 MB | 250 MB |
| JavaFX | 1010 ms | 660 ms | 320 MB | 260 MB |
| Compose | 1210 ms | 440 ms | 290 MB | 230 MB |
| GTK 4 | 1580 ms | 750 ms | 350 MB | 310 MB |

O RSS soma a memória inteira de cada processo. O PSS divide o que é compartilhado entre os processos, então é o número mais justo para o Chromium, que abre oito. As duas colunas de memória são sem o cache.

Como medi: do início do processo até o botão principal aparecer na tela, lido nos pixels de uma área de trabalho oculta. Memória somada de todos os processos do aplicativo, 3 segundos depois. Todas as versões com `-Xmx256m`, copiadas para a memória (menos o Chromium, que ficou no disco), 10 execuções por rodada, de duas a três rodadas. O valor é a mediana, arredondada para a dezena. Só consigo olhar a tela a cada 16 ms, então trate diferenças de 20 ou 30 ms como empate. Não contei a primeira execução de cada uma, então os arquivos já estavam na memória: a primeira abertura depois de ligar o computador tende a demorar mais. Em algumas execuções com Swing, a janela não chegou a essa área de trabalho oculta, e eu repeti a execução. É uma máquina só, um Ryzen 5 5600GT com Linux e JDK 25.0.5: compare as linhas entre si, não com a sua máquina.

O que eu tiro daqui:

- **O Swing é rápido.** Menos de meio segundo na JVM comum, atrás só do SDL3, e com um dos menores consumos de memória. Para uma biblioteca com fama de pesada, é um belo resultado.
- **A ordem não é a da fama.** O Chromium tem fama de pesado e mesmo assim abre antes do JavaFX. A conta dele chega na memória: 450 MB de PSS, mais de três vezes o Swing.
- **Nenhuma é lenta de verdade.** A última colocada mostra a janela em 1,6 segundo, e em menos de 0,8 com o cache.

E com um framework junto:

| Versão | Janela na tela | Com cache AOT | Memória (RSS) | Memória (PSS) |
|---|---|---|---|---|
| Swing, sem framework | 470 ms | 270 ms | 140 MB | 130 MB |
| Swing + Quarkus | 660 ms | 430 ms | 170 MB | 150 MB |
| Swing + Spring Boot | 1160 ms | 580 ms | 180 MB | 160 MB |
| SWT, sem framework | 530 ms | 440 ms | 140 MB | 110 MB |
| SWT + Quarkus | 720 ms | 600 ms | 160 MB | 130 MB |
| JavaFX, sem framework | 1010 ms | 660 ms | 320 MB | 260 MB |
| JavaFX + Quarkus | 1190 ms | 920 ms | 320 MB | 260 MB |
| JavaFX + Spring Boot | 1700 ms | 920 ms | 370 MB | 310 MB |

Sem o cache, o Quarkus somou perto de 190 ms nas três bibliotecas, e o Spring Boot perto de 690 ms nas duas em que testei. Com o cache, a distância entre os dois diminui: no Swing o Quarkus ainda abre uns 150 ms antes, e no JavaFX os dois empatam, perto de 920 ms.

O executável nativo muda a escala:

| Executável nativo | Janela na tela | Memória (RSS) | Memória (PSS) |
|---|---|---|---|
| Swing + Quarkus | **80 ms** | 110 MB | 100 MB |
| SDL3, sem framework | 120 ms | 140 MB | 100 MB |
| SWT + Quarkus | 260 ms | 80 MB | 60 MB |

Um aplicativo Swing, com injeção de dependências, na tela em cerca de **80 ms**. O SDL3 vem logo atrás, no menor executável dos três. Só compilei essas versões: as outras bibliotecas podem se sair bem também.

### Startup de graça

O JDK 25 guarda as classes já carregadas e os perfis de execução num cache (JEP [483](https://openjdk.org/jeps/483), [514](https://openjdk.org/jeps/514) e [515](https://openjdk.org/jeps/515)). São dois comandos, e nenhuma linha do aplicativo muda:

```shell
java -XX:AOTCacheOutput=app.aot -jar app.jar
java -XX:AOTCache=app.aot -jar app.jar
```

Foi o melhor resultado pelo menor esforço. O Compose caiu de 1210 para 440 ms, o GTK 4 de 1580 para 750 e o JavaFX com Spring de 1700 para 920. O Swing, que já era rápido, caiu 41%. O SWT, o SDL3 e o Chromium ganharam menos, perto de 20%.

O custo é um arquivo a mais, de 16 a 55 MB nas versões em que conferi, que só serve para o mesmo JDK e os mesmos jars. Gere o cache no build, junto com o pacote. E não conte com ele para economizar memória: o PSS do Compose caiu de 230 para 210 MB, mas o do GTK 4 subiu de 310 para 340 e o do Swing com Spring, de 160 para 200.

### Linhas de código

| Biblioteca | Tela principal | Ligação com a biblioteca | Preferências |
|---|---|---|---|
| Compose | **225** | 0 | 36 |
| SDL3 | 237 | 263 | não fiz |
| Chromium (JCEF) | 275 | 0 | não fiz |
| Dear ImGui | 288 | 0 | 34 |
| Qt | 345 | 0 | **33** |
| GTK 4 | 372 | 0 | 57 |
| JavaFX | 410 | 0 | 37 |
| SWT | 412 | 22 | 55 |
| Swing | 421 | 0 | 40 |

Sem linhas em branco, comentários nem imports. Repare que a ordem muda entre as duas janelas: quando os componentes prontos bastam, todas ficam entre 33 e 57 linhas.

## Entregar para o usuário

Ninguém instala um `.jar`. O `jpackage`, que vem no JDK, gera um instalador com a JVM dentro. No Quarkus, a extensão de empacotamento do Quarkus Desktop gera `msi`, `dmg`, `deb`, `rpm`, AppImage, Flatpak e outros. Nos dois casos, cada formato é gerado no seu próprio sistema operacional, então prepare um CI com Windows, macOS e Linux.

## O que eu escolheria

- **Ferramenta de trabalho, sem complicação:** Swing com FlatLaf. Está no JDK e chega a um visual moderno.
- **Aplicativo rico, com animação:** JavaFX, ou Compose se o time aceita Kotlin e Gradle.
- **Parecer nativo:** SWT nos três sistemas, GTK 4 se o alvo é o GNOME.
- **Painel interno ou editor:** Dear ImGui.
- **Jogo ou emulador:** SDL3 com a FFM API. Escolhi isso para o SelfMat NES e escolheria de novo.
- **Time de web:** JCEF, sabendo o que pesa.
- **Já uso Quarkus:** Quarkus Desktop com Swing ou SWT, e executável nativo se a abertura importa.

A tela principal de cada versão roda com `make run LAB=<nome>`, e a janela de preferências com `make preferences LAB=<nome>`, no [repositório](https://github.com/omatheusmesmo/demos/tree/main/java/modern-desktop). Se você testar no Windows ou no macOS, me conte o que mudou: eu só medi no Linux.
