# 蛋岛体 · Dandao Ti

![蛋岛体常规字样](specimen/dandaoti.png)

蛋岛体是一款适合海报、标题和名字排印的中文展示字体。「蛋」的正圆落在闭合的三角上，「岛」从圆的左侧引出一笔，下方的「山」留出一道弧。

**2.004** · 常规 400 / 粗体 700 · 每个字重收录 [8,000 个汉字](charset.txt)，另有拉丁字母、数字和标点。

想先看自己的名字？完整下载并解压后，双击 `preview.html`，点画面中央的字就能输入。可以切换深浅底色、调整字距、比较两档字重。试字时无需联网。

## 下载与安装

| 字重 | 电脑安装 | 网页使用 |
| --- | --- | --- |
| 常规 400 | [下载常规 TTF](fonts/ttf/DandaoTi-Regular.ttf?raw=true) | [下载常规 WOFF2](fonts/web/DandaoTi-Regular.woff2?raw=true) |
| 粗体 700 | [下载粗体 TTF](fonts/ttf/DandaoTi-Bold.ttf?raw=true) | [下载粗体 WOFF2](fonts/web/DandaoTi-Bold.woff2?raw=true) |

在 macOS 或 Windows 上，双击两份 TTF 文件并安装。重新打开排版软件，搜索「蛋岛体」或 `Dandao Ti`。已装旧版时，先停用旧版再安装。

放大做标题时，常规能保留更多留白。小尺寸排印可以直接切换到粗体，避免额外描边挤住内侧圆角。

![蛋岛体粗体排印示例，萤火虫，草丛里亮起了小小的灯，一场无声的演唱会](specimen/firefly.png)

## 网页使用

复制整个 [fonts/web](fonts/web) 文件夹，保持样式表和两份 WOFF2 在同一目录。

```html
<link rel="stylesheet" href="./fonts/web/dandao-ti.css">
<h1 class="dandao" style="font-weight: 700">萤火虫</h1>
<p class="dandao" style="font-weight: 400">草丛里亮起了小小的灯</p>
```

给带有 `dandao` 的元素再加上 `dandao-alt` 类，就能启用 OpenType 的 `ss01` 替换字形。试字页选「高山与蒿草」，勾选「高字旁变体」即可比较。

## 版本与许可说明

本仓库提供 2.004 版字体成品和字样。[SHA-256 校验值](SHA256SUMS) 可用于核对下载的文件。

[Unicode 许可](notices/Unicode-License.txt) 仅适用于所用的 Unicode 数据。字体本身的商用、修改及再分发授权尚未声明。
