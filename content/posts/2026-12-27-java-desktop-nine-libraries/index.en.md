---
title: "Java on the desktop in 2027: the same screen in nine libraries"
date: 2026-12-27T12:00:00-03:00
draft: false
tags: ["Java", "Desktop", "Quarkus", "JavaFX", "Swing", "SDL3", "GraalVM", "Spring"]
author: "Matheus Oliveira"
slug: "java-desktop-the-same-screen-in-nine-libraries"
summary: "I wrote the same application in Swing, JavaFX, SWT, GTK 4, Qt, Compose, Dear ImGui, SDL3 and an embedded Chromium, some of them with Quarkus and Spring Boot too. Then I measured the time until the window appears, the memory and the lines of code."
description: "A hands-on comparison of the options for desktop applications in Java 25: Swing with FlatLaf, JavaFX, SWT, GTK 4 with Java-GI, Qt Jambi, Compose Multiplatform, Dear ImGui, SDL3 with the FFM API and JCEF, with Quarkus Desktop, Quarkus FX and Spring Boot, screenshots, startup, memory and verbosity."
cover:
  image: "cover.png"
  alt: "Desktop Java: one screen in nine toolkits, with startup, memory and lines of code"
  relative: true
---

I built [SelfMat NES](https://github.com/omatheusmesmo/selfmat-nes), a NES emulator in Java. Its first window was made with Swing. Later I replaced it all with SDL3, called straight from Java through the Foreign Function & Memory API, and everything is now drawn frame by frame on the graphics card:

![The SelfMat NES library: the list of games on the left and the chosen game running as a preview on the right](emulator-library.png)

I liked the result so much that it left me with a question: **if I started a desktop application in Java today, what would I choose?**

To answer it, I wrote the same application in nine libraries and measured them. The code is in [`java/modern-desktop`](https://github.com/omatheusmesmo/demos/tree/main/java/modern-desktop), in my demos repository.

## The application

**heapscope** is a monitor for Java processes: a list with a search field, a chart of the memory over the last minute, a map with every region of the G1 heap, and a button that runs the garbage collector. The data is made up and comes from a fixed seed, so every version starts from the same simulation.

![heapscope in Swing](swing.png)

I chose this screen because it doesn't fit in ready-made components. It has a chart with a gradient, an animation every second, 288 small squares that change color in a wave, and a font that isn't the system's. A library that can handle this can handle a CRUD.

There is only one copy of the logic, in plain Java, without a single user interface import. Each version only draws, and reports the clicks.

## Almost all of them get there

This is the first result, and it surprised me: from the screenshots, it's hard to tell which is which.

![The same screen in Swing, JavaFX, SWT, GTK 4, Qt, Compose, Dear ImGui, SDL3 and Chromium](all-labs.png)

The values change from one frame to the next because each capture is from a different moment of the same simulation.

So much for "Java desktop applications are ugly". What's ugly is the default look of some libraries, not what they can reach. To see that default, I made a second window in each one, using only ready-made components and no styling at all:

![A preferences window with the standard components of each library](preferences.png)

Now the personality of each one shows. The first picture is Swing without any help, in its Metal theme. The second is the same code with one more line, `FlatDarkLaf.setup()`.

## The options, one by one

### Swing with FlatLaf

It's part of the JDK, so there is nothing to download or package besides [FlatLaf](https://www.formdev.com/flatlaf/), which changes the whole look and accepts styles per component:

```java
collect.putClientProperty("FlatLaf.style", Map.of(
        "background", Theme.color(Palette.CREMA),
        "foreground", Theme.color(Palette.GROUND),
        "borderWidth", 0, "focusWidth", 0, "arc", 24));
```

Swing is still maintained and still evolving in OpenJDK. The cost shows in the code: it took the most lines for the main screen, because the chart, the map and the rows of the list are all `paintComponent` with Java 2D.

### JavaFX with AtlantaFX

This is the most complete option outside the JDK: a scene graph, CSS, animation and observable properties. [AtlantaFX](https://github.com/mkpaz/atlantafx) brings a modern theme. Watch the versions: JavaFX 27 needs JDK 25 or later, and AtlantaFX 3 needs JavaFX 27.

### SWT

It uses the widgets of the operating system, the same way Eclipse does. It's the best choice when the application has to look native without any effort, and the worst when you want control over the look: on GTK, the theme decides the corners of a button, and the pixels of my screen never quite matched the others.

I ran into a trap: `display.loadFont(...)` returns `true` on Linux, but the font doesn't show up, because Pango has already read the list of fonts. I solved it by telling Pango, with one call through the FFM API.

### GTK 4 with Java-GI

[Java-GI](https://java-gi.org/) generates Java bindings for GTK and libadwaita on top of the FFM API, without JNI. The code feels like Java:

```java
SwitchRow row = new SwitchRow();
row.setTitle(title);
row.setActive(active);
```

For me, libadwaita gave the best looking preferences window without any styling. But the version I used is 1.0.0-RC3, and I found a defect in it: gradients come out in the wrong color. I worked around it by drawing the gradient with cairo.

### Qt with Qt Jambi

[Qt Jambi](https://github.com/OmixVisualization/qtjambi) brings all of Qt 6 Widgets. `QPainter` is the best brush I used in this comparison. Read the license first: it's LGPL 2.1 or GPL, and the version of Jambi has to match the installed Qt.

### Compose Multiplatform

It's Kotlin, not Java, but it runs on the JVM and calls your Java classes without ceremony. It gave the **shortest** main screen: 225 lines. The state changes, and the screen redraws itself:

```kotlin
HeapMap(process) { region -> frame; transition.regionRgb(region) }
```

The price is the build: Compose depends on the Gradle plugin and on Google's Maven repository. I couldn't resolve its dependencies with Maven, so this is the only Gradle project in the demo.

### Dear ImGui

[imgui-java](https://github.com/SpaiR/imgui-java) redraws the whole screen on every frame, from scratch. No widget is kept in memory, there are only calls:

```java
ImGui.sliderInt("Largest heap", heap,
        Preferences.HEAP_MIN_MB, Preferences.HEAP_MAX_MB);
ImGui.checkbox("Refresh every second", refresh);
```

It's great for internal tools, game editors and debug panels. Don't expect accessibility or a native look.

### SDL3 with the FFM API

This is the path my emulator took. SDL gives you a window, input, audio and gamepads. It doesn't give you buttons, text or curves. The binding to the library is plain Java:

```java
private static final Linker LINKER = Linker.nativeLinker();
private static final SymbolLookup LIBRARY =
        SymbolLookup.libraryLookup(libraryName(), Arena.global());

private static final MethodHandle INIT =
        function("SDL_Init", JAVA_BOOLEAN, JAVA_INT);
```

The screen took 237 lines, plus 263 just to declare functions, build an image with the letters and draw triangles. For a game, every line is worth it. For a form, it isn't. In the emulator, compiled as a native executable, the first picture shows up in 76 to 90 ms. That's a different measurement, so don't compare it with the tables here.

![The saved states screen of SelfMat NES, with a preview of the game over the paused match](emulator-game.png)

### Embedded Chromium with JCEF

[JCEF](https://github.com/chromiumembedded/java-cef) puts a Chromium inside a Swing window. The screen is HTML, CSS and JavaScript, and the page talks to Java through `cefQuery`. If your team already works on the web, it's the shortest learning curve.

You ship a whole browser with it: 360 MB on disk on my machine. And on Linux with Wayland the window stayed black until I found out why: Chromium picked Wayland, but the Swing window is X11.

```java
builder.addJcefArgs("--ozone-platform=x11");
```

## With Quarkus

[Quarkus Desktop](https://docs.quarkiverse.io/quarkus-desktop/dev/index.html) reached version 1.0.0 with three extensions: AWT, Swing and SWT. Your window becomes a bean, with injection, configuration and events:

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

The observer already runs on the right thread. With SWT, the extension also takes over the event loop that every SWT application has to write:

```java
while (!shell.isDisposed()) {
    if (!display.readAndDispatch()) {
        display.sleep();
    }
}
```

With `SwtStartupEvent`, that code is gone.

For JavaFX there is [Quarkus FX](https://docs.quarkiverse.io/quarkus-fx/dev/index.html), with the same idea and the `FxPostStartupEvent` event.

### Native executable

I compiled three versions with GraalVM: Swing and SWT, with Quarkus, and SDL3, with no framework. All three open with the complete screen and run without a JVM installed.

SDL3 was the simplest: I only had to declare the signatures of the functions I call with the FFM API and the picture with the letters. The build took 35 seconds and produced a 13 MB executable.

SWT was almost direct: I had to register the font files and the two calls to Pango that I made with the FFM API. The result is a 34 MB executable.

Swing took more work. FlatLaf creates the classes of each component from their names, and GraalVM only includes what it can see in the code. The way out is to run the application once with the GraalVM agent, which writes down what was used:

```shell
java -agentlib:native-image-agent=config-output-dir=metadata -jar app.jar
```

Even so, two classes of Swing itself were missing, and I added them by hand. The executable has 83 MB, plus about 5 MB of JDK libraries next to it. Go through every screen while the agent runs: what you don't open, it doesn't write down.

**Watch your GraalVM version.** Quarkus 4 can't build a native executable with Oracle GraalVM 25.0.5: the build stops with `NoSuchMethodError: registerBuildTimeIndyIncludeList`. GraalVM Community works, and the [Quarkus issue](https://github.com/quarkusio/quarkus/issues/58350) says the fix reaches Oracle GraalVM in 25.0.6, in January.

## With Spring

Spring Boot has no integration with any user interface library. I searched the code of the project: JavaFX doesn't appear once. What exists is an option in `SpringApplicationBuilder`, because Boot turns on `headless` mode by default, and in that mode Swing refuses to open windows:

```java
new SpringApplicationBuilder(SwingSpringMain.class)
        .headless(false)
        .run(args);
```

It works, and you get dependency injection, data access and everything else from Spring. But the user interface thread, the lifecycle and the packaging are up to you.

## The numbers

| Library | Window on screen | With the AOT cache | Memory (RSS) | Memory (PSS) |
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

RSS adds up the whole memory of each process. PSS splits what the processes share, so it's the fairer number for Chromium, which opens eight of them. Both memory columns are without the cache.

How I measured: from the start of the process until the main button appears on the screen, read from the pixels of a hidden desktop. Memory is the sum of every process of the application, 3 seconds later. Every version ran with `-Xmx256m`, copied to memory first (except Chromium, which stayed on disk), 10 runs per round, two or three rounds. The value is the median, rounded to the nearest ten. I can only look at the screen every 16 ms, so treat differences of 20 or 30 ms as a tie. I didn't count the first run of each one, so the files were already in memory: the first start after you turn on the computer tends to take longer. In a few runs with Swing the window never reached that hidden desktop, and I repeated the run. It's a single machine, a Ryzen 5 5600GT with Linux and JDK 25.0.5: compare the rows with each other, not with your machine.

What I take from this:

- **Swing is fast.** Less than half a second on the plain JVM, behind SDL3 only, with one of the smallest memory footprints. For a library known as heavy, that's a great result.
- **The order doesn't match the reputations.** Chromium is known as heavy and still opens before JavaFX. Its bill comes in memory: 450 MB of PSS, more than three times Swing.
- **None of them is really slow.** The last one shows its window in 1.6 seconds, and in less than 0.8 with the cache.

And with a framework on top:

| Version | Window on screen | With the AOT cache | Memory (RSS) | Memory (PSS) |
|---|---|---|---|---|
| Swing, no framework | 470 ms | 270 ms | 140 MB | 130 MB |
| Swing + Quarkus | 660 ms | 430 ms | 170 MB | 150 MB |
| Swing + Spring Boot | 1160 ms | 580 ms | 180 MB | 160 MB |
| SWT, no framework | 530 ms | 440 ms | 140 MB | 110 MB |
| SWT + Quarkus | 720 ms | 600 ms | 160 MB | 130 MB |
| JavaFX, no framework | 1010 ms | 660 ms | 320 MB | 260 MB |
| JavaFX + Quarkus | 1190 ms | 920 ms | 320 MB | 260 MB |
| JavaFX + Spring Boot | 1700 ms | 920 ms | 370 MB | 310 MB |

Without the cache, Quarkus added around 190 ms on the three libraries, and Spring Boot around 690 ms on the two I tested. With the cache, the two get closer: on Swing, Quarkus still opens about 150 ms earlier, and on JavaFX they tie, around 920 ms.

The native executable changes the scale:

| Native executable | Window on screen | Memory (RSS) | Memory (PSS) |
|---|---|---|---|
| Swing + Quarkus | **80 ms** | 110 MB | 100 MB |
| SDL3, no framework | 120 ms | 140 MB | 100 MB |
| SWT + Quarkus | 260 ms | 80 MB | 60 MB |

A Swing application, with dependency injection, on screen in about **80 ms**. SDL3 comes right behind, with the smallest executable of the three. I only compiled these versions: the other libraries may do well too.

### Startup for free

JDK 25 keeps the loaded classes and the execution profiles in a cache (JEP [483](https://openjdk.org/jeps/483), [514](https://openjdk.org/jeps/514) and [515](https://openjdk.org/jeps/515)). It takes two commands, and not one line of the application changes:

```shell
java -XX:AOTCacheOutput=app.aot -jar app.jar
java -XX:AOTCache=app.aot -jar app.jar
```

It was the best result for the least effort. Compose went from 1210 to 440 ms, GTK 4 from 1580 to 750 and JavaFX with Spring from 1700 to 920. Swing, which was already fast, dropped by 41%. SWT, SDL3 and Chromium gained less, around 20%.

The cost is one more file, 16 to 55 MB in the versions I checked, that only works with the same JDK and the same jars. Create the cache in your build, together with the package. And don't count on it to save memory: the PSS of Compose went down from 230 to 210 MB, but GTK 4 went up from 310 to 340 and Swing with Spring from 160 to 200.

### Lines of code

| Library | Main screen | Binding to the library | Preferences |
|---|---|---|---|
| Compose | **225** | 0 | 36 |
| SDL3 | 237 | 263 | not made |
| Chromium (JCEF) | 275 | 0 | not made |
| Dear ImGui | 288 | 0 | 34 |
| Qt | 345 | 0 | **33** |
| GTK 4 | 372 | 0 | 57 |
| JavaFX | 410 | 0 | 37 |
| SWT | 412 | 22 | 55 |
| Swing | 421 | 0 | 40 |

Blank lines, comments and imports are left out. Notice how the order changes between the two windows: when the ready-made components are enough, they all land between 33 and 57 lines.

## Shipping it to people

Nobody installs a `.jar`. `jpackage`, which comes with the JDK, makes an installer with the JVM inside. On Quarkus, the packaging extension of Quarkus Desktop makes `msi`, `dmg`, `deb`, `rpm`, AppImage, Flatpak and others. In both cases each format is made on its own operating system, so prepare a CI with Windows, macOS and Linux.

## What I would choose

- **A work tool, without complications:** Swing with FlatLaf. It's in the JDK and it reaches a modern look.
- **A rich application, with animation:** JavaFX, or Compose if the team accepts Kotlin and Gradle.
- **A native look:** SWT on the three systems, GTK 4 if the target is GNOME.
- **An internal panel or an editor:** Dear ImGui.
- **A game or an emulator:** SDL3 with the FFM API. I chose it for SelfMat NES and would choose it again.
- **A web team:** JCEF, knowing what it weighs.
- **Already on Quarkus:** Quarkus Desktop with Swing or SWT, and a native executable if startup matters.

The main screen of each version runs with `make run LAB=<name>`, and the preferences window with `make preferences LAB=<name>`, in the [repository](https://github.com/omatheusmesmo/demos/tree/main/java/modern-desktop). If you try it on Windows or macOS, tell me what changed: I only measured on Linux.
