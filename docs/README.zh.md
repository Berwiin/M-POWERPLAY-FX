<div align="center">

# M-powerplay-FX

**为白色 ImmersionRC PowerPlay 打造的实时特效、胶片效果、边框和字幕。**<br>
屏幕和录像中都能看到，用滚轮切换。

<b>选择语言:</b> &nbsp;<a href="../README.md">English</a> &nbsp;|&nbsp; <a href="README.cs.md">Čeština</a> &nbsp;|&nbsp; <a href="README.es.md">Español</a> &nbsp;|&nbsp; <a href="README.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="README.fr.md">Français</a> &nbsp;|&nbsp; <a href="README.pl.md">Polski</a> &nbsp;|&nbsp; <b>中文</b>

<img src="img/zh/demo.webp" width="480" alt="特效依次切换">

### [打开分步指南](https://berwiin.github.io/M-powerplay-FX/?lang=zh)

[手册](MANUAL.zh.md) &nbsp;|&nbsp; [下载](https://github.com/Berwiin/M-powerplay-FX/releases) &nbsp;|&nbsp; [支持](https://ko-fi.com/martinfilip)

</div>

> [!TIP]
> **语言随时可以更改。** 本页面：顶部的链接。网页指南：顶部的按钮。设备菜单：*通用* → *语言*。

> [!NOTE]
> **可以正常使用。** 0.6 版已于 2026 年 12 月 22 日刷入一台真实的白色 PowerPlay：特效、边框、字幕、语言和录像均已在设备上确认。
> **0.8 版**带来全新菜单和滑块、带数字的图标、提示音、CRT 电视和更逼真的胶片，并且会记住语言和颜色（0.6 和 0.7 会忘记）。它通过了 CPU 模拟器中的全部测试，但还没有人在设备上确认。指南生成的是 0.8 版。想要稳妥，请使用 [v0.6](https://github.com/Berwiin/M-powerplay-FX/releases/tag/v0.6)。

> [!WARNING]
> 修改过的固件可能损坏设备。使用风险自负，不提供任何担保。请先完成指南第 2 步的备份，只需三分钟。本项目与 ImmersionRC 公司无关。

## 试试这些

三段短片，十二种搭配。每一种只需转几下滚轮。

**滑板公园** ([视频](https://berwiin.github.io/M-powerplay-FX/video/skate.mp4))

<table><tr><td width="25%" valign="top"><img src="img/tip-skate-1.webp" width="100%" alt="90 年代滑板录像带"><br><b>90 年代滑板录像带</b><br><sub>特效 1: <i>鱼眼</i><br>特效 2: <i>VHS</i>, 强度 3<br>色彩: <i>复古90</i><br>边框: <i>九十年代摄像机</i></sub></td><td width="25%" valign="top"><img src="img/tip-skate-2.webp" width="100%" alt="霓虹线条"><br><b>霓虹线条</b><br><sub>特效 1: <i>霓虹</i>, 强度 8</sub></td><td width="25%" valign="top"><img src="img/tip-skate-3.webp" width="100%" alt="漫画"><br><b>漫画</b><br><sub>特效 1: <i>素描</i><br>样式: <i>漫画</i><br>色彩: <i>鲜艳</i></sub></td><td width="25%" valign="top"><img src="img/tip-skate-4.webp" width="100%" alt="8 毫米的夏天"><br><b>8 毫米的夏天</b><br><sub>特效 1: <i>胶片</i><br>边框: <i>8毫米胶片</i><br>暗角: <i>3</i></sub></td></tr></table>

**夜间飞行** ([视频](https://berwiin.github.io/M-powerplay-FX/video/city.mp4))

<table><tr><td width="25%" valign="top"><img src="img/tip-city-1.webp" width="100%" alt="霓虹之梦"><br><b>霓虹之梦</b><br><sub>特效 1: <i>泛光</i><br>色彩: <i>鲜艳</i><br>画面标记: <i>电影黑边</i></sub></td><td width="25%" valign="top"><img src="img/tip-city-2.webp" width="100%" alt="热成像相机"><br><b>热成像相机</b><br><sub>特效 1: <i>热成像</i><br>样式: <i>彩虹</i><br>画面标记: <i>取景器</i></sub></td><td width="25%" valign="top"><img src="img/tip-city-3.webp" width="100%" alt="万花筒"><br><b>万花筒</b><br><sub>特效 1: <i>万花筒</i><br>样式: <i>六折</i><br>色彩: <i>鲜艳</i></sub></td><td width="25%" valign="top"><img src="img/tip-city-4.webp" width="100%" alt="老式显像管"><br><b>老式显像管</b><br><sub>特效 1: <i>故障</i>, 强度 3<br>特效 2: <i>显像管电视</i></sub></td></tr></table>

**火车进站** ([视频](https://berwiin.github.io/M-powerplay-FX/video/train.mp4))

<table><tr><td width="25%" valign="top"><img src="img/tip-train-1.webp" width="100%" alt="8 毫米暖色"><br><b>8 毫米暖色</b><br><sub>特效 1: <i>胶片</i><br>样式: <i>暖色</i><br>边框: <i>8毫米胶片</i></sub></td><td width="25%" valign="top"><img src="img/tip-train-2.webp" width="100%" alt="黑白电视"><br><b>黑白电视</b><br><sub>边框: <i>老电视</i><br>边框缩放: <i>4</i><br>屏幕效果: <i>黑白电视</i></sub></td><td width="25%" valign="top"><img src="img/tip-train-3.webp" width="100%" alt="默片"><br><b>默片</b><br><sub>特效 1: <i>老电影</i><br>样式: <i>默片</i><br>边框: <i>五十年代电影</i></sub></td><td width="25%" valign="top"><img src="img/tip-train-4.webp" width="100%" alt="燃烧的胶片，稍等片刻"><br><b>燃烧的胶片，稍等片刻</b><br><sub>边框: <i>燃烧胶片</i></sub></td></tr></table>

三个场景都是为本项目建模和渲染的（[源文件](https://github.com/Berwiin/M-powerplay-FX/blob/main/assets/demo)），并经过与设备中相同的引擎处理。

## 30 种特效，最多同时三种

![30 种特效，最多同时三种](img/zh/effects.webp)

选择 *特效 1*、*特效 2* 和 *特效 3*，它们会叠加在一起。每种特效都有自己的样式和 1 到 10 的强度滑块，也可以自动切换（*自动特效*），每隔几秒或每段录像换一次。

<table><tr><td width="50%">

**马赛克，12 种形状**

![马赛克，12 种形状](img/zh/mosaic.webp)

</td><td>

**万花筒，12 种镜像**

![万花筒，12 种镜像](img/zh/kaleido.webp)

</td></tr></table>

**红外、胶片和抖动**

![红外、胶片和抖动](img/zh/looks.webp)

## 老电视

![老电视](img/zh/crt.webp)

弧形玻璃、扫描线、荧光条纹和缓慢移动的亮带。可以作为特效使用，也可以作为*屏幕效果*覆盖在所有内容之上。

## 边框

![边框](img/zh/frames.webp)

胶片以每秒 16 或 24 格运行，有颗粒、灰尘、划痕、闪烁的灯光和永远不太正的片窗。相机和电视是为本项目渲染的图片，实时画面位于它们的屏幕中，绝不拉伸。

**整部手机，或者只要它的边框。** 滑块*边框缩放*可以不断拉近，直到只剩屏幕四周的边框。

![边框缩放](img/zh/zoom.webp)

<p align="center"><img src="img/burning.webp" width="32%" alt="燃烧胶片"> <img src="img/zh/title.webp" width="32%" alt="字幕"> <img src="img/glitch.webp" width="32%" alt="故障"></p>

## 自己的字幕

![自己的字幕](img/zh/titles.webp)

在网页指南中写 30 条字幕，任何语言、任选字体。在菜单中选择字幕、12 种样式之一和位置。

## 为滚轮设计的菜单

<p align="center"><img src="img/zh/walk.webp" width="480" alt="为滚轮设计的菜单"></p>

七个标签页，按使用顺序排列。样式和强度就在对应特效的下面。滚动时画面立即变化，返回即可恢复。菜单会在上次离开的位置打开。

**滑块**用于强度、亮度、对比度、饱和度、暗角、变焦、麦克风和码率。只占底部一条，效果一目了然。

**带数字的图标。** 屏幕角落显示已开启的内容，图标上的数字 1、2、3 就是菜单中特效的编号。可以放在任意角落，也可以关闭。它们不会被录进视频。

![为滚轮设计的菜单](img/zh/menu.webp)

English, Čeština, Español, Deutsch, Français, Polski, 中文。 七种语言，菜单和选中行各有 18 种颜色。

## 还有实用功能

| | |
|---|---|
| **码率** | 4、8、16、24、30 Mbps 或原厂 |
| **帧率** | 60P / 50P 或 30P / 25P |
| **麦克风音量** | +18 到 −18 dB、静音、自动 |
| **画面** | 12 种色彩、亮度、对比度、饱和度、暗角、最高 4 倍变焦、直方图 |
| **画面标记** | REC、时间、PLAY、倒带、取景器、电影黑边、三分线 |
| **开始提示音** | 两声短 = 开始录像，一声长 = 停止。也可以自己选择 |
| **滚轮** | 实时画面中：转动 = 切换特效，按住 = 强度 |
| **全部关闭** | 一次全部关闭 |

**它会记住什么。** 语言、颜色、图标、提示音、码率、麦克风等设置始终保留。特效、边框和字幕由你决定：*通用* → *记住特效*。默认关闭，每次开机都是干净的画面。如果记住的特效出了问题，开机后立即按住滚轮，就会不带特效启动。

## 如何获取

1. 打开**[指南](https://berwiin.github.io/M-powerplay-FX/?lang=zh)**，一步一步来：备份、检查、字幕、固件、刷入。
2. 工作台没有网络？下载 [`M-powerplay-FX-patcher.html`](https://github.com/Berwiin/M-powerplay-FX/blob/main/M-powerplay-FX-patcher.html)，双击打开。同样的指南，在 Windows 和 macOS 上离线可用。

你需要从[厂商下载页面](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544)获取原厂 `powerplay.bin` **2.0032.01**。它不属于本项目。指南在浏览器中把特效加入你的文件，不会上传任何内容。

| 型号 | |
|---|---|
| 白色 ImmersionRC PowerPlay，固件 2.0032.01 | 支持 |
| 黑色 PowerPlay SE、Gen2 HDMI（`SigmastarUpgradeSD.bin`） | **不支持**，芯片不同 |

**恢复原状：**用同样的方法刷入原厂 `powerplay.bin`，或指南根据你的备份生成的文件。

## 遇到问题，或者有想法？

有什么不能用，或者想要新的特效、边框或语言？欢迎在 GitHub 上直接给我留言。点击下面的链接，写几句话，发送即可。英语或你自己的语言都可以。

<h3 align="center"><a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=problem.md">报告问题</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=effect_request.md">请求新特效</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=test_report.md">告诉我结果如何</a></h3>

[开发者信息（英文）](../README.md)

## 致谢与许可

脚本、引擎和图像：MIT，见 [LICENSE](https://github.com/Berwiin/M-powerplay-FX/blob/main/LICENSE)。字体：Saira 和 Noto Sans SC，均为 SIL Open Font License。滚轮和强度的想法来自 INVIZ REPLAY 等摄像机风格固件，这里的所有代码和图片均为原创。PowerPlay 固件归其所有者所有，不包含在本仓库中。

## 支持这个项目

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/zh/kofi.svg" width="760" alt="这个项目靠咖啡运转 ko-fi.com/martinfilip"></a></p>

<p align="center">点击图片，或用手机扫描二维码。设备里也有同样的二维码：<i>通用</i> → <i>支持作者</i>。</p>

<p align="center"><a href="https://github.com/Berwiin/M-powerplay-FX"><img src="img/zh/star.svg" width="760" alt="在 GitHub 上点个星也是支持。"></a></p>
