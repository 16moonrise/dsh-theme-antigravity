# dsh-theme-antigravity

**Antigravity Dark** 独立深色皮肤插件，专为 **DeepSeek Harness Desktop** 打造。零侵入源码、零外部依赖，支持 `dsh plugin add` 直接安装，卸载即刻恢复原版外观。

> An independent **Antigravity Dark** theme plugin for DeepSeek Harness Desktop — zero source modification, zero runtime dependencies, instant toggle and removal.

## 效果预览 / Preview

![Antigravity Dark Preview 1](./assets/preview-1.png)

![Antigravity Dark Preview 2](./assets/preview-2.png)

## 视觉特性 / Highlights

- **像素级吸色对齐**：采用 Antigravity 原生深靛紫炭色板（主画布 `#1b1b27`、侧栏 `#161621`、输入框 `#252532`）。
- **招牌双层玻璃环输入框**：还原 `20px` 饱满圆角 + 双层嵌套玻璃描边 + 柔蓝激活发送圆钮（`#8ab4f8` + 深色箭头）。
- **修长液态玻璃用户气泡**：覆写 `corner-shape: round` 与 `24px` 胶囊圆角、顶部微光反光边及柔冷薰衣草灰蓝字（`#b8c2df`）。
- **克制护眼排版**：低眩光冷银灰正文（`#a8b0ca`）、通透冷灰蓝行内代码、圆角暗色代码块与毛玻璃弹出菜单。

## 安装方式 / Installation

### 方式一：通过 DSH 插件命令安装（推荐）

```bash
dsh plugin add github:16moonrise/dsh-theme-antigravity
```

或在 DSH Desktop 的 **插件市场** 中通过 GitHub 仓库地址安装。

### 方式二：本地桌面 Profile 链接安装

1. 将本仓库链接或复制到桌面 Profile 的 `node_modules/dsh-theme-antigravity`（Windows 默认位于 `%USERPROFILE%\.dsh\profiles\desktop\node_modules\dsh-theme-antigravity`）。
2. 在 `%USERPROFILE%\.dsh\profiles\desktop\package.json` 中添加依赖与 bundle：
   ```json
   "dependencies": {
     "dsh-theme-antigravity": "link:/path/to/dsh-theme-antigravity"
   },
   "dsh": {
     "profile": {
       "bundles": [
         "dsh-theme-antigravity"
       ]
     }
   }
   ```
3. 确认 DSH 外观设置为 **深色（Dark）**，重启 DSH Desktop（或按 `Ctrl + R` 刷新）即可生效。

## 卸载 / Uninstall

```bash
dsh plugin remove dsh-theme-antigravity
```

或在插件管理中禁用/移除并刷新界面，即刻 100% 恢复原版外观。

## License

MIT
