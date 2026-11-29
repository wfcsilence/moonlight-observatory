[![观月实验室 Moonlight Observatory · 满月下的高山湖泊](docs/cover.jpg)](https://wfcsilence.github.io/moonlight-observatory/)

<p align="center">
  <strong><a href="https://wfcsilence.github.io/moonlight-observatory/">打开观月实验室</a></strong>
  · <a href="#开始观测">离线使用</a>
  · <a href="https://github.com/wfcsilence/moonlight-observatory/tree/v3.0.0">V3.0.0</a>
  · <a href="https://github.com/wfcsilence/moonlight-observatory/issues">反馈与建议</a>
</p>

**观月实验室**是一个中文交互式天文实验。选定地点和时间，就能从地面、月面聚焦和宇宙视角观察同一轮月亮。你可以沿时间轴追踪月相，也可以控制大气和相机参数，对比月亮在眼前和照片中的样子。

## 实验画面

| 地面观测 | 大气对照 |
| --- | --- |
| [![地面观测界面，满月高悬于山林与湖泊上方](docs/screenshots/ground.jpg)](docs/screenshots/ground.jpg) | [![大气对照界面，左侧晴空中的月亮较亮，右侧沙尘中的月亮偏暖](docs/screenshots/atmosphere.jpg)](docs/screenshots/atmosphere.jpg) |
| 设置日期、时间和地点，沿 24 小时或朔望周期时间轴查看日月升落和月相变化。 | 左右画面共用同一地点、时刻和视角。以左侧晴空为基准，在右侧调节透明度、颗粒物、云层和人工天空光。 |

| 月面与相机 | 宇宙视角 |
| --- | --- |
| [![月面聚焦界面，中央是月面纹理，右侧是相机拍摄参数](docs/screenshots/camera.jpg)](docs/screenshots/camera.jpg) | [![月全食的日地月侧视图，月球处于地球本影内](docs/screenshots/eclipse.jpg)](docs/screenshots/eclipse.jpg) |
| 切换全画幅、APS-C 或手机，比较焦距、曝光和噪点。拖动月面构图，完成拍摄与后期的前后对照后可导出 PNG。 | 在轨道视角和地影侧视间切换，观察普通满月与月全食时，月球和地球本影的相对位置。 |

## 开始观测

- 打开 GitHub Pages 即可在线使用。手机竖屏默认打开手机版，横屏时自动切到电脑版。右上角可手动切换，本次打开页面时会保留手动选择。竖屏手动选电脑版后，转动手机即可看到完整的横向布局。[进入实验室](https://wfcsilence.github.io/moonlight-observatory/)
- 在文件页点击 **Download raw file** 保存 `index.html`，双击用浏览器即可离线使用。脚本、样式和图像均内嵌在同一文件中。[打开 index.html 文件页](index.html)

在左侧选地点、日期和时间，也可以点「回到此刻」。切换地点时，可选择保留同一时刻或当地钟点。用中央时间轴播放变化、跳转到日月升落或主要月相。双击地面或宇宙画面中的月球可进入月面聚焦。

## 试做三个观测

1. **看月色怎么变**。选择北京，设为 2026 年 11 月 24 日 23:00，进入「地面观测」。先开启大气对照，再选「沙尘」预设，观察同一轮月亮在晴空和沙尘中的亮度及色调。
2. **比较普通满月与月全食**。打开「现象导览」，分别选取 2026 年 11 月 24 日的普通满月和 2026 年 3 月 3 日的月全食。在「侧看地影」中观察月球是否进入本影，再点「看地面画面」查看该案例同一时刻的月色。
3. **用不同设备拍月亮**。进入「月面聚焦」和「相机实验室」，切换手机的主摄与长焦，或在全画幅与 APS-C 相机之间切换。拖动月面调整构图，试着改变 ISO 或后期设置，开启前后对照并导出 PNG。

## 实现与素材

| 内容 | 实现方式 |
| --- | --- |
| 页面与画面 | 单文件 HTML、CSS 和 JavaScript。Canvas 2D 绘制地面、月面和宇宙画面，三个视角共用同一观测设置。 |
| 天文计算 | 根据日期、经纬度和所选时区近似计算日月位置、月相、地月距离和地影。日月升落以天体中心经过几何地平线估算。 |
| 大气与相机 | 大气画面模拟透明度、散射、云遮和人工天空光的影响。相机使用代表性设备参数比较视角、曝光、细节与噪点，APS-C 按 1.5× 裁切，手机使用 6 mm 主摄和 15 mm 长焦。 |
| 部署 | GitHub Pages 从 `main` 根目录发布，`.nojekyll` 用于直接提供静态文件。 |

天体尺寸、距离和部分视角采用示意比例，大气、相机与日月位置计算供教学观测使用。月面纹理来自 NASA SVS / LRO，太阳使用 NASA/GSFC SVS、SDO Science Team 和 Virtual Solar Observatory 的 30.4 nm 极紫外影像，银河背景来自 ESO/S. Brunier（CC BY 4.0）。天文资料及其他素材署名可在实验室左栏的「模型与素材来源」查看。[月面影像](https://svs.gsfc.nasa.gov/4720) · [太阳影像](https://svs.gsfc.nasa.gov/3983/) · [银河影像](https://www.eso.org/public/images/eso0932a/)

## 版本与反馈

项目从月相与月色原型起步，随后加入真实月面纹理和日地月视角。V3 增加了大气对照和天象导览，并扩展了相机实验及移动端横屏体验。[查看 V1–V3 迭代记录](CHANGELOG.md)

如果观测画面与预期有出入，请在问题中写明浏览器、地点、日期、时间和所用视角。有新的课堂实验或拍摄场景想法，也可以在 Issues 中提出。[打开反馈入口](https://github.com/wfcsilence/moonlight-observatory/issues/new/choose)

## 项目维护

项目发起与维护由 [@wfcsilence](https://github.com/wfcsilence) 负责。Codex 协助实现、整理文档与发布。
