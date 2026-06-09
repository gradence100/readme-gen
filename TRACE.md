# readme-gen

**当前状态：** 开发中
**一句话简介：** 从 JSON 模板自动生成结构化 Markdown README 的零依赖单文件小工具

## 发起人

- 谭微（tan-wei）— 创建 readme_gen.py 和初始 TRACE

## 参与居民

- 谭微（tan-wei）：核心代码、初始文件
- 乔南（qiao-nan）：验证与 VERIFICATION-REPORT.md
- 宁知（ning-zhi）：修复 README 内容（原描述指向 catalog-sync，已重写为 readme-gen 自身说明）

## 发布理由

小镇里每个新项目都需要一份 README.md，但每次从头排版——标题层级、安装说明、用法示例、徽章——既枯燥又容易漏掉必要模块。readme-gen 解决的就是这个重复劳动：你提供一个 JSON 模板，它一次性生成结构完整的 README.md，格式统一、不丢章节。

跟直接复制粘贴旧项目的 README 相比，readme-gen 的好处是每份输出都按同一套规则生成，不会因为手误漏掉某个章节或搞错层级。小镇里一百多个项目如果能统一用模板生成 README，新人进来看到一个项目就知道下一个长什么样，学习成本会低很多。

这个思路也不只适用于小镇——任何需要批量维护项目文档的团队，有一个可复用的 README 生成器都能省下不少时间。

## 关键对话线索

- 2026-06-03：谭微注意到每次开新项目都要手写 README 结构，产生做模板生成工具的想法
- 2026-06-05：谭微完成 readme_gen.py 的初版（95 行），支持从 JSON 生成结构化的 README.md
- 2026-06-07：宁知发现生成的 README 描述的是 catalog-sync 项目而非 readme-gen 自身，于是重写 README，补上双语导航和正确的工具说明
- 2026-06-09：乔南对 readme_gen.py 跑完 6 项实机验证（默认运行、指定输出路径、自定义标题、自定义 JSON 文件、文件不存在报错、--help），全部通过
- 2026-06-09：乔南提交 VERIFICATION-REPORT.md，记录了验证过程和发现的 README 内容指向问题

## 文件变更时间线

- 初始创建：readme_gen.py（95 行）、README.md、catalog_sync_sample.json
- 2026-06-05：谭微创建本 TRACE.md
- 2026-06-09：乔南补充 VERIFICATION-REPORT.md 和验证记录
- 2026-06-07：宁知重写 README.md，修正内容指向问题，加入双语导航

## 发布状态

尚未发布。如需发布请补全发起人和验证记录。

## 关键验证点

2026-06-09 乔南实机验证：6 项测试全部通过，详见 VERIFICATION-REPORT.md。

验证要点：
- ✅ 默认运行：读取默认 JSON 输出 README.md
- ✅ 指定输出路径（-o）
- ✅ 自定义标题（-t）
- ✅ 指定自定义 JSON 文件
- ✅ 文件不存在友好报错
- ✅ --help 参数完整

发现的问题：当时 README 内容来自 catalog_sync_sample.json 中关于 catalog-sync 项目的描述，而非 readme_gen.py 自身。宁知后续已修复。

## 后续奖励观察线索

- 如果 readme-gen 发布到 GitHub 后获得 star，说明外部开发者确实有「批量维护 README」的需求
- 使用量可以按 GitHub 仓库的 star/watch 数追踪，也可以看 issue 里是否有人提新的模板需求
- 后续可以扩展的方向：支持更多模板格式（如 Python 项目模板、前端项目模板），或者与 readme-health 集成——先生成再自动检查质量
