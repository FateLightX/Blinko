# Blinko · macOS 26 Intel 构建

把上游 [blinkospace/blinko](https://github.com/blinkospace/blinko) 的最新 Release
编译成 **macOS 26 / Intel (x64)** 桌面安装包。

本仓库只保存 workflow。源码在运行时从上游远程仓库拉取，不做镜像、不改动。

## 逻辑

每天 22:00（UTC+8）先跑一个约 10 秒的 Linux 检查，**只有上游发了新 Release 才编译**。

1. 取上游最新的已发布 Release（按发布时间）
2. 由 tag 推出目标版本：`1.8.9` → `macos-x64-1.8.9`
3. 查本仓库是否已有 Release `macos-x64-1.8.9`
   - **有** → 跳过，不占用 macOS runner
   - **没有** → 检出该 tag，编译 Intel DMG，成功后发布同 tag 的 Release

Release tag 本身就是“已构建”的记录，没有额外标记、状态文件或变量。
**删掉某个 Release = 要求重建那个版本。**

## 使用

**自动执行**：每天北京时间 22:00。上游没新 Release 时只跑约 10 秒检查。

GitHub 的 cron 用 UTC，`0 14 * * *` 即 UTC+8 的 22:00。定时任务为尽力调度，
队列繁忙时会延后，且只在默认分支（`main`）生效。仓库连续 60 天无提交活动时
GitHub 会自动暂停定时任务。

**手动执行**：Actions → **Build macOS 26 Intel (x64)** → Run workflow。
无参数，始终自动识别上游最新 Release。

## 构建与提速

- `check` 在 `ubuntu-latest` 上运行，只有需要构建时才启动 `macos-26-intel`。
- 只安装 `x86_64-apple-darwin` 目标，只打 `dmg`，不做 universal 双架构、不重复构建前端。
- 使用 `Swatinem/rust-cache` 缓存 Rust 依赖与 `target`，`actions/cache` 缓存 Bun 包，
  第二次起明显加快；构建失败也会保存 Rust 缓存。
- 关闭 updater 产物签名（`createUpdaterArtifacts: false`），只产出 DMG。
- 仅当磁盘低于 15 GiB 时才清理 runner 上无关的 Android / 模拟器 / .NET 等缓存。
- 构建后校验 Mach-O 架构为 `x86_64`、版本号、DMG 挂载内容，并生成 SHA-256。

## 已知边界

- **未公证。** 未使用 Apple Developer ID 证书；首次打开如被 Gatekeeper 拦截，需执行
  `xattr -dr com.apple.quarantine "/Applications/Blinko.app"`。
- 产物是 x64：Intel Mac 原生运行，Apple Silicon 走 Rosetta 2。
- 两次运行之间上游连发多个 Release 时，只构建最新的一个，不补历史。
