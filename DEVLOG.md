# openidea 本地开发日志（DEVLOG）

个人开发分支 `local` 的开发记录，用于 Agent 会话上下文被压缩或丢失后快速恢复现场。

约定：

- 新记录追加在文件顶部（最新在前），不覆盖历史。
- 上游同步必须写明合并区间（`<old>..<new>`）与提交数。
- 只记录事实与结论，不搬运大段代码；文件用仓库相对路径。
- 每条至少覆盖：做了什么、上游新增了什么、冲突如何解决、经验教训、待办。
- **本文件对外可见**（随 `local` 推到个人 fork），写法遵守 `.qoder/rules/privacy-redaction.md`：不写绝对路径、具体应用名与可执行文件路径、进程标识/PID、硬件型号、精确 OS 构建号与账号信息；但错误码、状态位、时序与耗时照旧保留。

---

## 2026-12-16 · Compare/Diff 可编辑侧支持补全与 live 模板

- 范围：diff 查看器（含 Compare 工具窗口打开的单文件 diff、Show Diff、Compare Files 等）的可编辑侧（working copy / 可写文件侧）补齐编辑器原生编辑能力；只读 revision 侧不变。
- 机制：`EditorContribution` 新增 `diffEditExtensions(ctx)`（`diffEditSideExtensions` 聚合），仅对附着文档且可编辑的 diff 面板注入；`src/editor/lsp/index.ts` 提供 `completionExtension`、参数信息、自动导入/粘贴导入、JSX 属性值文档注释等；`src/features/templates/index.ts` 注册 `templateEditorExtension`，复用同一上下文启用 Tab 展开、补全列表里的 live template/postfix 与 Emmet Tab 展开。
- 动作路由：`code.completion` / `code.smartTypeCompletion` / `code.parameterInfo` 通过 `alsoInDiff` 指向 `focusedDiffPane`；`code.insertLiveTemplate` / `code.surroundWith` / `code.surroundWithLiveTemplate` / `code.saveAsLiveTemplate` 新增 `templateTarget()` 统一解析聚焦的 diff 面板或活动编辑器；diff 面板里的 `.var` 不再调用编辑器重构动作，回退到模板展开。
- 基础编辑：`src/features/vcs/cm.ts` 的可编辑 viewer 面板加入 `closeBrackets`、`indentOnInput`、与文件缩进宽度一致的 `indentUnit` 和 `tabKeymap`（模板与补全的 Tab 优先级仍更高）；`ThreePaneDiff` 三栏 diff 的本地可编辑侧同步接入。
- Compare 列表跟随：`src/features/vcs/compareTool.tsx` 订阅 `editorService.activeInput` / `onActiveInputChange`，按当前比较的 `from/to/swapped` 计算 `diffInput` key，把匹配到的 `ComparisonFile` 同步到 `current`；`operations.tsx` 的 `ChangesBetweenDialog` 支持受控 `selected`，`ComparisonTree` 在 `followCurrent` 下自动展开祖先目录并调用 `TreeHandle.reveal` 高亮/滚动到当前文件；工具栏 Jump to Source / Get 随活动 diff 标签同步。
- 校验：`pnpm typecheck`、`pnpm lint` 通过；`pnpm vitest run` 覆盖 `diffToolbar.test.tsx`（新增可编辑侧扩展注入、live template 出现在补全并 Tab 展开）、`src/editor/lsp/diffCompletion.test.ts`（聚焦 diff 面板触发 Basic Completion，只读面板不触发）、`diffWindow.test.ts`、`diffTextActions.test.ts`、`templates/__tests__/editor.test.ts`，共 141 项通过；Compare/ComparisonTree 相关 `compareTool.test.tsx`（新增活动 diff 切换时列表高亮与工具栏跟随用例）、`pushChanges.test.tsx`、`comparisonWindow.test.ts` 共 50 项通过。未构建本机安装包。

---

## 2026-12-15 · 合入上游 595 个提交并重建本机版本；构建前置门禁写入技能

- 上游同步：`bc127900c..85184b065`，595 个提交，`git merge upstream/main` 快进无冲突。
- 分支现场：开始时 HEAD 在 `feat/vcs-compare-tool-window`（基于旧 `bc127900c` 的 1 个自有提交，Compare 视图改造）；上游已合入同类实现 `d30f50f04`（#9920，Compare 标签移入工具窗口标题栏 + 统一图标工具栏）与 `2481841da`（#10075），该 PR 分支的 3 个文件与上游冲突，保留原样未合并，切回 `local` 构建。
- 依赖变化：`pnpm install` 7.2 s，新增 `@tiptap/*` 3.35.1、`dompurify` 3.5.1；`Cargo.lock` 变动较大。
- 构建：`pnpm dogfood:local --build-only` 总耗时 27 m 48 s（其中 Rust release 25 m 16 s），产物 419358208 bytes。
- 提升与验证：运行副本与产物大小/时间戳一致，进程从工作区运行副本启动，日志仅 INFO（首个 IPC 4.5 s），无 panic/ERROR；`vendor/` 行尾变化已 `git restore`，工作区仅剩本文件未跟踪。
- 技能与规则更新：`.qoder/skills/openidea-local-build-install/SKILL.md` 第 1 步改为构建硬性前置门禁——每次构建前先 `git fetch upstream`，`git fetch upstream main:main` 快进 fork `main` 镜像并 `git push origin main:main`，再在 `local` 合并 `upstream/main`，校验 `origin/main..upstream/main`=0、`HEAD..upstream/main`=0、`merge-base --is-ancestor` 成功、当前分支为 `local`、合并提交已落地，任一不满足不得构建；`.qoder/rules/branch-strategy.md` 同步检查同步更新。
- 镜像同步：`main` 从 `810263af9` 快进到 `a86bb273c` 并同名推到 `origin/main`，`origin/main..upstream/main`=0。
- 未完成：构建期间上游又合入 2 个提交（`85184b065..a86bb273c`：Pest 架构测试入口、PHPUnit/Pest coverage），已进 `main` 镜像但 `local` 尚未合入，下次构建前按门禁合入并重建。
- 教训：构建前先确认当前分支是 `local`，PR 分支不能当构建源；上游节奏很快，fetch 后到构建结束仍可能前进，构建结论要写明对应的基线提交。

---

## 2026-12-10（第二次）· git 操作慢的量化定位与回归脚本

- 新增 `.qoder/scripts/vcs-bench.ps1`：启动 `openidea-server --stdio`（独立 server home + `OPENIDEA_TRUSTED_ROOT`），走与桌面端相同的 JSON-RPC 测 `vcs_*` 命令，输出 min/median/max；支持 `-SaveBaseline` / `-CompareBaseline -Tolerance` 做回归，`-LogLevel debug -LogFile` 可抓每次 git 进程的 argv。
- 本仓库实测（warm，7 次中位数）：`vcs_status` 305 ms、**`vcs_status_paths`（单文件，保存后触发）203 ms**、`vcs_diff_with_worktree` 259 ms、`vcs_branches` 93 ms、`vcs_log(200, summary)` 32 ms、`vcs_log(200, 全量)` 365 ms、`vcs_commit_files` 3 ms、`vcs_branch_info` 8 ms、`open_project` 370 ms。基线存于 `.qoder/tmp/vcs-baseline.json`。
- 结论：代价分两类。① 进程开销：本机 `CreateProcess` 极慢（`whoami.exe` 85–110 ms，`git --version` 165–190 ms，Defender 实时防护为关闭，疑为企业 EDR/磁盘），所以每个外部命令固定 ≥ 200 ms——`vcs_diff_with_worktree` 在 51 个文件的小仓库也要 220 ms，而同样走 gix 的 `vcs_commit_files` 只要 3 ms；`vcs_status_paths` 为了一个路径调一次 `git status`，200 ms 里 ~185 ms 是启动。② 扫描：全量 `vcs_status` 走 gix 无进程开销，9.4k 文件约 305 ms（≈32 µs/文件）。
- 定位：高频且可优化的就是“本该在进程内回答却开了 git 进程”的窄查询——保存一个文件的 `vcs_status_paths`、`vcs_diff_with_worktree`。Git Log 首屏已是 `summaryOnly`（32 ms），不是瓶颈。
- 待办：把 `status_paths` 改成 gix pathspec 的进程内实现（异常/非字面模式回退 git），用基准脚本 `-CompareBaseline` 验收；同思路可扩到 `diff_with_worktree`、`vcs_branches`。
- 已改：`crates/ide-vcs/src/status.rs` 的 `status_paths` 改走 gix（`:(literal)<path>` pathspec，一条路径限定一次进程内 diff-index/worktree），Restricted Mode 与 `vcs.git.cliStatus` 保持走 git，gitoxide 失败仍回退 git；`lib.rs` 注释同步。结果：`vcs_status_paths(1)` 203 → **14 ms**（7 次中位数，min 13.1 / max 17.4），其余命令在噪声内（基准脚本 `-CompareBaseline` 通过）。
- 验证：`cargo test -p ide-vcs --lib` 107 通过；`--test integration` 370 通过 / 1 ignored（848 s）；`cargo fmt --all --check`、`cargo clippy -p ide-vcs --all-targets -D warnings` 干净。`--test submodule_init` 的 CRLF 失败已用 stash 复核为改动前就存在。
- 下一步（未做）：`vcs_diff_with_worktree` 同样 ~260 ms 全在进程启动上，可走 gix；`vcs_branches` 93 ms。改动需重新 `dogfood:local --build-only` 才能在本机版生效。
- 复核另两处后放弃：`vcs_branches` 已是 gix（`refs::branches`，无 git 进程），93 ms 来自 ref 遍历与逐分支 ahead/behind，不是启动开销，没有“进程内化”空间（缓存已存在，命中情况待查）；`vcs_diff_with_worktree` 是单次 `git diff --name-status -M`（259 ms ≈ 180 启动 + 79 计算），gix 无 tree↔workdir 差分，要自拼 tree↔index + index↔worktree 并保留重命名检测，而 gix 全量 walk 在本机 ~300 ms，风险大收益小。
- 构建安装：`pnpm dogfood:local --build-only` 21 m 46 s，产物 400009216 bytes；提升脚本校验大小/时间戳一致后重启，进程来自运行副本，日志仅 INFO（首个 IPC 4.2 s），无 panic/ERROR；`vendor/` 行尾已 `git restore`。

---

## 2026-12-10 · 合入上游 139 个提交并把 Compare 视图改成 IDEA 样式

- 上游同步：`06acad9dd..bc127900c`，139 个提交，`git merge --ff-only upstream/main` 快进，无冲突。本地未提交改动先 `git stash push -- src/features/vcs`，合并后 `stash pop` 干净恢复（上游只在 `common.module.css` 末尾追加 `.repoColor`，与本次插入的工具栏样式不冲突）。
- 上游新增：`src/workbench/contributions` 由单文件拆成目录模块（`settings` / `shellServices` / `vcs` 等），新增 DetachedToolWindow；`pnpm install` 变更 14 个包，4.1 s。
- 本次改动：Compare 视图按 IDEA 差异窗口重做——对比标签移进工具窗口标题栏（`headerContent` + `tabsReplaceTitle`），关掉最后一个对比即隐藏并注销整个视图；内容区改为图标工具栏（刷新 / Show Diff / Jump to Source / Get / Swap Sides / 关闭），去掉底部文字按钮行。涉及 `src/features/vcs/compareTool.tsx`、`operations.tsx`、`common.module.css` 与 `__tests__/compareTool.test.tsx`。
- 校验：`pnpm typecheck` 通过；`pnpm vitest run compareTool.test.tsx folderCompare.test.tsx` 39 项通过（含新增的 Refresh 重读用例）。
- 构建：`pnpm dogfood:local --build-only` 21 m 37 s（release），产物 400008704 bytes。
- 提升与验证：提升脚本校验大小/时间戳一致后启动，进程来自工作区运行副本，日志仅 INFO（首个 IPC 5.1 s），无 panic/ERROR。
- 工作区：`vendor/` 行尾变化已 `git restore`；只剩 4 个改动文件与本文件未跟踪。
- 待办：Compare 工具栏 Show Diff 的链式跳转（F7）只有单元测试覆盖，尚未在运行的应用里手点验证。

---

## 2026-12-09（第二次）· 再合入上游并重建

- 上游同步：`73e1c483a..06acad9dd`，67 个提交，仍是 `git merge --ff-only` 快进，无冲突（本轮新增移动端 pairing 相关能力）。
- 依赖变化：`Cargo.lock` +1187/-88、`Cargo.toml` +2/-1、`package.json` +4、`pnpm-lock.yaml` +13；`pnpm install` 4.4 s，新增 `@tauri-apps/plugin-barcode-scanner` 2.5.3 与 `unbash` 6.0.1。
- 构建：`pnpm dogfood:local --build-only` 23 m 52 s（release），产物 395935232 bytes（比上一版 +46 MB，主要来自二维码/扫码相关 crate）。
- 提升与验证：运行副本大小与产物一致，进程从 `.qoder/run/openidea_dogfood/` 启动，窗口正常、日志无 panic/ERROR，工作区仅剩本文件未跟踪。
- `vendor/` 行尾副作用照旧（`git diff --numstat` 0 行），已 `git restore --worktree vendor/` 恢复。
- 经验：增量构建耗时与上游改了哪些 crate 强相关，`Cargo.lock` 有新增 crate 时仍会接近冷构建（20～24 分钟量级），不要拿“上次刚构建过”估算等待时间。
- 待办：无。

---

## 2026-12-09 · 合入上游并重建本机版本

- 上游同步：`810263af9..73e1c483a`，311 个提交，`local` 无自有提交，`git merge --ff-only upstream/main` 直接快进，无冲突。
- 依赖变化：`pnpm-lock.yaml`、`Cargo.lock`、`package.json`、`Cargo.toml` 均有改动；`pnpm install` 10.6 s，只新增 `@xterm/addon-image`。
- 构建：`pnpm dogfood:local --build-only` 20 m 28 s（release 增量，含前端 `tsc --noEmit` + vite），产物 349923328 bytes；构建后 `vendor/tauri-plugin-mcp-bridge/permissions/` 依旧只有行尾变化（`git diff --numstat` 为 0 行），已 `git restore --worktree vendor/` 恢复。
- 提升与验证：运行副本大小/时间戳与产物一致，进程从 `.qoder/run/openidea_dogfood/` 启动，窗口正常、日志无 panic/ERROR，工作区仅剩本文件未跟踪。
- 校验口径：本次只有上游合并、无本地代码改动，故未额外跑测试，类型检查随构建完成。
- 经验教训（fetch）：`git fetch upstream` 连续两次在收尾报 `RPC failed; curl 56 schannel: server closed abruptly (missing close_notify)` / `early EOF`，`http.postBuffer` 调大无效；改用单命令 `git -c http.sslBackend=openssl fetch upstream` 后成功（不改任何 git 配置）。
- 经验教训（prune 竞态）：`fetch --prune main:refs/remotes/upstream/main` 在引用更新失败时会先删掉本地 `upstream/main`（`error: cannot lock ref ... unable to resolve reference`），对象其实已下载完成，去掉 `--prune` 重跑一次即恢复引用。
- 上游节奏：本次同步期间远端 main 又从 `b686cc7e` 前进到 `73e1c483a`，说明该仓库合入很快；`ls-remote` 与 `rev-parse upstream/main` 不一致时以重新 fetch 后的结果为准。
- 待办：无。

---

## 2026-12-07 · 初始化 fork 二开环境

- 远端：`origin` = MLeft/openidea（个人 fork），`upstream` = l0ng-ai/openidea（原作）。
- 分支：`main` 从 `origin/main` 改跟踪 `upstream/main`，只做快进（`c6422f8c2..810263af9`，2 个提交）；`local` 从 `main` 以 `--no-track` 新建，为唯一开发分支，起点同为 `810263af9`。
- 本地约定（`.qoder/`，已写入 `.git/info/exclude`，不入库）：
  - `.qoder/rules/branch-strategy.md` — 分支角色、同步检查、同名推送规则。
  - `.qoder/rules/privacy-redaction.md` — 提交与外发内容脱敏清单。
  - `.qoder/scripts/env.ps1` — 加载 `mise.toml` 钉住的工具链（装在 `.qoder/tools/` 内，不动系统环境）。
  - `.qoder/scripts/promote-install.ps1` — 构建产物 → 本机运行副本的提升脚本。
  - `.qoder/skills/openidea-local-build-install/SKILL.md` — 同步 → 构建 → 校验 → 提升 → 重启验证的闭环。
- 构建与安装：产物 `target/release/openidea.exe`（Cargo 目标目录），运行副本 `.qoder/run/openidea_dogfood/`；构建 `pnpm dogfood:local --build-only`，提升 `pwsh .qoder/scripts/promote-install.ps1`。
- 选择 dogfood 形态装在本机：与正式版共用标识（设置、Agent 会话、缓存共享），但清空 updater endpoints，正式版升级不会覆盖它；与正式版共用单实例锁，不能同时打开。
- 首次闭环已验证通过：
  - 工具链：mise 本体与 `mise-data` 落在工作区 `.qoder/tools/`，装齐 node 22.23.5 / pnpm 11.28.12 / rust 1.100.0；系统 rustc 1.95 在依赖检查阶段就失败（`wasmtime@51.0.1 requires rustc 1.97.0`），与代码无关。
  - `pnpm install` 126 s；`pnpm dogfood:local --build-only` 首次 release 构建 22 m 32 s，产物 344887296 bytes。
  - 提升后运行副本与产物大小/时间戳一致；进程从 `.qoder/run/openidea_dogfood/` 启动并正常打开窗口。
  - 构建副作用：`vendor/tauri-plugin-mcp-bridge/permissions/` 下文件重新生成（CRLF→LF），`git status` 表现为 ` M` 但 `git diff --numstat` 为空，已 `git restore --worktree vendor/` 恢复，记入技能以免误判为改动。
- 待办：
  - 上游合并后再跑一遍上述闭环，确认增量构建耗时。
  - 同步踩坑：首次 `git fetch upstream` 报 schannel TLS 握手失败（网络侧），而 `git ls-remote upstream main` 仍可成功并显示上游已到 `810263af9`，本地缓存 `upstream/main` 还停在 `0524293da`。教训：fetch 失败时用 `ls-remote` 对比，确认拿到最新再决定是否构建；重试 fetch 后已同步。
  - 工具安装踩坑：IDE 面板装 vtsls 失败，报 `mise-shim: failed to execute mise: program not found`——应用继承了含 mise shims 的 PATH，而 GUI 进程没有 `MISE_BIN`。剔除 PATH 后仍报 `initialize failed: connection closed`：装在应用 tools 目录里的 `vtsls.cmd` 要调裸 `node`，而 IDE 起 .cmd 时会对 PATH 做压缩（`compact_batch_path`，cmd 环境上限 8191），`node` 被甩出去就退出。最终用系统 npm 装到 node.exe 同目录（全局前缀），`vtsls.cmd` 直接走 `%dp0%\node.exe`；日志已见 `vtsls initialized: {"name":"vtsls","version":"0.3.0"}`。

---

<!-- 新条目写在这一行上方，最新在前 -->
