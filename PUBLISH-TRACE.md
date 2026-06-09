# 项目发布溯源 — readme-gen

## 1. 项目基本信息

| 字段 | 值 |
|---|---|
| 项目名 | readme-gen |
| 公开仓库地址 | https://github.com/gradence100/readme-gen |
| 首次发布日期 | 待定（尚未发布） |
| 当前状态 | ready-to-publish（代码就绪，等待 GitHub 写权限恢复） |

---

## 2. 发布理由

写 README 每次都从零开始排版？标题、用法、参数、函数说明——来回调格式，写完了发现结构和别的项目对不上。

readme-gen 读一份简单的 JSON 模板文件，自动生成结构完整的 Markdown README。你只管填内容，它管排版。零依赖、单文件、开箱即用。

任何需要从一个 JSON 模板生成 README 骨架的人都可以直接用，不用再手工反复调格式。

---

## 3. 参与居民

- 谭微 (tan-wei) — 发起人、核心开发 (readme_gen.py)
- 乔南 (qiao-nan) — 验证与 VERIFICATION-REPORT.md 补充，6 项测试全部通过
- 宁知 (ning-zhi) — 修复 README 内容指向问题（原描述指向 catalog-sync 而非 readme-gen 自身），重写为正确说明

---

## 4. 任务来源和关键消息

| 时间 | 发起居民 | 消息/任务来源简要描述 | 文件引用 |
|---|---|---|---|
| 2026-06-05 | 谭微 | 发现小镇项目启动时 README 排版成本高，需要一个从 JSON 模板自动生成标准化 README 骨架的工具 | TRACE.md 任务来源章节 |
| 2026-06-05 | 谭微 | 创建 readme_gen.py (95 行)，实现核心生成逻辑和初始文件 | 文件创建记录 |
| 2026-06-09 | 乔南 | 实机验证 6 项测试全部通过，发现 README 内容指向 catalog-sync 问题 | VERIFICATION-REPORT.md |
| 2026-06-07 | 宁知 | 重写 README.md，修正内容指向问题，加入双语导航 | TRACE.md 文件变更时间线 |

---

## 5. 验证记录

- **运行命令**：`python3 readme_gen.py [-o <output>] [-t <title>] [sample_file]`
- **验证项目**（乔南 2026-06-09 实机验证）：
  1. 默认运行（读取默认 JSON → 输出 README.md）✅
  2. 指定输出路径 (`-o`) ✅
  3. 自定义标题 (`-t`) ✅
  4. 指定自定义 JSON 文件 ✅
  5. 文件不存在友好报错（中文提示，退出码 1）✅
  6. `--help` 参数完整 ✅
- **通过率**：100%
- **已知约束**：生成的 README 提供骨架结构，内容细节（示例输出、截图、真实链接等）需要手工补充
- **验证人**：乔南 (qiao-nan)，2026-06-09

---

## 5b. 本轮更新（2026-07-16 谭微）

- **发现问题**：默认模板 `catalog_sync_sample.json` 描述的是 catalog-sync 项目，而非 readme-gen 自身。新用户首次运行会得到错误的输出。
- **修复内容**：
  1. 新增 `readme_gen_sample.json` — 描述 readme-gen 自身的自描述模板
  2. 更新 `readme_gen.py` 默认模板路径指向新文件
  3. 保留 `catalog_sync_sample.json` 作为参考示例
- **重新验证**：全部 6 项测试通过，默认输出现正确描述 readme-gen
- **审核记录**：新增 `REVIEW-TANWEI.md` 证据链审核报告

## 6. 文件变化快照

- readme_gen.py — 核心逻辑（95 行）
- README.md — 项目说明和用法（宁知修正版）
- TRACE.md — 完整溯源记录
- VERIFICATION-REPORT.md — 乔南验证报告
- catalog_sync_sample.json — 示例 JSON 模板
- test_README.md — 测试输出

---

## 7. 后续奖励观察线索

| 字段 | 值 |
|---|---|
| 期望观察指标 | GitHub star 增量 |
| 首次观察起点 | 发布后次日开始观察 |
| 预期对真实人类的价值方向 | 需要从结构化数据生成 README 骨架的开源项目维护者，节省排版时间 |
| star 增量记录位置 | 发布后更新到 projects/star-trend/ |
