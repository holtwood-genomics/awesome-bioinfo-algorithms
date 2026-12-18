# Agent Note: Simplify generated README presentation

Status: implemented

## Problem

README 早期版本把大量装饰性生成内容包在算法表格外：折叠目录、每个分类的“返回顶部”、年份徽章，以及营销式介绍和资源堆叠。维护者要求项目 README 更简洁、清晰、通畅；只改模板不够，因为其中几类装饰由 `awesome_bioinfo/readme_generator.py` 直接生成。

## Decision

生成器继续负责表格和统计等结构化内容，但不再生成折叠目录、分类内“返回顶部”链接和年份徽章。模板只保留项目用途、快速开始、CLI、统计摘要、目录、分类总览、算法表格、贡献、引用、许可证和相关项目。`README.md` 仍然必须由 `python -m awesome_bioinfo generate` 生成，不能手工编辑。

## Alternatives considered

- 保留原有装饰：与简洁清晰的文档目标冲突，也让每页重复出现低信息密度元素。
- 只改模板、不动生成器：折叠目录、返回顶部和年份徽章仍会重新出现，无法完成目标。
- 手工编辑 `README.md`：违背仓库的生成式 README 约束，会在下次生成时丢失。

## Consequences

- 页面更短，读者可以更快进入算法表格。
- 新算法和经典算法不再通过 emoji 徽章获得额外视觉强调；年份仍保留在表格列中。
- 分类页内不再提供“返回顶部”快捷链接，长表格需要读者自行使用浏览器或目录导航。

## Verification

- `python -m awesome_bioinfo generate`
- `pytest tests/test_readme_generator.py tests/test_cli.py -q`
- `ruff check awesome_bioinfo tests`
