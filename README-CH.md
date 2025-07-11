# 日语词汇频率分析

## 概览
本仓库记录了一个小型的学术分析项目，关注日语词汇频率变化、外来词使用，以及同义词关系的历时分布。内容以 Jupyter 笔记本为主，并配有可直接用于报告的图表输出。

## 仓库结构
- `notebooks/`：分析笔记本（频率趋势、同义词分析、CHJ 历时分析）。
- `outputs/`：从笔记本导出的精选图表。
- `data/`：默认为空；下载说明见 `data/README.md`。

## 数据来源
原始数据不纳入 Git 跟踪，来源包括：
- BCCWJ 词频表（Version 1.0，CLRD）：https://clrd.ninjal.ac.jp/bccwj/freq-list.html
- CHJ 统合语彙表（2023.3，NINJAL）：https://ccd.ninjal.ac.jp/chj/update.html
- 日本语 WordNet 同义词数据库（Bond Lab）：https://github.com/bond-lab/wnja

下载步骤与文件名详见 `data/README.md`。

## 结果（精选图表）
![总体词频变化](outputs/frequency-change.png)
总体词频变化（不同语种）。

![词频占比变化](outputs/frequency-share-change.png)
词频构成随时间的变化。

![外来词 vs 汉源词（Log–Log）](outputs/loanword-vs-chinese-loglog.png)
概念层面的用量对比（对数坐标）。

![外来词 vs 汉源词频率比](outputs/loanword-vs-chinese-ratio.png)
外来词与汉源词词频比的分布。

![江户时期词汇来源占比](outputs/edo-era-lexicon-share.png)
江户时期词汇来源在词频排名中的占比。

## 复现实验
1. 按 `data/README.md` 下载数据并放入 `data/`。
2. 打开 `notebooks/` 中的笔记本（Jupyter 或 VS Code）。
3. 运行单元格，图表默认保存到 `outputs/`。

## 说明
- 部分中间表会在运行时生成（例如同义词合并表）。
- 笔记本默认从 `notebooks/` 目录运行。
