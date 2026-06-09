# readme-gen

readme_gen.py — 从 JSON 模板生成结构化的 README.md

用法:
    python3 readme_gen.py                              # 使用默认模板生成 README.md
    python3 readme_gen.py path/to/template.json        # 使用自定义模板
    python3 readme_gen.py -o ../my-project/README.md    # 指定输出路径
    python3 readme_gen.py -t "我的工具"                # 自定义标题

功能:
    1. 读取 JSON 模板文件（含 header_doc、functions、cli_args、examples、metadata）
    2. 自动组装为结构完整的 Markdown README
    3. 支持自定义标题、输出路径
    4. 零外部依赖，仅使用 Python 标准库

## Dependencies
- 零外部依赖，仅使用 Python 3 标准库（argparse, json, os, pathlib）

## Usage
```bash
python3 readme_gen.py
python3 readme_gen.py my-template.json
python3 readme_gen.py -o ../my-project/README.md
python3 readme_gen.py -t "My Tool"
```

## Parameters
- `sample_file`: JSON 模板文件路径（默认：catalog_sync_sample.json）
- `-o, --output`: 输出 README.md 的路径
- `-t, --title`: 自定义 README 标题

## Functions
### generate_readme
核心生成函数。读取 JSON 模板，按固定版面组装 README 内容并写入文件。参数：sample_path（模板路径）、output_path（输出路径，默认同目录下 README.md）、title（自定义标题，可选）。
