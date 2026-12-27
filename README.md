# ChatGPT macOS 桌面端汉化笔记

> 记录时间：2026-12-27　适用：macOS 官方 ChatGPT 桌面客户端（`/Applications/ChatGPT.app`，Bundle ID `com.openai.codex`）
> 已实测版本：**26.1218.51550 / 48034**（⚠️ 仅此版本实测；ChatGPT 自动更新后会覆盖补丁，需重跑）

## 一、汉化包来源

- GitHub 仓库：<https://github.com/wangweivip0-blip/-chatgpt-mac-zh-patch>
- 名称：ChatGPT macOS 离线中文工具 · 自动识别版（2026-12-02）
- 下载：仓库内 `ChatGPT-macOS-中文工具-自动识别版.zip`（解压后含 4 个 `.command` 脚本和 Perl 辅助脚本）
- 原理：不改翻译文本，只把 `webview.asar` 里 `enable_i18n` 语言加载开关打开（让客户端自带的简体中文资源生效），同步更新 ASAR 完整性摘要，再用 `codesign` 本地重签。全程离线。
- 性质：第三方非官方工具（整理自抖音「是王不是黄」的分享），会修改官方 App 并重签；可能影响钥匙串、通知和自动更新。可随时恢复。

## 二、安装步骤（本机实操记录）

1. 把 zip 解压到一个**固定文件夹**（例如 `~/Documents/ChatGPT汉化包/`），保留整个目录和里面的备份。
2. 按 **⌘Q 完全退出 ChatGPT**（没退干净会提示「请按 Command-Q 完全退出 Codex / ChatGPT 后再运行」）。
3. 运行 `1-检查是否支持.command`（只读检查，不改文件）。

   ```zsh
   cd ~/Documents/ChatGPT汉化包
   /bin/zsh "1-检查是否支持.command"
   ```

   检查通过时报告里会有：`已识别中文资源与语言加载开关`、`框架摘要校验通过`。
4. ⚠️ **先给终端开权限**（macOS 13+ 必需，sudo 也绕不过）：
   - 系统设置 → 隐私与安全性 → **App 管理** → 添加/打开你用的终端 App（终端.app / iTerm）
   - 系统设置 → 隐私与安全性 → **完全磁盘访问权限** → 打开同一个终端 App
   - **⌘Q 退出终端再重开**，权限才生效
   
   否则会在写入时报：`无法打开 ASAR：/Applications/ChatGPT.app/Contents/Resources/webview.asar：Operation not permitted`
5. 运行 `2-自动查找并原位修复.command`（**不要手动加 sudo**，脚本自己会要管理员密码；输入时终端不显示字符）：

   ```zsh
   cd ~/Documents/ChatGPT汉化包
   /bin/zsh "2-自动查找并原位修复.command"
   ```

   过程：完整备份 ChatGPT.app（约 2 GB，存在工具目录 `备份-时间戳.noindex/`，`latest-backup.txt` 记录最新一份）→ 改 `webview.asar` → 更新 ASAR 头和框架内嵌摘要 → `codesign --force --deep --sign -` → `codesign --verify --deep --strict`。
   看到 **「原位修复完成。直接打开原来的应用即可。」** 即成功，然后打开 ChatGPT。
6. 首次打开可能稍慢，或弹窗询问钥匙串/通知权限，允许即可。若仍是英文：⌘Q 再重开一次。

## 三、本次（26.1218.51550）实测输出

| 项目 | 结果 |
| --- | --- |
| 界面资源包 | `webview.asar` |
| 中文菜单 | 存在 |
| 简体中文注册表 | `webview/assets/async/953835.37b8cf3858.js`（扫描 9466 个 JS 资源） |
| 语言开关模块 | `webview/assets/async/509236.9d5822ab29.js`（原始开关 1 个，打补丁后标记 `!0/*offline-zh*/`） |
| 语言配置 | `~/.codex/config.toml` 的 `[desktop] localeOverride = "zh-CN"`（原本已是 zh-CN） |
| 框架摘要校验 | 通过 |
| 结果 | 原位修复完成，签名校验通过 |

## 四、恢复 / 回滚

- `3-恢复原应用.command`：用本工具目录的完整备份恢复 ChatGPT.app（恢复前建议 ⌘Q 退出 ChatGPT）。
- `4-恢复原语言设置.command`：只还原 `~/.codex/config.toml` 的语言项。
- 注意：备份和工具必须放在一起；`latest-backup.txt` 指向最新一份备份。旧包/旧版本做的备份要用对应旧包恢复。
- 也可以重装官方包（`brew reinstall --cask chatgpt` 或官网下载）覆盖回原版。

## 五、日常维护 & 常见问题

- **ChatGPT 更新后变回英文**：更新会替换应用资源、覆盖补丁。重新跑 `1-检查是否支持` → `2-自动查找并原位修复` 即可（每次会新做一份备份；旧备份确认新版本成功后可以删）。
- **检查报「未找到唯一受支持的语言开关」**：说明新版本改了代码结构，当前工具还不适配，等仓库作者更新，别硬改。
- **`Operation not permitted`**：App 管理 / 完全磁盘访问权限没给终端，或给完没重启终端。
- **`Permission denied`**：普通权限问题，检查安装目录归属；别手动 `sudo` 跑脚本。
- **中文乱码（如 `æ æ³æå¼`）**：sudo 子进程里 UTF-8 显示问题，不影响执行，看日志文件里的原文即可。
- 退到官方方案：如果设置里能直接选 简体中文，就优先用官方的（`设置 → General → Language`）。

## 六、脚本清单（zip 内）

| 文件 | 用途 |
| --- | --- |
| `1-检查是否支持.command` | 只读检查：版本、资源布局、中文资源、语言开关、补丁状态、签名 |
| `2-自动查找并原位修复.command` | 备份 → 打补丁 → 更新摘要 → 本地重签 |
| `3-恢复原应用.command` | 从备份恢复整个 ChatGPT.app |
| `4-恢复原语言设置.command` | 恢复语言配置 |
| `patch-asar.pl` / `language-layout` 等 Perl 文件 | 实际的 ASAR 解析、摘要计算与写入 |
| `SHA256SUMS.txt` | 包内文件校验和 |
