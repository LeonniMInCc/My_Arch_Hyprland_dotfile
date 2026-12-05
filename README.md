# Kitty + Fish 终端美化参考

适用于 Arch Linux / CachyOS + Hyprland。可以先试 **Maple Mono NF-CN + Starship Catppuccin Powerline + Fastfetch**。Kitty 管字体和窗口配色，Fish 主题管命令语法高亮，Starship 或 Tide 管提示符，Fastfetch 管启动画面。

## Fish 提示符和配色

| 方案 | 效果 | 链接 |
| --- | --- | --- |
| Starship Catppuccin Powerline | 柔和的分段色块，突出当前路径和 Git 状态。默认是 Mocha，可切换其他 Catppuccin 配色。 | [官方截图、TOML 与字体要求](https://starship.rs/presets/catppuccin-powerline) |
| Starship Tokyo Night | 深蓝紫配色。Tokyo Night Moon dotfiles 还提供 Fish、Starship 和 Fastfetch 配置，可参考三者怎么搭配。 | [官方预设截图与 TOML](https://starship.rs/presets/tokyo-night) · [dwuyn/dotfiles](https://github.com/dwuyn/dotfiles) |
| Tide | Fish 专用提示符。运行 `tide configure` 可交互预览布局并调整左右两侧的提示项。 | [GitHub 仓库与预览](https://github.com/IlanCosman/tide) |
| Hydro | Fish 专用的极简提示符，带异步 Git 状态。 | [GitHub 仓库与预览](https://github.com/jorgebucaran/hydro) |
| Catppuccin Fish | 为 Fish 的命令输入和语法高亮配色，可以和上述任一提示符搭配。 | [GitHub 仓库与配置](https://github.com/catppuccin/fish) |

## Kitty 启动画面

- Fastfetch 可以在 Kitty 中把本地图片放在系统信息旁边。 [图片与 Logo 配置](https://github.com/fastfetch-cli/fastfetch/wiki/Logo-options)

## 字体预览与下载

- **Programming Fonts** 可以输入自己的文字，用 **Compare** 并排对比字形、字号和背景。 [在线试字](https://www.programmingfonts.org/)
- **Nerd Fonts** 提供带终端图标的字体。为 Starship Powerline 挑字体时，可以先试 **JetBrainsMono Nerd Font Mono**（规整、易辨认）或 **IosevkaTerm Nerd Font Mono**（较窄、适合分屏）。 [字体目录与下载](https://www.nerdfonts.com/font-downloads)
- **Maple Mono NF-CN** 是圆角等宽字体，包含中文和 Nerd Font 图标。 [GitHub 项目](https://github.com/subframe7536/maple-font) · [在线试字](https://font.subf.dev/) · [版本下载](https://github.com/subframe7536/maple-font/releases)
- 安装候选字体后，在 Kitty 内运行 `kitten choose-fonts`，用同一字号比较中文路径、`0O 1lI` 和 Powerline 分隔符。 [Kitty 字体选择器](https://sw.kovidgoyal.net/kitty/kittens/choose-fonts/)

## 操作手册记录

- **2026-12-05**：[Arch / CachyOS Hyprland 美化与配置操作手册（Annotation Mono v0.4 + Hyprlock 动态壁纸同步 + Catppuccin Fish/Kitty + Starship Powerline）](./docs/2026-12-05_hyprland-font-lockscreen-terminal-guide.md) · [starship.toml](./configs/starship.toml) · [hyprlock.conf](./configs/hypr/hyprlock.conf) · [hyprlock-sync.py](./configs/hypr/scripts/hyprlock-sync.py)

