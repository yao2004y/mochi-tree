# MochiTree · 灭霸版

一棵挂着 64 只「软萌麻薯版灭霸」的 3D 空间装置页。单文件 HTML，打开就是极光穹顶、镜面湖与星光夜庭。

![MochiTree](docs/cover.jpg)

本项目改造自 [xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree)（MIT License）。
原作的 64 只麻薯青蛙，被替换为紫罗兰紫皮肤 + 金色胸背铠甲 + 金手套嵌六色宝石的软萌造型；
9 帧 360° 转台贴图全部重绘，轮廓、比例与眼睛坐标严格对齐原图，因此转头、眨眼、注视、戳肚子、换釉色等交互与原作一致。

## 在线浏览

GitHub Pages：`https://yao2004y.github.io/mochi-tree/`

## 本地运行

```
python -m http.server 8080   # 打开 http://localhost:8080
```

首次加载需联网取 three.js 与 MediaPipe 两个 CDN 资源。摄像头手势控制需要 HTTPS 或 localhost。

## 玩法

- 拖动画面转视角，滚轮缩放
- 点肚子会陷下去，按住可以拎起来
- 左侧色板实时换釉色，左下角铭牌显示当前釉色与摆动幅度

## 致谢与许可

- 原始项目：[xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree)，MIT License（见 `LICENSE`）
- 本仓库仅修改角色贴图资源，其余代码与原作保持一致
- 角色形象版权归原权利方所有，本改造为个人非商业同人练习，请勿用于商业用途
