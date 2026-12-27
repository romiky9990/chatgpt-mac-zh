---
name: chatgpt-mac-zh
description: 把 macOS 上的官方 ChatGPT 桌面客户端（/Applications/ChatGPT.app）切换为简体中文。适用于用户说“ChatGPT 界面是英文/要汉化/更新后又变英文/要恢复原版”的情况。基于 wangweivip0-blip/-chatgpt-mac-zh-patch（离线自动识别版）。
---

# ChatGPT macOS 桌面端汉化

原理：打开 ChatGPT 内置的简体中文资源加载开关（改 `webview.asar` 的一个 JS 模块里的 `enable_i18n` 开关），同步更新 ASAR 完整性和 Electron 框架摘要，再 `codesign` 本地重签。全程离线。

## 准备工作

1. 把 `scripts/chatgpt-mac-zh-patch.zip` 解压到一个固定文件夹（如 `~/Documents/ChatGPT汉化包/`），整个目录不要拆散——备份和 `latest-backup.txt` 都在里面。
2. 确认终端有 **App 管理** 权限：系统设置 → 隐私与安全性 → App 管理 → 加入 终端.app（或 iTerm），并打开 完全磁盘访问权限；改完要 ⌘Q 退出终端重开。否则写入时会报 `Operation not permitted`。
3. 按 ⌘Q 完全退出 ChatGPT（程序坞里不能还有）。

## 步骤

1. 只读检查（不改任何文件）：
   ```zsh
   cd ~/Documents/ChatGPT汉化包 && /bin/zsh "1-检查是否支持.command"
   ```
   看输出：`已识别中文资源与语言加载开关`、`框架摘要校验通过` 才继续；若报「未找到唯一受支持的语言开关」说明该版本还没适配，停止，不要硬改。
2. 原位修复（不要手动加 sudo，脚本自己会请求管理员密码）：
   ```zsh
   cd ~/Documents/ChatGPT汉化包 && /bin/zsh "2-自动查找并原位修复.command"
   ```
   成功标志：`原位修复完成。直接打开原来的应用即可。`
3. 打开 ChatGPT 检查界面是否变为中文；首次可能稍慢或弹钥匙串/通知权限，允许即可。

## 恢复

- `3-恢复原应用.command`：用工具目录里的完整备份恢复 ChatGPT.app（先 ⌘Q 退出 ChatGPT）。
- `4-恢复原语言设置.command`：只恢复 `~/.codex/config.toml` 的语言项。
- 或重装官方包覆盖。

## 已知情况（2026-12-27 实测）

- 实测成功版本：ChatGPT `26.1218.51550 / 48034`（`webview.asar`，语言开关模块 `webview/assets/async/509236.9d5822ab29.js`，简体中文注册表 `async/953835.37b8cf3858.js`）。
- ChatGPT 自动更新后补丁会被覆盖，重新执行「检查 → 修复」即可。
- 本地重签可能影响钥匙串、通知、自动更新。详见 README.md。
