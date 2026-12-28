# 三国演义 MOD 工具 · TW3K Mod Tool

全面战争：三国（Total War: THREE KINGDOMS）的 MOD 一键排序与冲突检查工具。
单文件 exe，双击即用，**不需要安装 Python、不需要额外运行库**。

A single-file Windows tool for **Total War: THREE KINGDOMS** that sorts your mod load order
in one click and detects conflicts between locally downloaded mods.
No Python, no extra runtime — just double-click the exe.

**下载 / Download：** [TW3KModTool.exe](https://github.com/cakehua12138/tw3k-mod-tool/releases/latest/download/TW3KModTool.exe) · [全部版本 / All releases](https://github.com/cakehua12138/tw3k-mod-tool/releases)

> 本说明采用中英双语，中文用户可直接看「中文说明」部分。
> This document is bilingual — English speakers can skip to the [English](#english) section.

---

## 中文说明

### 这是什么

装了几十个 MOD 之后，载入顺序乱、手动拖动费时间，而且经常遇到"单独开能进游戏、
一起开就崩"的情况。这个工具解决两件事：

1. **一键排序** —— 按参考合集的顺序自动排好全部本地 MOD，预览确认后写入。
2. **检查 MOD 冲突** —— 扫描本地**全部已下载**的 MOD（不只是某个合集），找出真正会互相
   顶掉的文件，并给出可执行的修复。

### 系统要求

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 / 11（64 位） |
| 运行库 | .NET Framework 4.0 及以上（Win10/11 自带，无需安装） |
| 游戏 | Total War: THREE KINGDOMS，Steam 正版 |
| 权限 | 普通用户权限即可，不需要管理员 |

游戏装在任何盘都能自动找到（遍历全部固定磁盘读取 Steam 库配置）。

### 怎么用

1. 下载 `TW3KModTool.exe`，放在任意目录（建议不要放游戏目录内）。
2. 双击打开。
3. **先关闭游戏和启动器**，再点按钮 —— 启动器运行时会覆盖写回配置文件。
4. 点「一键排序」：界面内直接列出排好的顺序，确认后写入。
5. 点「检查MOD冲突」：界面内逐行列出冲突，按严重程度排序。

写入前会自动把原文件备份到程序旁的 `backup` 文件夹，改坏了可以还原。

### 冲突检查的五种类别

工具只读解析 pack 索引，不解压、不修改任何 MOD 文件。按严重程度从高到低：

| 类别 | 颜色 | 含义 | 处理建议 |
|---|---|---|---|
| **重复加载** | 红 | 两个已启用 MOD 提供同一份文件。最常见于"合并包和它的源 MOD 同时勾选" | 只保留其中一个 |
| **实际覆盖** | 红 | 多个已启用 MOD 改同一个文件，载入序靠后的生效 | 点「修复」调整顺序 |
| **表分片** | 橙 | 同一张数据库表被多个已启用 MOD 各给一份分片，引擎会全部读入合并 | 确认是否有意为之 |
| **潜在冲突** | 橙 | 已启用的和未启用的改同一文件，现在不影响，启用后者就会覆盖 | 留意即可 |
| **未启用之间** | 灰 | 都没启用，暂不影响游戏 | 无需处理 |

**为什么要有「重复加载」和「表分片」这两类？**

普通冲突检查只比"不同包里的同名文件"，会漏掉两种真实故障：

- 把多个 MOD 合并成一个大包后，如果原来的散装 MOD 还勾着，同一份资源就被加载两遍。
  模型和材质被灌两遍时，典型表现是**卡在加载界面、CPU 满载、窗口无响应**，而不是报错。
- 三国的数据库表是**分片结构**：`db\某表_tables\` 目录下可以放多份文件，文件名各不相同。
  多个 MOD 各给一份属于常见做法，但也可能互相顶掉。只比文件名完全查不出来。

### 修复功能

出现「实际覆盖」时，摘要右侧会出现绿色「修复(N对)」按钮。点击后：

1. 弹确认框，列清楚要把哪个 MOD 移到哪个之后。
2. 确认后调整载入顺序，让被覆盖方排到生效方之后。
3. 自动备份原文件，然后重新扫描验证。

「重复加载」不提供自动修复 —— 该保留哪个 MOD 只有你自己知道，工具不替你决定。

### 命令行用法

```
TW3KModTool.exe --sort          预览排序（只读，不写入）
TW3KModTool.exe --sort-apply    执行排序（自动备份）
TW3KModTool.exe --check         检查冲突（只读）
```

不带参数运行 = 打开图形界面。

### 界面与设置

- 标题居中，圆角卡片式界面，两枚绿色主按钮（红色只用于报错语义）。
- 右上角：设置 / 最小化 / 关闭。
- 左下角：工具版本号 + 检测到的游戏版本号。
- 设置里可切换明亮 / 暗色 / 跟随系统，以及检查更新。
- 高 DPI 屏幕已适配。

### 在线更新

工具会读取仓库根目录的 `version.json` 判断是否有新版。发布新版时更新该文件即可，
用户点「检查更新」就能拿到最新版下载地址。

### 已知限制

- 只支持 Steam 版三国，不支持其他平台版本。
- 排序参考序内置于程序中，针对特定合集优化；不匹配的本地 MOD 保持原相对顺序排在后面。
- 冲突检查是**静态文件级**分析。有些崩溃源于引擎内部的逻辑不兼容，文件层面查不出来 ——
  这种情况需要逐个禁用 MOD 做二分测试。
- 不修改任何 MOD 包内容，只调整载入顺序。

---

## English

### What it does

After subscribing to dozens of mods, load order becomes a mess and dragging entries by hand
is slow. Worse, you hit the classic "works alone, crashes together" problem. This tool does two things:

1. **One-click sort** — arranges all local mods according to a reference collection order,
   shows a preview, and writes only after you confirm.
2. **Conflict check** — scans **every locally downloaded mod** (not just one collection),
   finds files that genuinely override each other, and offers an actionable fix.

### Requirements

- Windows 10 / 11 (64-bit)
- .NET Framework 4.0+ (bundled with Windows 10/11 — nothing to install)
- Total War: THREE KINGDOMS (Steam)
- Standard user privileges; no administrator rights needed

The game is auto-detected on any drive by enumerating all fixed disks and reading Steam library config.

### Usage

1. Download `TW3KModTool.exe` and place it anywhere (preferably outside the game folder).
2. Double-click to launch.
3. **Close the game and its launcher first** — the launcher rewrites config files while running.
4. Click the sort button: the ordered list appears inline; confirm to write.
5. Click the conflict button: conflicts are listed inline, ordered by severity.

Originals are backed up to a `backup` folder next to the exe before any write.

### Conflict categories

The tool parses pack indexes read-only. It never extracts or modifies mod files.

| Category | Color | Meaning | Action |
|---|---|---|---|
| **Duplicate load** | Red | Two enabled mods ship the same file — typically a merged pack plus its original source mods | Keep only one |
| **Active override** | Red | Several enabled mods edit the same file; the last in load order wins | Use the Fix button |
| **Table fragment** | Orange | Several enabled mods each supply a fragment of the same DB table; the engine reads them all | Verify intent |
| **Latent conflict** | Orange | An enabled and a disabled mod edit the same file; harmless until you enable the latter | Be aware |
| **Inactive** | Gray | Neither is enabled; no current impact | None |

Two categories deserve explanation. A naive check only compares identical filenames across packs
and misses two real failure modes:

- After merging several mods into one pack, leaving the originals enabled loads every asset twice.
  Duplicated models and materials typically cause a **hung loading screen with pegged CPU and an
  unresponsive window**, not an error message.
- THREE KINGDOMS database tables use a **fragment layout**: `db\<table>_tables\` may contain several
  differently-named files. Multiple mods contributing fragments is normal, but they can also clash.
  Filename comparison alone cannot detect this.

### Fix

When active overrides exist, a green "Fix (N pairs)" button appears. It shows exactly which mod
moves after which, backs up originals, rewrites load order, then re-scans to verify.

Duplicate loads are intentionally **not** auto-fixed — only you know which mod to keep.

### CLI

```
TW3KModTool.exe --sort          preview order (read-only)
TW3KModTool.exe --sort-apply    apply order (auto-backup)
TW3KModTool.exe --check         check conflicts (read-only)
```

No arguments opens the GUI.

### Online updates

The tool reads `version.json` from the repository root to detect new releases.
Bump that file when publishing, and users get the new download URL via "Check for updates".

### Limitations

- Steam version of THREE KINGDOMS only.
- The reference order is built in and tuned for a specific collection; unmatched local mods
  keep their relative order and are appended.
- Conflict detection is **static and file-level**. Some crashes come from engine-level logical
  incompatibility that leaves no file-level trace; those require bisecting mods by hand.
- Never modifies mod pack contents — only load order.

---

## 版本历史 · Changelog

### v1.3.0
- 新增「重复加载」检测：合并包与源 MOD 同时启用时告警 / Added duplicate-load detection
- 新增「表分片」检测：同一数据库表被多包分片提供 / Added DB table fragment detection
- 游戏目录探测改为遍历全部固定磁盘 / Game detection now enumerates all fixed drives
- 冲突列表新增对应筛选类别与配色 / New filter categories and row colors

### v1.2.0
- 排序结果内联显示，不再弹出超长窗口 / Inline sort preview instead of a long popup
- 冲突检查不再跳转报告页 / Conflict results shown inline
- 新增「修复(N对)」按钮，自动备份并复查 / Added Fix button with backup and re-verification

### v1.1.0
- 圆角界面、居中标题、绿色主按钮 / Rounded UI, centered title, green primary buttons
- 主题切换（明亮/暗色/跟随系统）/ Theme switching
- 在线更新机制 / Online update mechanism

## 许可 · License

MIT — 见 [LICENSE](LICENSE)。

本工具与 Creative Assembly、SEGA 无关联。MOD 版权归各自作者所有。
Not affiliated with Creative Assembly or SEGA. Mods belong to their respective authors.
