# Qwen-SVG：以纯代码表示统一生成视觉、语言与音频

[![Read in English](assets/lang-en.svg)](README.md)

Zekai Zhang, Yanran Zhang, Shengming Yin, Xiao Xu, Kun Yan, Bo Zheng, Chenfei Wu

![Qwen-SVG，视觉、语言与音频的统一代码生成](assets/qwen-svg-banner.jpg)

## 摘要

语言用词句表达意义，图像和视频用像素记录外观与运动，音频用波形记录振幅随时间的变化。Qwen-SVG 将这些模态写入同一份代码文档。CodeLanguage 通过字符排版或字形轮廓呈现多语种文字。CodeImage 用路径和渐变描述物体，CodeVideo 定义物体如何运动。CodeAudio 用量化的余弦系数、增益和频带能量表示语音、音效与音乐。浏览器渲染画面，JavaScript 解码器重建音频波形。在这一表示下，不同的多模态生成任务都可以表述为同一个代码生成问题。

[观看音画演示（含声音）](assets/tea-dialogue.mp4) · [统一多模态代码表示](#统一多模态代码表示) · [统一多模态代码生成](#统一多模态代码生成)

<details>
<summary>展开图 1 · 九项生成任务总览</summary>

![论文总览图，按任务展示输入、生成的代码片段、渲染画面和音频波形](assets/figures/overview.png)

**图 1.** 英文诗与中文书法展示了字符串排版和字形轮廓两种文字表示。吉他案例并列呈现输入照片与代码渲染的图像，蝴蝶案例展示参考视频与重绘后的振翅轨迹。在喝茶动画中，举杯动作与说话声来自同一份代码文档。[查看原尺寸图](assets/figures/overview.png)

</details>

## 统一多模态代码表示

| 模态 | 常规表示 | 代码表示 | 代码描述的内容 |
| --- | --- | --- | --- |
| 语言 | NaturalLanguage | CodeLanguage | Unicode 字符及其版式，或单字的轮廓 |
| 图像 | PixelImage | CodeImage | 物体的矢量路径、填充与渐变 |
| 视频 | PixelVideo | CodeVideo | 场景元素的运动，以及何时出现或消失 |
| 音频 | WaveAudio | CodeAudio | 合成波形所需的频率系数、增益与频带能量 |

### 一份文档中的喝茶动画

![左侧逐行显示代码，右侧三个面板从上到下呈现哆啦 A 梦举杯的画面、中文字幕和语音波形。](assets/tea-scene.gif)

在这段 4.4 秒的生成动画中，哆啦 A 梦从第 0.33 秒开始举杯，第 1.20 秒完成动作。他在第 1.09 秒开口，此时杯子仍在移动。画面上先出现字幕「咦 茶里有柠檬味」，随后换成「谁放了柠檬片呀」。左侧三段代码分别描述角色动作（CodeVideo）、字幕（CodeLanguage）和语音（CodeAudio）。右下角显示的是重建的语音波形（WaveAudio）。

[观看有声喝茶演示（MP4）](assets/tea-dialogue.mp4)

### CodeLanguage · 排版与书法

![英文诗行与中文书法分别出现在各自的 SVG 源码旁。](assets/hope-and-spring-dawn.gif)

在**排版**（Typography）中，CodeLanguage 将文字保存为可编辑的文本，并指定字体、对齐方式和行距。在艾米莉·狄金森的 *Hope is the thing with feathers* 中，每行诗都是一个 SVG `<text>` 元素。各行的 `x` 坐标相同，因此左端对齐。诗节之间的 `y` 坐标间距更大，将全诗分为三节。

在**书法**（Calligraphy）中，CodeLanguage 可以用矢量路径描述笔画的形状和书写顺序。在孟浩然的《春晓》中，每个字各占一个 SVG `<g>` 分组。组内的 `ink` 路径定义字形轮廓，`median` 路径按笔顺编号，逐笔描出书写轨迹。全诗竖排四列，首句「春眠不觉晓」从最右列顶端向下读。

![从左至右分别是志莽行书（Zhi Mang Xing）、英文衬线体 Playfair Display 和英文手写体 Kaushan Script](assets/lettering-styles.jpg)

### CodeImage · 物体与外观

![三个面板依次展示紫花与茶杯的静物照片、逐步绘制的矢量图，以及同步高亮的 SVG 源码。](assets/PixelImage-CodeImage.gif)

CodeImage 将构成同一物体的 SVG 路径和基本图形放在一个 `<g>` 分组中。左侧的照片是 PixelImage 输入，中间逐层重绘这幅静物，右侧同步高亮当前图形的 SVG 代码。渐变让丁香花瓣从浅紫过渡到深紫，也让茶汤从琥珀色过渡到棕色。玻璃杯碟用椭圆描出清晰的边缘，半透明的填充让下方的背景透出来。动图接近结尾时，各层短暂分开，展示了成图中物体之间的遮挡关系。

CodeImage 按物体或部件为分组命名，因此可以按名称找到要编辑的部位。以下图的电吉他为例，`g-body-top` 和 `g-body-side` 两组中的路径分别引用了琴身正面和侧面的渐变。只需修改这些渐变中的 13 个 `stop-color` 值，就能将琴身从红橙色改为蓝色。两幅图中的琴身、琴颈、护板、拾音器和琴弦都使用相同的路径。

![同一把电吉他改色前后，左侧为红橙色琴身，右侧为蓝色琴身，琴弦和拾音器的位置相同](assets/guitar-recolor.jpg)

### CodeVideo · 运动与时间

![播放指针经过九个天鹅关键帧。左下方的 CSS 高亮当前关键帧，右下方的蓝色轨迹连起九个位置，并标出 0%、50% 和 100% 处的坐标。](assets/swan-keyframes.gif)

CodeVideo 可以用 SVG 的 `<animateTransform>` 或 CSS 的 `@keyframes` 对一组路径进行平移、旋转或缩放。上方的动画根据实拍视频重现了天鹅振翅的动作。翅膀的挥动、翼尖的弯折、身体的倾斜和颈部曲线的变化，分别由不同的 CSS 关键帧规则控制。

天鹅振翅的同时，`kf_swim` 规则控制整只天鹅在水面上移动。蓝色轨迹连接它在 4 秒内经过的九个关键帧位置。浏览器在相邻位置之间做线性插值。随着播放指针前进，`translate` 读数同步显示当前的水平和垂直位移。[查看原分辨率关键帧演示（MP4）](assets/swan-keyframes.mp4)

[![CodeVideo 播放片段，一只白天鹅在深色水面上展开双翅、向下拍水](assets/swan-motion.webp)](assets/swan.mp4)

同样的写法也能编排多个物体。夜间车流用 30 条关键帧规则，让 52 辆车在 5 秒内双向穿行。雨檐案例则保留参考图中的屋顶和墙面，只让远、中、近三层雨线各自运动。

### CodeAudio · 声音的频率与增益

#### 从 CodeImage 到 CodeAudio

![左侧移动控制点，贝塞尔曲线随之弯曲。右侧改变一个余弦系数，各分量叠加形成的波形随之变化。](assets/bezier-and-cosine.gif)

CodeImage 对控制点的位置加权求和，绘出贝塞尔曲线。以左侧的二次曲线为例，移动中间控制点时，曲线上 `t = 0.5` 处的点沿同一方向移动，位移是控制点的一半。

CodeAudio 把同一思路用于声音，将加窗后的余弦分量加权求和。在右侧，增大一个系数的绝对值，就会增强这一窗波形中对应频率的振荡。具体来说，CodeAudio 将波形分成相互重叠的短窗，用面向代码的离散余弦变换（C-DCT）对各窗的余弦系数进行编码。C-DCT 基于修正离散余弦变换（MDCT）。

#### 音频分窗

[![普通话波形的一段被放大为多个相互重叠的短窗，右侧同步高亮对应的余弦系数代码。](assets/codeaudio-windowing.gif)](assets/audio-windows.jpg)

这段普通话以 16 kHz 采样。每个窗口覆盖 64 毫秒（1,024 个采样点），每隔 32 毫秒（512 个采样点）开始一个新窗口，因此相邻两窗重叠一半。每个 `<cosine>` 元素记录一窗中选取的频率序号及其量化系数。

#### 窗内的余弦分量

![十个加窗余弦分量逐一出现，相加后得到深色波形。右侧列出各分量的频率和带符号系数。](assets/codeaudio-cosines.gif)

语音第 3.584 秒处的窗口编号为 112，包含十个余弦分量。深色曲线是它们的和。`bins` 记录频率序号与带符号系数，`gainOffsetDb` 表示该窗相对所在块的增益偏移。

下面这行来自单簧管圆舞曲。它记录第 9.536 秒处的一个窗口，相对所在块的增益偏移为 −20 dB，频率序号 50 对应的带符号系数为 −9。

```xml
<cosine at="9.536s" gainOffsetDb="-20" bins="50:-9"/>
```

#### 波形重建

![解码器逐行高亮左侧代码，右侧逐步显示频率成分和重建的语音波形。](assets/codeaudio-reconstruction.gif)

固定的 JavaScript 解码器读取 `<cosine>` 中的主要频率成分和 `<band>` 中的背景能量包络，先在每个窗内求和，再将相邻窗口重叠相加，得到 WaveAudio。这个例子用 107 行代码还原出 73,168 个音频采样点。[播放有声重建演示（MP4）](assets/codeaudio-reconstruction.mp4)

可以在普通话样例中听到连续的语音，也可以在圆舞曲中听到乐句之间的停顿。[11.4 秒普通话长句](assets/mandarin-speech.mp4) · [10 秒单簧管圆舞曲](assets/clarinet.mp4)

## 统一多模态代码生成

基于这一共享表示，Qwen-SVG 可以在统一的条件代码生成框架下完成以下九项多模态生成任务。更多案例请访问[演示案例库](http://139.196.227.41:39538/library.html)。

### [NaturalLanguage-to-CodeLanguage](assets/figures/NaturalLanguage-to-CodeLanguage.png)

![《江雪》的四行诗句以毛笔书法呈现，旁边展示生成的 SVG 代码。](assets/nine-task-gifs/01-T2L-江雪.gif)

[竖排「文书处理」](assets/vertical-layout.jpg)（四字正立，先读右列的「文、书」，再读左列的「处、理」） · [三种书体](assets/lettering-styles.jpg)

### [NaturalLanguage-to-CodeImage](assets/figures/NaturalLanguage-to-CodeImage.png)

![CodeImage 绘出阳光下盛着橙子的木碗，其中一个橙子已经切开。](assets/nine-task-gifs/02-T2I-木碗里的橙子.gif)

[格子桌布上的葱爆羊肉](assets/scallion-lamb.mp4)

### [NaturalLanguage-PixelImage-to-CodeImage](assets/figures/NaturalLanguage-PixelImage-to-CodeImage.png)

![一对新人在夕阳下坐在水边，参考照片与 CodeImage 绘制的图像并排展示。](assets/nine-task-gifs/03-TI2I-落日下的婚礼.gif)

[电吉他](assets/electric-guitar.mp4) · [花瓶与牡丹](assets/peony-vase.mp4)

### [NaturalLanguage-to-CodeVideo](assets/figures/NaturalLanguage-to-CodeVideo.png)

![蟹老板在工作间接住滚动的木招牌。](assets/nine-task-gifs/04-T2V-蟹老板接住滚动的招牌.gif)

[高架桥下的夜间车流](assets/night-traffic.mp4) · [蟹老板接住招牌](assets/workshop-sign.mp4) · [黄昏公路上的皮卡](assets/highway-pickup.mp4)

### [NaturalLanguage-PixelImage-to-CodeVideo](assets/figures/NaturalLanguage-PixelImage-to-CodeVideo.png)

![以瓦檐照片为参考，CodeVideo 生成了雨从屋檐前落下的动画。](assets/nine-task-gifs/05-TI2V-瓦檐下的雨.gif)

[瓦檐下的三层雨线](assets/rainy-eaves.mp4)

### [NaturalLanguage-PixelVideo-to-CodeVideo](assets/figures/NaturalLanguage-PixelVideo-to-CodeVideo.png)

![橙黑色蝴蝶在橙红色花丛中振翅，参考视频与 CodeVideo 生成的动画并排展示。](assets/nine-task-gifs/06-V2V-橙红花上的蝴蝶.gif)

[天鹅振翅](assets/swan.mp4) · [蝴蝶飞行](assets/butterfly.mp4) · [路口的摩托车](assets/motorcycles.mp4) · [集装箱船驶过海面](assets/container-ship.mp4)

### [NaturalLanguage-to-CodeAudio](assets/figures/NaturalLanguage-to-CodeAudio.png)

![十秒单簧管圆舞曲的波形与频谱图旁展示了生成的 CodeAudio。](assets/nine-task-gifs/07-T2A-单簧管圆舞曲.gif)

[普通话长句](assets/mandarin-speech.mp4) · [两种音色的对白](assets/two-voices.mp4) · [四角色配音](assets/four-voices.mp4) · [单簧管圆舞曲](assets/clarinet.mp4)

### [NaturalLanguage-to-CodeVideo-CodeAudio](assets/figures/NaturalLanguage-to-CodeVideo-CodeAudio.png)

![黄昏时，哆啦 A 梦说完话，把书放回公园的共享书架。画面旁展示了语音波形和生成的代码。](assets/nine-task-gifs/08-T2AV-放回公园共享书架.gif)

[喝茶对白](assets/tea-dialogue.mp4) · [推糖罐的玻璃声](assets/sugar-jar.mp4) · [神社摇铃](assets/shrine-bell.mp4)

### [NaturalLanguage-PixelImage-to-CodeVideo-CodeAudio](assets/figures/NaturalLanguage-PixelImage-to-CodeVideo-CodeAudio.png)

![小丸子把雪球投进铁桶，与姐姐交谈。首帧参考图与生成的音画场景并排展示。](assets/nine-task-gifs/09-TI2AV-雪球不打人.gif)

[书桌前喝牛奶](assets/desk-dialogue.mp4) · [隔桌对话与口型](assets/table-dialogue.mp4) · [跨作品角色对话](assets/crossover-dialogue.mp4) · [托盘落桌与台词](assets/serving-tray.mp4)

## 项目进展

目前九类任务均已有可运行样例。接下来的评测包括在 Qwen-Image-Bench 上与 GPT、Claude、Gemini 对比，以及量化代码长度与表示成本。项目也在完善解码器和运行时规范，并研究更长片段中的音画同步与一致性。
