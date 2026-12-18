# Awesome Bioinformatics Algorithms

这里收集生物信息学领域的常用算法。算法数据记录用途、时间/空间复杂度、年份、标签、论文和实现链接；当前收录 {{ total_algorithms }} 个算法，分为 {{ total_categories }} 类。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![CI](https://github.com/holtwood-genomics/awesome-bioinfo-algorithms/actions/workflows/ci.yml/badge.svg)](https://github.com/holtwood-genomics/awesome-bioinfo-algorithms/actions/workflows/ci.yml)
[![License: CC0 1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

## 快速开始

浏览算法时直接查看下面的分类列表。需要检索、校验或二次加工数据时，可以使用仓库自带的 CLI：

```bash
git clone https://github.com/holtwood-genomics/awesome-bioinfo-algorithms.git
cd awesome-bioinfo-algorithms

python3 -m venv .venv
source .venv/bin/activate
pip install --require-hashes -r requirements-dev.txt
pip install -e . --no-deps

python -m awesome_bioinfo validate
python -m awesome_bioinfo stats
```

## CLI

```bash
# 搜索算法
python -m awesome_bioinfo search "alignment"

# 查看算法详情
python -m awesome_bioinfo info smith-waterman

# 对比两个算法
python -m awesome_bioinfo compare smith-waterman needleman-wunsch

# 导出结构化数据
python -m awesome_bioinfo export --format json > algorithms.json
```

## 统计摘要

| 指标 | 数量 |
|---|---:|
| 算法 | {{ total_algorithms }} |
| 分类 | {{ total_categories }} |
| 标签 | {{ total_tags }} |

## 目录 <a id="目录"></a>

{{ toc }}

{{ category_overview }}

{{ featured_content }}

## 贡献

算法数据在 `data/algorithms/`，分类定义在 `data/categories.yaml`。`README.md` 由模板生成，请不要手工编辑；修改数据或模板后运行：

```bash
python -m awesome_bioinfo validate
python -m awesome_bioinfo generate
```

更多规则见 [贡献指南](CONTRIBUTING.md)。

## 引用

引用元数据见 [CITATION.cff](CITATION.cff)。

## 许可证

本项目以 [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) 发布，可以自由复制、修改、分发和用于商业用途。

## 相关项目

- [wiki-bioinfo](https://github.com/holtwood-genomics/wiki-bioinfo)：面向中文读者的生物信息学知识库
- [micos-2024](https://github.com/holtwood-genomics/micos-2024)：宏基因组分析流程
