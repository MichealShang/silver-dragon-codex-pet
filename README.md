# 银发小龙 · Codex 桌宠

一只爱坐着打盹的银发小龙，身边总跟着一小朵云。见到你，她会歪着头眯眼笑，在脸颊旁轻轻摆动小手。忙起来时，她会摊开膝上的小本子，低头写上几笔。

<p align="center">
  <img src="preview/idle.gif" width="192" alt="银发小龙坐着打盹，小云团在身边漂浮">
  <img src="preview/waving.gif" width="192" alt="银发小龙坐着歪头眯眼笑，手腕在脸颊旁轻轻摆动">
  <img src="preview/writing.gif" width="192" alt="一手扶着本子，一手握笔，写到行末时提笔眨眼">
</p>

<p align="center">
  <strong><a href="https://github.com/MichealShang/silver-dragon-codex-pet/raw/refs/heads/main/silver-dragon.zip">下载银发小龙桌宠包</a></strong> · 2.4 MB · <a href="preview/actions.gif">查看九组动作</a>
</p>

## 安装

1. 下载并解压 [silver-dragon.zip](https://github.com/MichealShang/silver-dragon-codex-pet/raw/refs/heads/main/silver-dragon.zip)，找到直接装有 `pet.json` 和 `spritesheet.webp` 的 `silver-dragon` 文件夹。
2. 将整个文件夹复制到下表对应的目录。若没有 `pets` 目录，先创建它。
3. 在 Codex 电脑客户端打开「设置 → 宠物」，刷新列表并选择「银发小龙」。如果浮窗未显示，在输入框输入 `/pet`。

| 系统 | 宠物目录 |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\pets\` |
| macOS | `~/.codex/pets/` |

如果设置过 `CODEX_HOME`，请改用它下面的 `pets` 目录。升级前请备份本地改动，解压后避免出现两层同名文件夹。

## 动作

<p align="center">
  <img src="preview/running.gif" width="480" alt="向左和向右跑步时，两臂随步伐前后交替摆动">
</p>

桌面版共有 9 组动作、57 帧。两边的跑步分别绘制，靠近镜头的手臂会从胸前摆到腰后，发饰始终在画面右侧。

<p align="center">
  <img src="preview/actions.gif" width="560" alt="打盹、招手、跳跃、向左跑、写字、向右跑、等回应、检查和沮丧">
</p>

## 文件

- [silver-dragon/](silver-dragon/) 内的两个文件与下载包内容相同，图集为 1536 × 1872 像素，每帧 192 × 208 像素。
- [preview/](preview/) 存放动画预览，可单独查看[歪头招手](preview/waving.gif)、[低头写字](preview/writing.gif)、[左右跑步](preview/running.gif)和[环顾](preview/look.gif)。
- [extended/](extended/) 提供带 16 个视线方向的扩展图集和布局说明。桌面安装只需上方的 ZIP 包。

如需移除，先切换到其他宠物，再移走 `pets` 目录下的 `silver-dragon` 文件夹并刷新列表。
