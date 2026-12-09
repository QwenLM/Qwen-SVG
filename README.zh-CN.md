<p align="center">
  <img src="assets/banner_zh.webp" alt="Qwen-SVG，视觉、语言与音频的统一代码生成">
</p>


<p align="center">
  📖 <a href="README.zh-CN.md">中文</a> &nbsp;|&nbsp;
  🌐 <a href="README.md">英文</a>
</p>

<p align="center">
  🏠 <a href="HOMEPAGE_URL">主页</a> &nbsp;|&nbsp;
  📝 <a href="BLOG_URL">博客</a> &nbsp;|&nbsp;
  📄 <a href="PAPER_URL">论文</a>
</p>

## 概要

**Qwen-SVG 以纯代码表征，实现视觉、语言与音频的统一生成。**

- **视觉｜以码绘形🎨**：以 `<path>` 绘制形状、`<linearGradient>` 刻画光影、`<animateTransform>` 驱动运动，支持图像和视频生成。
- **语言｜以码书文✍️**：以 `<text>` 排版多语种文字，以 `<path>` 勾勒艺术字形，兼顾标准排版与书法表达。
- **音频｜以码传声🎵**：以 `<cosine>` 量化余弦系数，以 `<band>` 表征低幅噪声，经 JavaScript 解码重建语音、音效和音乐。

## 一份代码，“写”出多种模态


<p align="center">
  <img src="assets/tea-scene.gif" alt="Qwen-SVG，左侧显示生成代码，右侧依次呈现角色动作、中文字幕与重建的语音波形。">
</p>

在喝茶对白中，**CodeImage 写形态，CodeVideo 写动作，CodeLanguage 写字幕，CodeAudio 写声音**：
哆啦 A 梦与茶杯的外观由 CodeImage 描绘，举杯的动作由 CodeVideo 驱动，对白字幕由 CodeLanguage 呈现，角色语音由 CodeAudio 表征。
四类代码写入同一份SVG文件，经浏览器渲染与 JavaScript 音频解码，共同呈现完整的音画场景。
点击查看[渲染好的有声视频（MP4）](assets/01doreamen.mp4) ，或者点击查看[有声视频源码（SVG）](assets/01doreameng.svg) ，下载到本地使用浏览器打开。（注意：由于部分浏览器对自动播放声音的限制，可能需要点击屏幕才能播放声音）


## 视觉｜以码绘形

### CodeImage · 以路径绘形，以渐变赋色

CodeImage 以 `<path>` 和基本图形构建物体，以 `<linearGradient>` 等渐变描述光影与材质，并通过 `<g>` 按物体或部件组织代码。基于此，图像不仅能被渲染，也能被轻松的按结构定位和修改。
紫花与茶杯的案例展示了从照片到代码的转换：路径勾勒轮廓，渐变表现花瓣与茶汤的层次，透明度呈现玻璃质感。
点击查看[渲染好的图像（PNG）](assets/02lilac.png) ，或者点击查看[图像源码（SVG）](assets/02lilac.svg) ，下载到本地使用浏览器打开。

<p align="center">
  <img src="assets/PixelImage-CodeImage.gif" alt="参考照片、逐层绘制的矢量图与同步高亮的 SVG 代码，展示紫花和茶杯如何由代码构成。">
</p>

### CodeVideo · 以变换赋动，以时间编排

CodeVideo 在图像结构上加入运动与时间：以 `<animateTransform>` 或 CSS `@keyframes` 控制平移、旋转与缩放，将静态物体组织为动态场景。物体如何运动、何时运动，都由代码中的参数与关键帧描述。
天鹅案例将振翅、身体姿态与水面位移分别交给不同的关键帧规则控制。
点击查看[渲染好的视频（MP4）](assets/03swan.mp4) ，或者点击查看[视频源码（SVG）](assets/03swan.svg) ，下载到本地使用浏览器打开。

<p align="center">
  <img src="assets/swan-keyframes.gif" alt="天鹅的关键帧、运动轨迹与对应 CSS 代码，展示动作和位移的代码控制。">
</p>


## 语言｜以码书文

CodeLanguage 将文字内容与字形表达统一写入代码，既支持可编辑的多语种排版，也支持以矢量路径呈现艺术书法。我们区分了两种文字生成：
- **以 `<text>` 排版**：保留文字内容，以字体、坐标与间距控制版式。英文诗 *Hope is the thing with feathers* 按行组织为文本元素，文字与布局均可直接编辑。
- **以 `<path>` 写字**：描述字形轮廓与书写轨迹。《春晓》按字组织 `<g>` 分组，以 `ink` 路径定义轮廓、`median` 路径描述笔顺，呈现竖排书法。
点击查看书写轨迹[渲染好的图像（PNG）](assets/04spring.png) ，或者点击查看[图像源码（SVG）](assets/04spring.svg) ，下载到本地使用浏览器打开。

<p align="center">
  <img src="assets/hope-and-spring-dawn.gif" alt="英文诗行与中文书法分别由文本标签和字形路径呈现，旁边展示对应的 SVG 代码。">
</p>




## 音频｜以码传声

CodeAudio 将声音写为可解码的频率成分与能量参数：以 `<cosine>` 存储分窗后的量化余弦系数，以 `<band>` 描述低幅噪声的背景能量包络，配合增益参数，统一表征语音、音效与音乐。
JavaScript 解码器读取这些参数，合成各窗口的波形，再将相邻窗口重叠相加，得到可播放的声音。图中的 WaveAudio 即解码得到的波形；该样例由 107 行代码重建出 73,168 个采样点。

![JavaScript 解码器读取音频代码，逐步合成频率成分并重建语音波形。](assets/codeaudio-reconstruction.gif)
点击查看渲染好的声音（MP3）\[[语音](assets/02voice.mp3)|[音乐](assets/03music.mp3)|[音效](assets/01bird.mp3)\]，
或者点击查看对应的音频源码（SVG）\[[语音](assets/02voice.svg)|[音乐](assets/03music.svg)|[音效](assets/01bird.svg)\] ，下载到本地使用浏览器打开。
（注意：由于部分浏览器对自动播放声音的限制，可能需要点击屏幕才能播放声音）






### 从曲线到波形

![左侧调整控制点改变贝塞尔曲线，右侧调整余弦系数改变合成波形。](assets/bezier-and-cosine.gif)

CodeImage 通过控制点的加权组合绘制曲线，CodeAudio 通过加窗余弦分量的加权组合重建声音。前者调整空间中的形状，后者调整时间中的振荡，两者都以显式参数组织内容。

### 分窗与编码

[![音频被划分为相互重叠的短窗，每个窗口对应一组余弦系数代码。](assets/codeaudio-windowing.gif)](assets/audio-windows.jpg)

CodeAudio 将波形划分为相互重叠的短窗，采用基于修正离散余弦变换（MDCT）的 C-DCT 编码余弦系数。图示普通话样例采用 16 kHz 采样率，窗口长 64 毫秒、步长 32 毫秒；每个 `<cosine>` 元素记录一窗中选取的频率序号及其量化系数。

### 系数与增益

![加窗余弦分量按带符号系数叠加，形成窗口内的音频波形。](assets/codeaudio-cosines.gif)

`bins` 存储频率序号与带符号系数，`gainOffsetDb` 控制窗口相对所在块的增益偏移。例如，下面这行来自单簧管圆舞曲，记录第 9.536 秒处窗口的增益偏移，以及频率序号 50 对应的量化系数：

```xml
<cosine at="9.536s" gainOffsetDb="-20" bins="50:-9"/>
```

## 引用

```bibtex
@misc{QwenSVG,
  title  = {{Qwen-SVG}: Unified Vision-Language-Audio Generation via Pure Code Representation},
  author = {Zhang, Zekai and Zhang, Yanran and Yin, Shengming and Yan, Kun and Xu, Xiao and Liu, Dayiheng and Zheng, Bo and Wu, Chenfei},
  year   = {2026},
  month  = dec
}
```
