# Cursor 阅读型字体与主题配置

## 结论

当前 Cursor 主要用于看文档、看代码和看报告，不再以长时间手写代码为主。推荐使用 `GitHub Light Default` 作为基础主题，再把编辑区、侧边栏和面板背景调成略灰的纸面白，降低亮度，同时保留 GitHub 主题的清晰度。

字体相关设置以小字号、高终端可读性为目标：编辑器字号 `12`，终端字号 `13`，终端使用 `JetBrains Mono` 优先并保留系统等宽字体回退。

## 适用场景

适用于：

- macOS 上的 Cursor。
- 主要阅读 Markdown、代码、报告，而不是高强度手写代码。
- 希望中英文显示都清楚，主题不要像纯白 GitHub Light 那样刺眼。

不适用于：

- 需要超大字号演示或投屏。
- 长时间夜间暗光环境，这种场景更适合单独准备暗色主题配置。

## 推荐配置

在 Cursor 中打开 `settings.json`：

1. `Cmd + Shift + P`
2. 输入 `Preferences: Open User Settings (JSON)`
3. 合并以下配置。

```json
{
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "editor.fontSize": 12,
  "editor.minimap.sectionHeaderFontSize": 12,
  "workbench.colorTheme": "GitHub Light Default",
  "workbench.colorCustomizations": {
    "editor.background": "#F6F6F3",
    "sideBar.background": "#F2F2EF",
    "panel.background": "#F3F3F0"
  },
  "terminal.integrated.fontSize": 13,
  "terminal.integrated.fontFamily": "JetBrains Mono, SF Mono, Menlo, Monaco, 'Courier New', monospace",
  "terminal.integrated.lineHeight": 1.1,
  "terminal.integrated.letterSpacing": 0.5,
  "terminal.integrated.minimumContrastRatio": 4.5,
  "terminal.integrated.cursorBlinking": true,
  "terminal.integrated.cursorStyle": "line",
  "terminal.integrated.smoothScrolling": true,
  "terminal.integrated.scrollback": 10000,
  "markdown-preview-enhanced.liveUpdate": true
}
```

## 字体设置要点

- `editor.fontSize: 12`：适合高信息密度阅读，能在一个屏幕里看更多代码和 Markdown。
- `editor.minimap.sectionHeaderFontSize: 12`：让 minimap section header 和编辑器字号一致，视觉不跳。
- `terminal.integrated.fontSize: 13`：终端比编辑器略大一点，方便看命令输出。
- `terminal.integrated.fontFamily`：优先使用 `JetBrains Mono`，没有时回退到 `SF Mono`、`Menlo`、`Monaco` 和系统 monospace。
- `terminal.integrated.lineHeight: 1.1`：终端保持紧凑。
- `terminal.integrated.letterSpacing: 0.5`：略微增加字距，降低小字号下的拥挤感。
- `terminal.integrated.minimumContrastRatio: 4.5`：保证终端文字对比度，不被浅色背景吃掉。

## 主题亮度设置要点

GitHub Light Default 的默认纯白背景偏亮。只改三处就能显著柔和：

```json
{
  "workbench.colorCustomizations": {
    "editor.background": "#F6F6F3",
    "sideBar.background": "#F2F2EF",
    "panel.background": "#F3F3F0"
  }
}
```

可选微调：

- 觉得仍然太亮：把 `editor.background` 改为 `#F3F3EF` 或 `#F0F0EC`。
- 觉得偏灰：把 `editor.background` 改为 `#FAFAF7`。
- 当前推荐值：`#F6F6F3`，接近纸面白，比纯白舒服。

## 细节和原因

这套配置的目标不是做一个“最好看的代码主题”，而是做一个长时间阅读舒服的 Cursor 环境。核心取舍：

- 保留 GitHub 主题的语法高亮和 Markdown 熟悉感。
- 用轻微灰白背景降低亮度。
- 编辑器字体保持小而清晰。
- 终端字体略大，并提高对比度，避免命令输出难读。

## 来源

- 个人实践，macOS + Cursor，2026-05-08。
- 配置来自本人最终 Cursor `settings.json` 中的字体、终端和主题亮度设置。

## 相关笔记

- 暂无。
