# 三维停车模拟器

[English](README.md) · **简体中文**

在浏览器里驾驶[斯巴鲁森林人](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html?vehicle=forester)或[丰田卡罗拉](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html?vehicle=corolla)练习停车。切换驾驶座、俯视和倒车影像，观察转动方向盘时，车身四角与周围车辆的距离怎样变化。

**[开始停车练习](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html)** · [波士顿地图驾驶](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#drive=marked-2) · [全部练习](https://boyden.github.io/Parking-Simulator/)

## 试试倒车入库

1. 打开[地库入库](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#garage)，按 **P** 播放示范，车身刚开始转动时再按一次 **P** 暂停。
2. 按 **2** 从驾驶座看后视镜，按 **4** 看车尾与后墙的距离，再按 **3** 俯视车身与车位线的夹角。切换视角时，车辆停在同一位置。
3. 按 **R** 重来。在画面下方展开「场景设置」，将邻车停法改为「两侧贴线」。试着在同一位置转向，比较两侧的剩余空间。

## 更多练习

| 练习 | 观察重点 |
| --- | --- |
| [侧方停车](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html) | 倒车时，观察车头外角如何绕过前车。 |
| [直角转弯](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#turn=right,4,0.5) | 比较内侧前后轮的轨迹，看看后轮离墙角有多近。 |
| [内饰环视](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#cabin) | 转头查看立柱遮挡的区域，对比几面后视镜的视野。 |
| [眼点测距](https://boyden.github.io/Parking-Simulator/Sight-Test.html) | 调整眼睛离地高度，观察引擎盖遮挡的路面范围。 |
| [波士顿停车地图](https://boyden.github.io/Parking-Simulator/Mission-Hill-HMS.html) | 在 Mission Hill 和 Longwood 医学区附近选择练习地点。 |

## 操作

两款车在停车练习、[路考模拟](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#roadtest)和地图驾驶中共用一套操作。

| 动作 | 操作方式 |
| --- | --- |
| 前进与倒车 | 按住 **W** 或 **↑** 前进，按住 **↓** 倒车。松开后车辆会滑行。行驶中按住相反方向键，车会先减速到零，再反向行驶。 |
| 刹车 | 按 **空格** 或 **B**。 |
| 转向 | 按住 **A / D** 或 **← / →**，松开后方向盘自动回正。按 **C** 直接回正。 |
| 换挡与倒车 | 每按一次 **Shift** 升一级。按住 **S** 逐级降挡；到 D1 后，前进中先刹停，继续按住会在停稳后自动倒车；松开则停在 D1。 |
| 切换视角 | **1** 车外，**2** 驾驶座，**3** 俯视，**4** 倒车影像 |
| 重来 | **R** 重来当前练习或路考项目。地图驾驶中按 **R** 回到出发点。 |

在手机上，用屏幕按钮转向和行驶。按住降挡按钮逐级降挡；到 D1 后继续按住，车停稳后会自动倒车；松开则停在 D1。拖动画面可以环视。

停车练习和路考中，点「左打满」「右打满」或拖动转角滑条可以保持指定角度。变道另有左右四分之一圈按钮。停稳后可用微调按钮小幅前进或后退。

停车练习中按 **Z** 撤回，按 **P** 播放或暂停示范。按 **M** 查看连续路考路线或驾驶地图。按 **Esc** 退出地图驾驶。

## 语言和单位

首次打开默认使用**英文和美制单位**。点击顶部的地球图标，可分别切换界面语言和单位。例如，用中文练习时也可以看英里和英尺。浏览器会记住两项设置，练习场、测距页和地图共用同一选择。

[中文 · 公制](https://boyden.github.io/Parking-Simulator/?lang=zh&units=metric) · [中文 · 美制](https://boyden.github.io/Parking-Simulator/?lang=zh&units=us) · [English · Metric](https://boyden.github.io/Parking-Simulator/?lang=en&units=metric) · [English · US](https://boyden.github.io/Parking-Simulator/?lang=en&units=us)

美制下，停车时看英尺和英寸，较长路线看英里。切换单位不会移动车辆或重置练习。技术参考表和测量导出文件保留原始单位。

| 示例 | 美制 | 公制 |
| --- | --- | --- |
| 路程 | 1 mi | 1.61 km |
| 车速 | 10 mph | 16.1 km/h |
| 地库车位 | 8.99 × 18.01 ft | 2.74 m × 5.49 m |
| 单次微调 | 3.94 in | 10 cm |

换算结果已四舍五入。表中车位尺寸取自模拟场景。

## 在本机运行

请使用支持 WebGL 和 gzip 解压的新版浏览器。车模按需加载，第一次打开可能需要稍等。眼点测距记录保存在当前浏览器，可在测距页备份。

克隆或下载仓库后，在仓库根目录使用 Python 3 启动本地服务。

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory docs
```

打开[本地首页](http://127.0.0.1:8000/)。要停止服务，在终端按 **Ctrl+C**。

## 适用范围与署名

模拟器以美版 2021 Forester Premium 和 2021 Corolla LE 三厢为参考。卡罗拉车身改编自 [Nieve5677 的 2020 款三厢车模](https://sketchfab.com/3d-models/toyota-corolla-sedan-regular-2020-e595afd4ec5745a08f95cc5baeaa5ef0)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）。仪表台、方向盘、换挡台和门板在 Blender 中按美规 2021 LE 资料建模。车距、视野和道路几何均为估算。实际停车时，请观察周围环境并核对现场标牌。

[首页](https://boyden.github.io/Parking-Simulator/)底部的「模型来源与说明」列出了封面图来源。封面基于 [tonielpro520 的 2020 Subaru Forester](https://sketchfab.com/3d-models/2020-subaru-forester-611ae23685c14134b5a4f3decde248e9) 改编，作者标注 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。在停车练习中打开「选车与配色 → 全部车模与作者」，可查看车型、作者及改动说明。[停车地图](https://boyden.github.io/Parking-Simulator/Mission-Hill-HMS.html)列出了波士顿地图的数据来源。
