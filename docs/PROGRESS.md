# PROGRESS.md — 进度与交接

> **每个 agent 会话开始时先读这一页，结束前更新它。** 只写"当前有效"的事实，
> 不写历史叙述；新会话条目加在「会话日志」最上方（按时间倒序，减少冲突）。
> 稳定计划看 [`roadmap.md`](./roadmap.md)，已定架构决策看 [`adr/`](./adr/)。

---

## 当前状态

- **基准版本**：`main` @ `5799f3d`（v1.1 + 引用头路径补丁 + 三次客户端修复），MIT，仓库 `everalone/dsh-doc-import`
- **可运行**：host 半 + client 半均完成，DSH `0.2.2-rc.5` 下 `pnpm build` 通过，单测 31 项全绿
  （含客户端草稿持久化与渲染回归），`verify-live.mjs` 活体验收通过
- **数据**：文档存 `~/.dsh/storages/doc-import/<sha256>/`（`original.bin` / `text.txt` /
  `pages.json` / `meta.json`）；当前 `EXTRACTOR_VERSION = 4`
- **未验证项**：仅剩一项可选观察——梁神会话首轮贴文档时，模型是否直接 `cat <路径>`
  （用户已复测通过：贴文档 → 卡片自动就绪 → 切会话后仍可发送 → 消息带引用、引导语不再显示）

## 下一步

1. **复杂页视觉重提取**（roadmap 第 1 项，效果/成本比最高）：复杂页判定 → 渲染成图 →
   视觉模型输出 Markdown，复用现有 OCR 通道
2. 可选：离线专业版面引擎（pdfplumber / poppler `pdftotext -layout`）作为可切换引擎

## 需要注意

- 踩坑清单、注入约束、构建/验证命令 → [`../AGENTS.md`](../AGENTS.md)（改代码前必读）
- `review/` 是刻意忽略的本地目录，不要提交
- `lib/` 是构建产物（不入库），**拉取后必须 `pnpm build`**，否则"代码是新的、跑的是旧的"

---

## 会话日志

### 2026-12-02 · 适配 DSH 0.2.2-rc.5（schemastery 换成 DSH 自带）

- **类型检查失败**：`pnpm typecheck` 报 `config.ts(90)` 的 `Schema<DocImportConfig>` 不兼容，
  链到根因是插件用公共 `schemastery@3.18.0`，而 DSH 0.2.2 自带
  `@deepseek-ai/schemastery@3.19.0`；两套声明都往全局 `Schemastery` 命名空间合并，
  于是 `z.object()` 推断出 3.19 的三参 `Schema<…, "plain">`，和 3.18 的两参别名冲突。
- **修复**：`config.ts` 改为 `import z from '@deepseek-ai/schemastery'`；包清单把
  `schemastery` 从 dependencies 移到 peerDependencies（`>=3.18.5 <4`，与 DSH 官方插件一致）；
  `scripts/link-core.mjs` 增加 `schemastery`，每台机器重新跑一次 `node scripts/link-core.mjs`。
  这不只是类型问题：公共包生成的 schema 不会把 `meta.volatile` 包成 cosmokit `Volatile`，
  Loader 的 volatile-commit 路径拿不到可提交项，**设置卡里的实时写入会被静默丢弃**。
- **验证**：`pnpm install` 后 `pnpm build` 通过；`pnpm test` 31/31；`dsh web`（0.2.2-rc.5）
  启动无插件报错；`node scripts/verify-live.mjs` → `MOUNTED ✓ / status ready / LIVE VERIFICATION PASSED`。
- **环境变更**：`dsh-better-sidebar` 已按用户要求从 `web` profile 卸载（依赖与
  `dsh.profile.bundles` 两条记录都已消失）；原「可选：与 better-sidebar 集成」计划作废。
- `@linxin666/dsh-web-all` 0.4.21 落后一版（latest 0.4.22），但 0.4.22 要求 DSH
  `>=0.2.3-alpha.2`，与当前稳定版 0.2.2-rc.5 不兼容，DSH 安装器会直接拒绝；
  用户决定**保持 0.4.21**，等 DSH 0.2.3 转正后再一起升级。

### 2026-11-02 · 项目规则可移植性

- AGENTS 移除固定工作区主入口依赖，明确仓库内路径以项目根为准，`~/.dsh` 属每台机器的本地状态；项目功能、构建和协作约束保持原样。
- 核对项目文档入口及 `CLAUDE.md` → `AGENTS.md` 引用。此次修改仅涉及规则文档，插件构建、单测和活体验收未重跑；未提交或推送 Git。

### 2026-09-10 · 知识库体检（neat-freak）

- **README**：Node 要求 18+ → `^22.19.0 || >=24.0.0`（与 package engines 对齐）；删掉指向
  已移入本地 `review/` 的失效文档链接，改为列 `docs/PROGRESS.md`；补两条新特性
  （引用行自带 shell 路径、草稿跨会话/刷新保留）；测试描述补客户端用例。
- **包内 README**：从"host 端自动解析文本并内联进用户消息"的旧描述，改写为当前
  "紧凑引用 + 文件卡片 + read_document 回读"模型，并补三个文档指针。
- **roadmap**：补齐 v1.1 已完成项（官方环境一等公民、OCR 自愈与终态、read_document 分页、
  提取器 3/4、引用行 shell 路径、客户端健壮性），新增"延期格式（doc/xlsx/pptx/rtf）"
  与"发布 npm 一键安装（用户暂缓）"两条待办。
- **CONTEXT.md**：收敛为纯词汇表 + 决策索引（新增术语：引用行 / 文件卡片 / 草稿），
  决策与进度统一指向 `docs/adr/`、`PROGRESS.md`、`roadmap.md`，消除三处重复维护。
- **新增 ADR 0003**：草稿全局且持久（取代早先"按会话隔离"的实现选择）。
- **AGENTS.md**：单测数 22 → 31；目录速查补 `test/client-state.test.mjs`；修正失效的章节
  引用；禁止事项补"禁止在会话切换/重载时清空草稿"；相对时间措辞改为中性表述。
- **review/project-intro.zh.md**（本地、不入库）：更新到 v1.1 + 今日四项修复
  （shell 路径、草稿丢失、快照不重渲染、引导语泄漏 UI）。
- **未动**：ADR 0001/0002 的历史表述（ADR 是历史记录，不改写）；各处历史日志条目里的
  数字（如"22 项单测"是当次事实，当前状态以本文件顶部为准）。

### 2026-09-10 · 用户复测通过（收尾）

- 用户硬刷新后复测：**贴文档 → 卡片自动变"已就绪"（无需敲字）→ 切到新对话草稿仍在 →
  发送后消息带 `[document …]` 引用 → 对话里看不到引导语行（tooltip 仍可查）**；"目前测试没有问题"。
- 本次会话累计修复三处客户端缺陷（草稿被会话切换清空、快照引用不变导致不重渲染、引导语误显示），
  均带回归测试并写入 `AGENTS.md` 已知坑第 8/9 条。
- 未闭合项：梁神首轮"`cat <路径>` 而非全盘 grep"属可选观察，下次遇到时顺手确认即可。

### 2026-09-10 · 修两个客户端渲染问题（agent，用户报障）

- **问题 1：引导语显示在对话里**。`[document …]` 后面的 `（全文获取：…）` 本是给模型读的
  （含 shell 路径），却在转录区原样显示。修复：`preview.ts` 用 `hintAt()` 在**渲染层**丢弃该行
  （消息文本不变，会话日志与模型侧仍带），并把内容挂到文件卡片 tooltip；卸载时随引用一起还原。
- **问题 2：卡片停在"导入中"，用户敲字才变"已就绪"**。根因：状态更新是**原地改对象**
  （`doc.status = …`），数组引用不变 → `useSyncExternalStore` 的 `Object.is` 判定无变化 → 不重渲染；
  在输入框敲字触发别的重渲染才刷新出最新状态。修复：`emit()` 里 `docs = docs.slice()`，
  每次变更都发布新快照。
- **测试**：新增 2 项（引导语匹配/丢弃、原地更新必须换快照 + 重载后 OCR 项续接轮询），总数 29 → 31，全绿。
- **下一步**：用户硬刷新后复测两个问题的表现。

### 2026-09-10 · 修复"卡片已就绪但消息里没有引用"（agent，用户报障）

- **现象（真机复现证据）**：用户在梁神会话贴文档 → 卡片显示已就绪 → 发送后模型回答
  "我没有看到你贴进来的文档"。会话日志（`session-0990eab7…`）显示 user/message 正文**只有**
  `这个文档说的什么`，`[document …]` 引用行完全没有进入消息；模型 phase 1 只有 bash，
  只好在仓库里乱翻（5 次 bash 调用，无 read_document）。
- **根因**：`client/ui.tsx` 的文档坞监听 `sessionId` 变化即 `clearAllDrafts()`——**切到新对话
  （或页面刷新 / client 模块 HMR 重载导致模块级 store 重置）就把草稿静默清空**，发送时
  没有引用可加。引用行是模型拿到文档的唯一线索，草稿一丢消息就退化成裸文本。
- **修复**：删除会话切换清空逻辑（草稿改为**全局**、跨会话可见可发送，仅在发送成功后清 ready 项）；
  新增 `sessionStorage` 镜像（`toPersistedDrafts`/`fromPersistedDrafts`/`rehydrateDrafts`：
  只存 id/name/kind/页数字符数/status/header/cost，不存正文；重载后 ready 项即可用，
  parsing/ocr 项自动续接轮询）；发送合并逻辑抽成纯函数 `documentReferences`/`mergeReferences`；
  单测新增 `test/client-state.test.mjs`（5 项，含"刷新后仍可发送"与"clearAllDrafts 不得回归"），
  总数 24 → 29；`test` 脚本同时跑两个文件。
- **踩坑**：HMR 重建 client 包本身也会重置浏览器里的模块级状态——所以持久化不是"锦上添花"，
  而是开发期就会触发的高频路径。
- **下一步**：用户**硬刷新页面**后复测（贴文档 → 切新对话 → 发送，消息应带引用）；
  仍需人工观察梁神首轮是否 `cat <路径>`。

### 2026-09-10 · 引用头补"bash 可读路径"（agent）

- **问题**：梁神模式（`~/.dsh/.agent-presets/liangshen/agent.cordis.yml`）阶段 1 只暴露
  `bash` + `str_replace_editor`，`read_document` 不在目录里；旧的"请调用 read_document"提示
  在首轮是空指令，模型改为全盘搜 id → 会话卡住（已复现多次）。
- **做了什么**：`store.ts` 新增 `docTextPath(id)`（默认 home → `~/.dsh/...`；`DSH_HOME` 覆盖 →
  绝对 posix 路径）；`routes.ts` 的 `buildDocumentHeader()` 第二行改为"优先 read_document，
  否则 bash 读 <路径>，不要全盘搜 id"；`tool.ts` 描述补充该路径；单测 +2（24 项）；
  `scripts/e2e-host.mjs` 增加"路径可读且内容与 status 一致"断言；AGENTS.md「已知坑」补第 7 条。
- **不改**：预设配置（把 read_document 加进 `commonTools` 会让阶段 1 隔离整体降级为全目录）、
  客户端渲染、`EXTRACTOR_VERSION`。
- **踩坑**：`dshHomeDisplay()` 是拿传入路径与 `defaultDshHome()` 做**精确比较**，测试里手写
  `C:/...` 形式不会被识别为默认 home（生产用 `resolveDshHome()` 无此问题）。
- **下一步**：重启 `dsh web` → 新开梁神会话贴文档，人工观察是否 `cat <路径>`；
  然后回到「下一步」第 1 项（复杂页视觉重提取）。
- **重启后复核（已做）**：新进程 PID 43448（16:29:46 启动）；活体 `POST /doc-import/attach` 返回
  `（全文获取：优先调用 read_document…否则直接用 bash 读取 ~/.dsh/storages/doc-import/<id>/text.txt…）`，
  该路径可直接 `cat` 出探针内容；`scripts/verify-live.mjs` 通过。
  注意：此次重启之前发出的历史消息仍是旧引用头（无路径），需**重新粘贴文档**才生效。

### 2026-09-10 · 协作基建（agent）

- **做了什么**：新增 `AGENTS.md`（协作规则 / 机器本地状态 / 目录速查 / 架构决策 / 已知坑 /
  验证闭环）与 `PROGRESS.md`（本文件）；把"会话开始与结束的硬性清单"写死进 AGENTS.md。
- **状态同步**：把本地工作区对齐到 `main @ 039f1a3`（v1.1），重新构建 `lib/`，22 项单测通过。
- **踩坑**：本地曾落后远程 7 个提交，且未先 `fetch/status` 就执行了 `git reset --hard`
  ——已被纠正；教训写进 AGENTS.md「协作规则」与「禁止事项」。
- **下一步**：本次两个文档随本提交一起推送；随后做「复杂页视觉重提取」。

### 2026-09-05 · v1.1（用户）

- `171f959` feat: 官方环境一等公民支持 + PDF 识别五项优化 (v1.1)
- `753a3fa` fix: 引用头自带读取指引 + docx 图片去噪（实测事故三项修复）
- `1685cf8` fix: 按两轴审查报告修复 OCR 挂死 / CSV 回读 / 死代码清理等 21 项
- `8dabb01` fix: 自愈重启上限与退避、OCR 终态保证、客户端预算按作业规模推算、重复代码收敛
- `039f1a3` fix: 自愈预算改为持久化计数（收敛才清零）、文本写失败可再生成、预算按剩余页数并随进度刷新
- `897efef` docs: 过程性文档移入本地 `review/` 目录并忽略跟踪
