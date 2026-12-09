<p align="center">
  <img src="assets/banner_en.webp" alt="Qwen-SVG generates visuals, language, and audio through a shared code representation">
</p>


<p align="center">
  📖 <a href="README.zh-CN.md">Chinese</a> &nbsp;|&nbsp;
  🌐 <a href="README.md">English</a>
</p>

<p align="center">
  🏠 <a href="HOMEPAGE_URL">Homepage</a> &nbsp;|&nbsp;
  📝 <a href="BLOG_URL">Blog</a> &nbsp;|&nbsp;
  📄 <a href="PAPER_URL">Paper</a>
</p>

## Overview

**Qwen-SVG generates vision, language, and audio using a shared representation written entirely in code.**

- **Vision | Drawing with code 🎨** — Images and videos use `<path>` to draw shapes, `<linearGradient>` to depict light and shadow, and `<animateTransform>` to set objects in motion.
- **Language | Writing with code ✍️** — `<text>` lays out multilingual text, while `<path>` traces letterforms and calligraphic strokes.
- **Audio | Synthesizing sound with code 🎵** — `<cosine>` stores quantized cosine coefficients, and `<band>` represents low-level noise. A JavaScript decoder uses both to reconstruct speech, sound effects, and music.

## One code file for visuals, text, and sound

![The generated code appears on the left. On the right, three panels show the character’s movements, the Chinese subtitles, and the reconstructed speech waveform.](assets/tea-scene.gif)

The tea scene uses **CodeImage for appearance, CodeVideo for motion, CodeLanguage for subtitles, and CodeAudio for sound**.
CodeImage draws Doraemon and his teacup. CodeVideo animates him lifting the cup, CodeLanguage displays his dialogue as subtitles, and CodeAudio encodes his voice.
All four appear in a single SVG file. The browser renders the scene, and JavaScript decodes the audio.
[Watch the rendered video with sound (MP4)](assets/01doreamen.mp4) or download the [source file (SVG)](assets/01doreameng.svg) and open it in your browser. (If your browser blocks audio autoplay, click the scene to hear the sound.)


## Vision | Drawing with code

### CodeImage · Paths for shape and gradients for color

CodeImage builds objects from `<path>` elements and basic shapes. Gradients such as `<linearGradient>` depict lighting and materials, while `<g>` groups elements by object or part. This structure makes it easy to find and edit individual parts of a rendered image.
The photograph of lilacs and a teacup shows how a photo translates into code. Paths trace the outlines, gradients capture variations in the color of the petals and the tea, and opacity gives the glass its translucent appearance.
View the [rendered image (PNG)](assets/02lilac.png) or download the [image source (SVG)](assets/02lilac.svg) and open it in your browser.


![A reference photo of lilacs and a teacup appears alongside the vector image drawn layer by layer. The corresponding SVG code is highlighted as each layer appears.](assets/PixelImage-CodeImage.gif)


### CodeVideo · Animating objects with timed transforms

CodeVideo adds motion and timing to an image. It uses `<animateTransform>` or CSS `@keyframes` to move, rotate, and scale objects in a static scene. Parameters and keyframes specify how each object moves and when.
Separate keyframe rules control the swan’s wingbeats, its posture, and its movement across the water.
Watch the [rendered video (MP4)](assets/03swan.mp4) or download the [video source (SVG)](assets/03swan.svg) and open it in your browser.


![The swan’s keyframes, motion path, and corresponding CSS show how the code controls its movements and position.](assets/swan-keyframes.gif)



## Language | Writing with code

CodeLanguage encodes both the text and the shapes of its characters. It supports editable multilingual typesetting and calligraphy drawn with vector paths. Text can take two forms.
- **Typesetting with `<text>`** preserves the characters and uses fonts, coordinates, and spacing to control the layout. Each line of the English poem *Hope is the thing with feathers* is a separate text element, so both the words and the layout can be edited directly.
- **Writing with `<path>`** captures character outlines and the paths of individual strokes. In “Spring Dawn,” each character has its own `<g>` group. The `ink` paths define its outline, and the `median` paths trace its strokes in writing order. The result is a poem written in vertical calligraphy.
View the [rendered stroke paths (PNG)](assets/04spring.png) or download the [image source (SVG)](assets/04spring.svg) and open it in your browser.

![Text elements form the lines of English verse, and glyph paths form the Chinese calligraphy. The corresponding SVG code appears beside each example.](assets/hope-and-spring-dawn.gif)





## Audio | Synthesizing sound with code

CodeAudio represents speech, sound effects, and music through frequency components, energy values, and gain. Each `<cosine>` element stores quantized cosine coefficients for one window. The `<band>` elements describe the background energy envelope of low-level noise.
The JavaScript decoder reads these parameters, synthesizes a waveform for each window, and adds the waveforms where adjacent windows overlap. The figure labels the resulting waveform WaveAudio. In this example, 107 lines of code reconstruct 73,168 audio samples.

![The JavaScript decoder reads the audio code and synthesizes the frequency components step by step to reconstruct the speech waveform.](assets/codeaudio-reconstruction.gif)


Listen to the rendered audio (MP3) \[[Speech](assets/02voice.mp3)|[Music](assets/03music.mp3)|[Sound effects](assets/01bird.mp3)\],
or download the corresponding audio source (SVG) \[[Speech](assets/02voice.svg)|[Music](assets/03music.svg)|[Sound effects](assets/01bird.svg)\] and open it in your browser.
(If your browser blocks audio autoplay, click the page to hear the sound.)

### From curves to waveforms

![On the left, moving a control point changes a Bézier curve. On the right, changing a cosine coefficient reshapes the synthesized waveform.](assets/bezier-and-cosine.gif)

CodeImage draws a curve from a weighted combination of control points. CodeAudio reconstructs sound from a weighted combination of windowed cosine components. Adjusting a control point changes a shape in space, while adjusting a coefficient changes an oscillation over time. Both representations make those parameters explicit.

### Windowing and encoding

![The audio waveform is divided into overlapping windows, each paired with the code for its cosine coefficients.](assets/codeaudio-windowing.gif)

CodeAudio divides the waveform into short, overlapping windows. It encodes their cosine coefficients using C-DCT, a transform based on the modified discrete cosine transform (MDCT). The Mandarin speech sample shown here uses a 16 kHz sampling rate, a 64 ms window, and a 32 ms hop. Each `<cosine>` element records the selected frequency-bin indices and their quantized coefficients for one window.

### Coefficients and gain

![Windowed cosine components are weighted by their signed coefficients and summed to form the waveform for one window.](assets/codeaudio-cosines.gif)

`bins` stores frequency-bin indices and their signed coefficients. `gainOffsetDb` sets the gain offset of a window relative to its block. In this line from the clarinet waltz, the window at 9.536 seconds has a gain offset of −20 dB, and bin 50 has a quantized coefficient of −9.

```xml
<cosine at="9.536s" gainOffsetDb="-20" bins="50:-9"/>
```

## Citation

```bibtex
@misc{QwenSVG,
  title  = {{Qwen-SVG}: Unified Vision-Language-Audio Generation via Pure Code Representation},
  author = {Zhang, Zekai and Zhang, Yanran and Yin, Shengming and Yan, Kun and Xu, Xiao and Liu, Dayiheng and Zheng, Bo and Wu, Chenfei},
  year   = {2026},
  month  = dec
}
```
