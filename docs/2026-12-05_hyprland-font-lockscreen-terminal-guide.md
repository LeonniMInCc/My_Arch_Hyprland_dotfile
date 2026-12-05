# Arch / CachyOS Hyprland 美化与配置操作手册

- **操作时间**：2026-12-04 23:34 ~ 2026-12-05 12:42 (UTC+8)
- **文档更新时间**：2026-12-05 12:42 (UTC+8)
- **系统环境**：
  - OS：CachyOS Linux (Arch-based, Kernel `7.3.0-4-cachyos`)
  - WM / Shell：Hyprland `0.56.2-4` (Wayland, Lua 配置) + Noctalia `5.4.0-1.1`
  - Shell / Terminal：Fish `4.9.3` + Starship `1.27.0` + Kitty（默认）+ Alacritty + `eza 0.23.5` + `tmux`
- **参考项目**：
  - 锁屏方案：[shine-muscatt/dotfiles](https://github.com/shine-muscatt/dotfiles)
  - 字体：[qwerasd205/AnnotationMono](https://github.com/qwerasd205/AnnotationMono/releases/tag/v0.4) (`v0.4`)
  - 终端配色：[catppuccin/fish](https://github.com/catppuccin/fish)
  - 提示符预设：[Starship Catppuccin Powerline](https://starship.rs/presets/catppuccin-powerline)

---

## 一、变更文件总览

| 模块 | 文件路径 | 说明 |
| --- | --- | --- |
| 系统字体 | `~/.local/share/fonts/AnnotationMono/AnnotationMono-VF.ttf` | 安装 Annotation Mono v0.4 可变字体 |
| 系统字体 | `~/.config/fontconfig/fonts.conf` | 强绑定 `sans-serif`/`serif`/`monospace`/`system-ui` 为 Annotation Mono，配置中日文/Nerd Font/Emoji 回退 |
| 系统字体 | `~/.config/gtk-3.0/settings.ini`、`~/.config/gtk-4.0/settings.ini`、`~/.config/xsettingsd/xsettingsd.conf` | GTK3/GTK4/XSettings 字体设为 `Annotation Mono 11`（并同步 `gsettings`） |
| 系统字体 | `~/.config/qt5ct/qt5ct.conf`、`~/.config/qt6ct/qt6ct.conf`、`~/.config/kdeglobals` | Qt5/Qt6 与 KDE 字体设为 `Annotation Mono` |
| 系统字体 | `~/.config/noctalia/config.toml` | `[shell]` 下新增 `font_family = "Annotation Mono"` |
| 锁屏方案 | `~/Pictures/wallpapers/bgs/*.png` | 复制 `shine-muscatt/dotfiles` 的 Bocchi 壁纸（含 `bocchi-new.png`） |
| 锁屏方案 | `~/.config/hypr/scripts/hyprlock-sync.py`（仓库备份：`configs/hypr/scripts/hyprlock-sync.py`） | 自动读取 Noctalia 当前桌面壁纸并调用 `noctalia theme` 提取协调色板写入 `~/.cache/hyprlock/colors.conf` |
| 锁屏方案 | `~/.config/hypr/hyprlock.conf`（仓库备份：`configs/hypr/hyprlock.conf`） | 沿用 `shine-muscatt/dotfiles` 布局，动态加载桌面壁纸与提取的时钟/欢迎语/输入框色板（附柔和阴影） |
| 锁屏方案 | `~/.config/hypr/config/binds.lua` | 将 `Super + L` 快捷键改绑为 `~/.config/hypr/scripts/hyprlock-sync.py --lock` |
| 终端美化 | `~/.config/fish/themes/catppuccin-*.theme` | 安装 `catppuccin/fish` 主题文件 |
| 终端美化 | `~/.config/fish/config.fish` | 启用 `catppuccin-mocha --color-theme=dark`、Starship 初始化、6 只 Catppuccin 小幽灵欢迎语与 `EZA_CONFIG_DIR` |
| 终端美化 | `~/.config/starship.toml`（仓库备份：`configs/starship.toml`） | Starship **Catppuccin Powerline** 分段色块提示符（OS/用户 → 路径 → Git → 语言版本 → Conda → 时间 → 命令耗时） |
| 终端美化 | `~/.config/fish/functions/fish_title.fish` | 设置终端底部标签显示当前短路径（如 `1: ~/g/C/fish`） |
| 终端美化 | `~/.config/eza/theme.yml` | 配置 `eza`（`ls`）Catppuccin Mocha 配色 |
| 终端美化 | `~/.config/kitty/kitty.conf`、`themes/catppuccin-mocha.conf`、`themes/catppuccin-diagonal.png` | 配置 Kitty Catppuccin Mocha 配色、底部斜切标签栏、Annotation Mono 四字重与四段斜切拼色背景图 |
| 终端美化 | `~/.config/alacritty/alacritty.toml`、`themes/catppuccin-mocha.toml` | 同步 Alacritty 为 Catppuccin Mocha 配色与 `Annotation Mono` 字体 |
| 终端美化 | `~/.tmux.conf` | 开启 24-bit Truecolor 并配置 Catppuccin Mocha 底部斜切状态栏 |

---

## 二、全局系统字体切换为 Annotation Mono v0.4

### 1. 下载并安装字体
从 [AnnotationMono v0.4 Release](https://github.com/qwerasd205/AnnotationMono/releases/tag/v0.4) 下载 `AnnotationMono_v0.4.zip`，提取推荐的可变字体 `AnnotationMono-VF.ttf`（自带 `Regular`、`Bold`、`Regular Italic`、`Bold Italic` 等全部命名实例，避免静态 TTF 中 `Italic` 与 `Upright Italic` 同 `slant=100` 冲突）：

```bash
curl -fL -o /tmp/AnnotationMono_v0.4.zip \
  https://github.com/qwerasd205/AnnotationMono/releases/download/v0.4/AnnotationMono_v0.4.zip
unzip -q -o /tmp/AnnotationMono_v0.4.zip -d /tmp/AnnotationMono_v0.4
mkdir -p ~/.local/share/fonts/AnnotationMono
cp /tmp/AnnotationMono_v0.4/dist/variable/AnnotationMono-VF.ttf ~/.local/share/fonts/AnnotationMono/
fc-cache -fv ~/.local/share/fonts/AnnotationMono
```

### 2. 配置 Fontconfig（兼容 `zh_CN` 区域设置）
> **踩坑记录**：在 `LANG=zh_CN.UTF-8` 环境下，使用普通 `<alias><prefer>`（弱绑定）会被 Fontconfig 自动优先匹配支持中文的 `Noto Sans CJK`，导致 `fc-match sans-serif` 依然返回 `Noto Sans CJK`。
> **解决方法**：改用 `<match target="pattern">` 配合 `mode="prepend" binding="strong"`，将 `Annotation Mono` 强绑定为首选项，并将 `Noto Sans CJK SC`、`Noto Sans CJK JP`、`CaskaydiaCove Nerd Font Mono`、`Noto Color Emoji` 作为回退链。

核心配置写入 `~/.config/fontconfig/fonts.conf`，分别覆盖 `sans-serif`、`serif`、`monospace` 与 `system-ui`。

### 3. 同步桌面工具集字体
- **GNOME / GTK**：
  ```bash
  gsettings set org.gnome.desktop.interface font-name 'Annotation Mono 11'
  gsettings set org.gnome.desktop.interface document-font-name 'Annotation Mono 11'
  gsettings set org.gnome.desktop.interface monospace-font-name 'Annotation Mono 11'
  ```
  同时在 `~/.config/gtk-3.0/settings.ini`、`~/.config/gtk-4.0/settings.ini` 写入 `gtk-font-name=Annotation Mono 11`，在 `~/.config/xsettingsd/xsettingsd.conf` 写入 `Gtk/FontName "Annotation Mono 11"`。
- **Qt5 / Qt6 / KDE**：在 `~/.config/qt5ct/qt5ct.conf`、`~/.config/qt6ct/qt6ct.conf` 添加 `[Fonts]`，并在 `~/.config/kdeglobals` 的 `[General]` 中写入 `font` / `fixed` / `menuFont` / `smallestReadableFont` / `toolBarFont`。
- **Noctalia**：在 `~/.config/noctalia/config.toml` 的 `[shell]` 下添加 `font_family = "Annotation Mono"`，并通过 `noctalia config validate ~/.config/noctalia/config.toml` 校验。

---

## 三、应用 `shine-muscatt/dotfiles` 锁屏方案（`hyprlock`）

### 1. 解决依赖冲突并安装 `hyprlock`
> **踩坑记录**：当前 `/etc/pacman.conf` 中设置了 `IgnorePkg = hyprland`（锁定 `hyprland 0.56.2-4`，依赖 `libhyprgraphics.so=4-64`）。直接运行 `pacman -S hyprlock` 会拉取 `hyprlock 0.9.7-2.1` 与 `hyprgraphics 0.6.0-1.1`（`so=5`），从而破坏 `hyprland` 和 `hyprtoolkit` 的依赖。
> **解决方法**：从 Arch Linux 官方归档下载与当前系统 `libhyprgraphics.so=4-64`、`libhyprlang.so=2-64`、`libhyprutils.so=13-64` 完全匹配且带官方有效签名的 `hyprlock 0.9.7-1` 进行安装：

```bash
curl -fL -o /tmp/hyprlock-0.9.7-1-x86_64.pkg.tar.zst \
  https://archive.archlinux.org/packages/h/hyprlock/hyprlock-0.9.7-1-x86_64.pkg.tar.zst
curl -fL -o /tmp/hyprlock-0.9.7-1-x86_64.pkg.tar.zst.sig \
  https://archive.archlinux.org/packages/h/hyprlock/hyprlock-0.9.7-1-x86_64.pkg.tar.zst.sig
sudo pacman -U --noconfirm /tmp/hyprlock-0.9.7-1-x86_64.pkg.tar.zst
```

### 2. 部署动态壁纸与配色同步脚本及 `hyprlock.conf`
1. 创建 `~/.config/hypr/scripts/hyprlock-sync.py`（已备份至 [configs/hypr/scripts/hyprlock-sync.py](../configs/hypr/scripts/hyprlock-sync.py)）：
   - 读取 `~/.local/state/noctalia/settings.toml` 中当前生效的桌面壁纸（例如 `landscape2.jpg`），在 `~/.cache/hyprlock/current-wallpaper.<ext>` 创建无空格软链接（防止路径空格导致解析异常，同时保留原始后缀名）。
   - 调用 `noctalia theme <壁纸> --dark --scheme vibrant` 提取与壁纸协调的 Material You 色板，写入 `~/.cache/hyprlock/colors.conf`（含 `$wallpaper`、`$bg_fallback`、`$input_inner`/`$input_outer`/`$input_font`/`$input_check`/`$input_fail`、`$clock_color`、`$user_color`、`$hint_color`、`$title_1`~`$title_3`、`$shadow_color`）。
   - 在 `~/.cache/hyprlock/state.json` 缓存壁纸路径与修改时间：未换壁纸时直接秒开，切换新壁纸后下次锁屏自动同步新背景与新色调。
2. 创建 `~/.config/hypr/hyprlock.conf`（已备份至 [configs/hypr/hyprlock.conf](../configs/hypr/hyprlock.conf)）：
   - 通过 `source = $HOME/.cache/hyprlock/colors.conf` 动态加载壁纸与色板。
   - 保留 `shine-muscatt/dotfiles` 的经典布局（模糊背景、顶部 `ぼっち・ざ・ろっく！`、居中大号时钟与 `Hi there, $USER`、底部密码输入框与 `Type to unlock!`），所有文本统一为 `Annotation Mono` 并补充 `shadow_passes = 2` 柔和阴影，确保浅色/深色壁纸下均清晰易读。
   - 原仓库的 Bocchi 壁纸也保留在 `~/Pictures/wallpapers/bgs/` 作为回退壁纸。

### 3. 修改 Hyprland 锁屏快捷键
在 `~/.config/hypr/config/binds.lua` 中将 `Super + L` 绑定为：

```lua
-- Lockscreen (hyprlock synced with active Noctalia wallpaper & palette)
hl.bind(mainMod .. " + L",          hl.dsp.exec_cmd(os.getenv("HOME") .. "/.config/hypr/scripts/hyprlock-sync.py --lock"))
```

执行 `chmod +x ~/.config/hypr/scripts/hyprlock-sync.py`、`~/.config/hypr/scripts/hyprlock-sync.py --force` 及 `hyprctl reload`、`hyprctl configerrors` 确认无报错。

---

## 四、终端美化（`catppuccin/fish` + Annotation Mono v0.4）

### 1. Fish Shell 主题、Starship Catppuccin Powerline 提示符与启动画面
1. 安装 Starship（独立 Rust 二进制，仅依赖 `glibc` / `libgcc`，与锁定的 Hyprland 无冲突）：
   ```bash
   sudo pacman -S --needed starship
   ```
2. 生成官方 **Catppuccin Powerline** 预设至 `~/.config/starship.toml`（完整配置已同步至仓库 [configs/starship.toml](../configs/starship.toml)）：
   ```bash
   starship preset catppuccin-powerline -o ~/.config/starship.toml
   ```
   并做了两项针对性优化：
   - `[directory.substitutions]` 补充中文目录图标映射：`文档` → `󰈙 `、`下载` → ` `、`音乐` → `󰝚 `、`图片` → ` `、`项目` → `󰲋 `。
   - `[cmd_duration]` 调整为 `format = "[ in $duration ](fg:subtext1)"`，去除冗余背景色块，与官方截图保持一致（长命令结束时在胶囊右侧显示 ` in 5s264ms ❯`）。
3. 复制 `catppuccin/fish` 仓库中 `themes/*.theme` 至 `~/.config/fish/themes/`。
4. 更新 `~/.config/fish/config.fish`：
   - 移除原先手动覆盖的 ANSI `fish_color_*` 变量，启用 `fish_config theme choose catppuccin-mocha --color-theme=dark`。
   - 在交互模式下调用 `starship init fish | source` 接管提示符（自动覆盖系统预装的 `fish-pure-prompt`，并移除旧的 `~/.config/fish/functions/fish_prompt.fish`）。
   - 重写 `fish_greeting`（位于 `source /usr/share/cachyos-fish-config/cachyos-config.fish` 之后），将默认 `fastfetch` 替换为 6 只 Catppuccin 配色小幽灵 `󰊠`。
   - 导出 `EZA_CONFIG_DIR="$HOME/.config/eza"`。
5. 保留 `~/.config/fish/functions/fish_title.fish` 输出 `prompt_pwd`，使终端底部标签栏显示短路径（如 `1: ~/g/C/fish`）。
6. **Kitty 图标区间补全**：CachyOS 在 Starship 中对应的 OS 图标为 ``（`U+F385`），已将 `kitty.conf` 的 `symbol_map` 从 `U+F300-U+F381` 扩展至 `U+F300-U+F3FF`，确保 `CaskaydiaCove Nerd Font Mono` 完整渲染 OS 图标、Powerline 胶囊首尾圆角（``/``）与彩色箭头（``）。

### 2. `eza`（`ls`）Catppuccin Mocha 配色
新建 `~/.config/eza/theme.yml`，配置目录（蓝 `#89b4fa`）、权限（黄/红/绿）、文件大小（绿/橙/红）、用户名（黄）、时间（蓝）及文档下划线高亮，使 `ls -la` 视觉效果贴合 `catppuccin/fish` 预览图。

### 3. Kitty 终端配置与四段斜切拼色背景
1. **配色与底部斜切标签栏**：
   - 创建 `~/.config/kitty/themes/catppuccin-mocha.conf`，设置 Catppuccin Mocha 完整色板及底部粉色高亮标签（`active_tab_background #f5c2e7`）。
   - 在 `~/.config/kitty/kitty.conf` 中配置 `tab_bar_edge bottom`、`tab_bar_min_tabs 1`（单标签也常驻显示）、`tab_bar_style powerline`、`tab_powerline_style slanted`、`tab_title_template " {index}: {title} "` 与实心块状光标 `cursor_shape block`。
2. **解决可变字体粗体/斜体识别问题**：
   > **踩坑记录**：`kitty --debug-font-fallback` 检测显示，`bold_font auto` 会把 `AnnotationMono-VF.ttf` 的粗体错误回退为 `AnnotationMono-Regular`。
   > **解决方法**：在 `kitty.conf` 中显式指定四种命名样式，并通过 `symbol_map` 将 Nerd Font 图标区映射至 `CaskaydiaCove Nerd Font Mono`：
   ```conf
   font_family      family="Annotation Mono" style="Regular"
   bold_font        family="Annotation Mono" style="Bold"
   italic_font      family="Annotation Mono" style="Regular Italic"
   bold_italic_font family="Annotation Mono" style="Bold Italic"
   ```
3. **实现预览图同款四段斜切拼色背景**：
   - `catppuccin/fish` 仓库中的 `assets/preview.webp` 实为 4 套风味截图（Latte / Frappé / Macchiato / Mocha）斜切拼接的宣传图，Fish 本身并不支持分色背景。
   - 为兼顾斜切拼色美感与全屏浅色文字可读性，使用 Python 生成 2560×1440 抗锯齿 PNG `~/.config/kitty/themes/catppuccin-diagonal.png`，按预览图同角度拼接四档 Catppuccin 深色：`#45475a` (Mocha Surface1) → `#303446` (Frappé Base) → `#24273a` (Macchiato Base) → `#1e1e2e` (Mocha Base)。
   - 在 `kitty.conf` 中启用：
     ```conf
     background_opacity 1.0
     background_image /home/dynamit/.config/kitty/themes/catppuccin-diagonal.png
     background_image_layout scaled
     background_tint 0.0
     ```
   - 执行 `pkill -USR1 kitty` 热重载生效。

### 4. Alacritty 与 `tmux` 同步美化
- **Alacritty**：新增 `~/.config/alacritty/themes/catppuccin-mocha.toml`，修改 `~/.config/alacritty/alacritty.toml` 导入该主题、移除会覆盖主题的旧内联 Nord `[colors.*]` 块，并将 `[font]` 改为 `Annotation Mono`。
- **`tmux`**：更新 `~/.tmux.conf` 开启 `tmux-256color` 与 `RGB` Truecolor 穿透，配置同款 Catppuccin Mocha 底部斜切状态栏并执行 `tmux source-file ~/.tmux.conf`。

---

## 五、验证结果

| 验证项 | 验证命令 | 结果 |
| --- | --- | --- |
| Hyprlock 版本与动态库 | `hyprlock --version` / `ldd /usr/bin/hyprlock` | `v0.9.7`，正确链接 `libhyprgraphics.so.4`、`libhyprlang.so.2`、`libhyprutils.so.13`，`/etc/pam.d/hyprlock` 就绪 |
| Hyprland 配置重载 | `hyprctl reload` / `hyprctl configerrors` | 返回 `ok`，0 错误 |
| 系统字体匹配 | `fc-match sans-serif` / `serif` / `monospace` | 均优先匹配 `Annotation Mono`，回退至 `Noto Sans CJK SC` → `CaskaydiaCove Nerd Font Mono` → `Noto Color Emoji` |
| Noctalia 配置校验 | `noctalia config validate ~/.config/noctalia/config.toml` | `✓ Config is valid` |
| Kitty 字体与背景图 | `kitty --debug-font-fallback -e true` / `kitty +runpy ...` | 4 种字重、`CaskaydiaCoveNFM` 图标映射及 `catppuccin-diagonal.png` 全部正常加载 |
| Fish 主题与 Starship 提示符 | `TERM=xterm-kitty fish -i -c 'fish_prompt'` / `starship explain` | `fish_prompt` 由 Starship 接管，输出 ` dynamit ~   12:20  ❯`，长命令附带 ` in 5s264ms`，主题为 `catppuccin-mocha`，小幽灵与 `eza` 配色生效 |

---

## 六、系统影响说明与回滚 / 调优指南

1. **后续系统更新（`pacman -Syu`）注意事项**：
   - 在 `/etc/pacman.conf` 仍保留 `IgnorePkg = hyprland` 期间，执行整机升级时可能因 `hyprlock` 试图升级到依赖 `libhyprgraphics.so=5` 的新版本而报依赖冲突。
   - **建议**：继续锁定 Hyprland 期间可将 `IgnorePkg` 改为 `IgnorePkg = hyprland hyprlock`；等准备升级 Hyprland 生态时一并解除忽略即可。
2. **双锁屏差异**：
   - `Super + L` 已切换为 `hyprlock`；Noctalia 会话菜单按钮及休眠前自动锁屏仍使用 Noctalia 自带锁屏，互不冲突。
3. **如不习惯浏览器/桌面使用等宽字体**：
   - 编辑 `~/.config/fontconfig/fonts.conf`，仅保留 `monospace` 块，删除 `sans-serif`/`serif`/`system-ui` 块，并还原 `gsettings` 的 `font-name` / `document-font-name` 即可只让终端保持 Annotation Mono。
4. **终端快速切换与恢复**：
   - **切换 Fish 风味**：修改 `~/.config/fish/config.fish` 中的 `catppuccin-mocha` 为 `catppuccin-frappe`、`catppuccin-macchiato`，或 `--color-theme=light`（Latte）。
   - **取消斜切拼色背景**：注释 `~/.config/kitty/kitty.conf` 中的 `background_image` 行后按 `Ctrl+Shift+F5` 或执行 `pkill -USR1 kitty`。
   - **恢复 Noctalia 动态壁纸配色**：在 `kitty.conf` 中取消注释 `include themes/noctalia.conf` 并注释 `include themes/catppuccin-mocha.conf`。
   - **恢复原 `Pure` 提示符**：注释 `~/.config/fish/config.fish` 中的 `starship init fish | source` 后新开终端或执行 `exec fish`。
