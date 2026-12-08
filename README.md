# Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation

[![切换到简体中文](assets/lang-zh-cn.svg)](README.zh-CN.md)

Zekai Zhang, Yanran Zhang, Shengming Yin, Xiao Xu, Kun Yan, Bo Zheng, Chenfei Wu

![Qwen-SVG, unified vision-language-audio generation via pure code representation](assets/qwen-svg-banner.jpg)

## Abstract

Language expresses meaning through words, images and videos capture appearance and motion in pixels, and audio records changes in amplitude over time. Qwen-SVG brings these modalities into a single code document. CodeLanguage represents multilingual text as typeset characters or glyph outlines. CodeImage describes objects with paths and gradients, and CodeVideo specifies how those objects move. CodeAudio represents speech, sound effects, and music with quantized cosine coefficients, gains, and band energies. A browser renders the scene, and a JavaScript decoder reconstructs the waveform. With this shared representation, we treat diverse multimodal generation tasks as instances of a single code generation problem.

![Figure 1. Prompts, code excerpts, and rendered outputs for the nine generation tasks.](assets/figures/overview.png)



## Unified Multimodal Code Representation

| Modality | Conventional Representation | Code Representation | What the code specifies |
| --- | --- | --- | --- |
| Language | NaturalLanguage | CodeLanguage | Unicode text and its layout, or the contours of individual glyphs |
| Image | PixelImage | CodeImage | Objects, vector paths, fills, and gradients |
| Video | PixelVideo | CodeVideo | The motion and visibility of scene elements over time |
| Audio | WaveAudio | CodeAudio | Frequency coefficients, gains, and band energies used to synthesize a waveform |

### An audiovisual scene in only one code document

![Code appears line by line on the left. Three panels on the right show Doraemon lifting a teacup, the Chinese dialogue subtitles, and the speech waveform.](assets/tea-scene.gif)

In the 4.4-second generated scene, Doraemon lifts a cup. The Chinese subtitles “咦 茶里有柠檬味” and “谁放了柠檬片呀” appear in sequence. The cup rises from 0.33 to 1.20 seconds. Speech begins at 1.09 seconds, while the cup is still moving. The three sections of code on the left specify the character’s motion (CodeVideo), the subtitles (CodeLanguage), and the speech (CodeAudio).

### CodeLanguage

![English verse and Chinese calligraphy appear beside their respective SVG source.](assets/hope-and-spring-dawn.gif)

For **typography**, CodeLanguage represents words as editable text and specifies their typeface, alignment, and spacing. In Emily Dickinson’s *Hope is the thing with feathers*, each line of verse is an SVG `<text>` element. A shared `x` coordinate aligns the lines on the left, and larger gaps between `y` positions separate the three stanzas.

For **calligraphy**, CodeLanguage can represent each character as a set of vector paths that describe its brushstrokes. In Meng Haoran’s *Spring Dawn* (春晓), each character has an SVG `<g>` group. Its `ink` paths define the outline, and its numbered `median` paths trace the strokes in writing order. The opening line, 春眠不觉晓, runs down the rightmost of four columns.

### CodeImage

![Three panels show a still-life photograph with purple flowers and tea, its progressive vector rendering, and the highlighted SVG source.](assets/PixelImage-CodeImage.gif)

In CodeImage, an SVG `<g>` element groups the paths and basic shapes that make up an object. The center panel reconstructs the PixelImage photograph on the left, layer by layer, while the right panel highlights the SVG for the shape being drawn. Gradients shade the lilac petals from pale to deep purple and the tea from amber to brown. An ellipse gives the glass saucer a visible rim and a translucent fill that lets the background show through.

This semantic grouping makes it easy to find and edit a single part of an object. On the electric guitar below, for example, the paths in `g-body-top` and `g-body-side` reference the gradients that color the body. Changing just 13 `stop-color` values in these gradients turns the finish from red-orange to blue. Both renderings use the same paths for the body, neck, pickguard, pickups, and strings.

![The same guitar with a red-orange finish on the left and a blue finish on the right. The strings and pickups line up in both versions.](assets/guitar-recolor.jpg)

### CodeVideo

![A playhead moves across nine swan keyframes. Below it, the active CSS keyframe is highlighted on the left. A blue path on the right connects the nine positions, with coordinates marked at 0%, 50%, and 100%.](assets/swan-keyframes.gif)

CodeVideo can move, rotate, or scale a group of paths using SVG `<animateTransform>` or CSS `@keyframes`. The animation above recreates a swan’s wingbeats from reference footage. Separate CSS keyframe rules control the sweep of the wings, the flex of the wingtips, the tilt of the body, and the curve of the neck.

As the swan beats its wings, the `kf_swim` rule moves the whole bird across the water. The blue path connects its nine keyframe positions over four seconds. The browser interpolates linearly between those positions, and the `translate` readout shows the current horizontal and vertical offsets as the playhead advances.


### CodeAudio

#### From CodeImage to CodeAudio

![Moving a control point bends the Bézier curve on the left. On the right, changing one cosine coefficient reshapes the summed waveform.](assets/bezier-and-cosine.gif)

CodeImage traces a Bézier curve by taking a weighted sum of its control points. In the quadratic example on the left, moving the middle control point shifts the curve at `t = 0.5` in the same direction by half the distance.

CodeAudio applies the same idea to sound by summing weighted, windowed cosines. On the right, increasing the magnitude of one coefficient strengthens the corresponding oscillation in that window of the waveform. Specifically, CodeAudio divides the waveform into short, overlapping windows and encodes their cosine coefficients with the Code-oriented Discrete Cosine Transform (C-DCT), an adaptation of the modified discrete cosine transform (MDCT).

#### Overlapping windows

[![A section of the Mandarin speech waveform expands into overlapping windows, with the corresponding cosine entries highlighted on the right.](assets/codeaudio-windowing.gif)](assets/audio-windows.jpg)

This Mandarin speech sample uses a 16 kHz sampling rate. Each window spans 64 ms (1,024 samples) and starts 32 ms (512 samples) after the previous one, so adjacent windows overlap by half. Each `<cosine>` element records selected frequency bins and their quantized coefficients for one window.

#### Cosine components

![Ten windowed cosine components stack up and sum to the dark waveform. The panel on the right shows each component’s frequency and signed coefficient.](assets/codeaudio-cosines.gif)

At 3.584 seconds into the speech sample, window 112 contains ten main cosine components. The dark trace shows their sum. The `bins` field identifies the frequency bins and their signed coefficients, while `gainOffsetDb` sets the window’s gain relative to its block.

For example, at 9.536 seconds, the window has a gain offset of −20 dB relative to its block. Frequency bin 50 has a signed coefficient of −9.

```xml
<cosine at="9.536s" gainOffsetDb="-20" bins="50:-9"/>
```

#### Waveform reconstruction

![The decoder highlights successive code entries on the left as the frequency components and reconstructed speech waveform appear on the right.](assets/codeaudio-reconstruction.gif)

A fixed JavaScript decoder reads the dominant components from `<cosine>` and the background energy envelope from `<band>`. It sums the contributions within each window, then adds the overlapping windows to reconstruct the waveform. In this example, 107 code rows produce 73,168 audio samples. [Hear the reconstruction (MP4)](assets/codeaudio-reconstruction.mp4)


## Unified Multimodal Code Generation

Our shared code representation lets Qwen-SVG perform different multimodal generation tasks within a single conditional code generation framework. For more examples, visit the [Case library](http://139.196.227.41:39538/library.html).

### NaturalLanguage-to-CodeLanguage

![The four lines of River Snow (江雪) appear in Chinese brush calligraphy beside the generated SVG.](assets/nine-task-gifs/01-T2L-江雪.gif)

### NaturalLanguage-to-CodeImage

![CodeImage renders a wooden bowl of oranges, one cut open, on a sunlit table.](assets/nine-task-gifs/02-T2I-木碗里的橙子.gif)


### NaturalLanguage-PixelImage-to-CodeImage

![A photograph of a bride and groom by the water at sunset appears alongside its CodeImage rendering.](assets/nine-task-gifs/03-TI2I-母亲节早餐.gif)


### NaturalLanguage-to-CodeVideo

![Mr. Krabs catches a rolling wooden sign in the workshop.](assets/nine-task-gifs/04-T2V-玛吉发脾气.gif)


### NaturalLanguage-PixelImage-to-CodeVideo

![Rain falls past a tiled roof in the animation generated from the reference photograph.](assets/nine-task-gifs/05-TI2V-瓦檐下的雨.gif)


### NaturalLanguage-PixelVideo-to-CodeVideo

![An orange-and-black butterfly beats its wings on orange-red flowers in the reference video and the CodeVideo rendering.](assets/nine-task-gifs/06-V2V-草地上的鸡群.gif)


### NaturalLanguage-to-CodeAudio

![The waveform and spectrogram of a ten-second clarinet waltz appear beside the generated CodeAudio.](assets/nine-task-gifs/07-T2A-单簧管圆舞曲.gif)


### NaturalLanguage-to-CodeVideo-CodeAudio

![Doraemon speaks and returns a book to a park bookshelf at sunset. The scene appears alongside its waveform and generated code.](assets/nine-task-gifs/08-T2AV-放回公园共享书架.gif)


### NaturalLanguage-PixelImage-to-CodeVideo-CodeAudio

![Maruko tosses a snowball into a metal bucket and exchanges lines with her older sister. The reference image appears alongside the generated scene.](assets/nine-task-gifs/09-TI2AV-雪球不打人.gif)


## Citation