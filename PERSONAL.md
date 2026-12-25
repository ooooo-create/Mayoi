# Mayoi 个人分支变更

这里记录 `personal` 相对 [上游 main](https://github.com/sorrycc/Mayoi/tree/main) 仍在使用的补丁和定制。上游 PR 状态核对于 2026-12-25。

## Windows 修复

### 后台运行 herdr-core 时隐藏控制台

**临时补丁** · [上游 #344](https://github.com/sorrycc/Mayoi/pull/344) 仍开放，等待合并。

刷新 Sessions 或打开、关闭 SSH 终端标签时，后台启动的 `hc` 可能弹出控制台窗口。在 [hcterm.go](cmd/mayoi/hcterm.go) 的 `hcRun` 中调用 `remote.HideWindow(cmd)`，交互式 `hc attach` 保持原样。

上游提供等效修复后，在 Windows 上确认刷新和开关标签都不再闪窗，且交互终端正常，再移除此补丁。

### 识别 herdr-core 的程序路径和安装目录

**自行维护** · [上游 #307](https://github.com/sorrycc/Mayoi/pull/307) 已关闭，未合并。

Windows 上使用 Unix 执行权限位会漏掉有效程序。现在 `terminalBackendHcPath` 可指定带或不带 `.exe` 的程序路径，也可指定包含 `hc.exe` 或 `herdr-core.exe` 的目录。依次检查配置路径、`PATH`、`%LOCALAPPDATA%\Programs\herdr-core` 和 `~/.local/bin`，让已启动的 Mayoi 也能发现新安装的程序。

上游覆盖这些路径及查找顺序后，在 Windows 上验证[路径测试](cmd/mayoi/hcterm_windows_test.go)，确认自定义路径优先，且默认安装后无需重启即可使用，再移除此补丁。

## 维护约定

- 每次同步前检查上游是否已有等效实现。将仍需保留的提交 rebase 到最新上游 `main`，保持线性历史。
- 每项改动单独提交，同时更新本文件。区分临时补丁和长期定制，写明用途、保留原因和移除条件。
- 上游已经覆盖的改动，验证后连同对应记录一起移除。保留上游的 `CHANGELOG.md` 原样，不在这里记录会随 rebase 改变的提交哈希。
