# Starlit Christmas · 星夜圣诞树

星光从湖面升起，绕成一棵圣诞树。粉星点亮树梢，两束流光在烟花中画出一颗心。

**[播放音乐版](https://tesla-yu.github.io/starlit-christmas/music.html)**　·　**[打开静音版](https://tesla-yu.github.io/starlit-christmas/)**

![Merry Christmas · 愿每一场初雪，都有你在。](preview.webp)

## 离线使用

下载一个 HTML 文件，用浏览器打开即可。两个版本都没有指定收件人，也没有外部脚本、统计服务或字体下载。

| 版本 | 观看方式 | 源码 |
| --- | --- | --- |
| [下载音乐版](https://github.com/TESLA-YU/starlit-christmas/raw/refs/heads/main/music.html) | 轻点播放，音乐和动画一起开始。右上角可静音或重播。 | [music.html](music.html) |
| [下载静音版](https://github.com/TESLA-YU/starlit-christmas/raw/refs/heads/main/index.html) | 不包含音轨，打开即播放。开启「减少动态效果」时先显示静态画面。 | [index.html](index.html) |

点击画面放烟花，按住滑动洒下星光。点击右上角的回放图标或按 **R** 重新播放。约 21 秒后，画面保留飘雪和闪烁的圣诞树。聊天工具中的文件预览若限制脚本，可使用上方在线链接或在系统浏览器中打开文件。

## 修改贺卡

用文本编辑器打开对应文件。在 `<header>` 中修改 `<h1>` 的英文标题和 `<p>` 的祝福语。保存为 UTF-8 后在浏览器刷新查看。

| 想调整的部分 | 在源码中查找 |
| --- | --- |
| 祝福背后的滚动代码、透明度和虚化程度 | `codeReflections` |
| 树枝、灯串、树顶星星 | `fir` |
| 烟花出场时间、颜色和位置 | `cues`、`fireworksAt` |
| 湖面光圈和波幅 | `waves` |
| 爱心轮廓和光束 | `heartPath`、`hearts` |
| 横竖屏构图及像素预算 | `init`、`fit` |

横屏画布最高 2560 × 1440，竖屏最高 1080 × 1920，实际尺寸根据窗口比例调整。桌面优先使用 WebGL 2，触控设备和不支持 WebGL 2 的浏览器使用 Canvas 2D。

## 许可

项目代码采用 [MIT](LICENSE) 许可，© 2026 TESLA-YU。音乐版嵌入的音频不在 MIT 许可范围内，相关权利归原权利人所有。需要纯代码时请使用静音版。
