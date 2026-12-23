# 基于机器学习的时间序列分析

**以太阳黑子、泉流量和地震预报为例**  
中国科学院大学博士学位论文 · **程术** · 导师 **石耀霖院士**

[直接阅读论文 PDF](thesis.pdf) · [中英文摘要](Tex/02_abstract.tex) · [LaTeX 主文件](thesis.tex) · [参考文献](ref.bib) · [English guide](#english-guide) · [博士研究](https://chengshu228.github.io/projects/thesis/) · [Dissertation overview](https://chengshu228.github.io/en/projects/thesis/)

本文用三个地球与空间科学案例讨论同一个问题：怎样从历史观测中提取有预测价值的时间结构？三个案例分别涉及周期变化、降雨后的滞后响应，以及少量大震事件的回溯检验。

*Doctoral dissertation by **Shu Cheng**, supervised by **Yaolin Shi** at the University of Chinese Academy of Sciences. The PDF, LaTeX sources, figures and links to the case-study code are collected here.*

## 按问题阅读

| 章节 | 研究问题 | 配套代码 |
| --- | --- | --- |
| [第 3 章 · 太阳黑子](Tex/chap3_sunspot.tex) | 黑子数与面积怎样随太阳活动周期和纬度变化？ | [Sunspot_ANN](https://github.com/chengshu228/Sunspot_ANN) |
| [第 4 章 · 龙子祠泉](Tex/chap4_spring.tex) | 不同的历史窗口怎样影响泉流量预测？ | [Spring_LSTM](https://github.com/chengshu228/Spring_LSTM) |
| [第 5 章 · 地震序列](Tex/chap5_seism.tex) | 怎样用地震目录构造时序特征并检验历史表现？ | [Earthquake_LSTM](https://github.com/chengshu228/Earthquake_LSTM) |

完整阅读顺序为[绪论](Tex/chap1_intro.tex)、[机器学习方法](Tex/chap2_ml.tex)、上述三个案例、[结论](Tex/chap6_conclusion.tex)和[附录](Tex/11_appendix.tex)。

## 阅读与编译

只读论文可直接打开 [thesis.pdf](thesis.pdf)。修改排版时，正文位于 [Tex](Tex/)，插图位于 [Img](Img/)，模板与样式位于 [Style](Style/)。

[Windows 编译脚本](artratex.bat)默认选择 XeLaTeX，并调用 BibTeX。建议在工作副本中准备好支持中文的 TeX 环境、所需字体和宏包，再从项目根目录编译。仓库包含已有编译产物，请将自己的输出与原始 PDF 分开保存。

## English guide

Start with the [PDF](thesis.pdf) or the [bilingual abstract](Tex/02_abstract.tex). The three case studies connect to separate research repositories.

- **Chapter 3** · [Sunspot activity](https://github.com/chengshu228/Sunspot_ANN) covers yearly and monthly forecasts and patterns across latitude bands.
- **Chapter 4** · [Karst spring discharge](https://github.com/chengshu228/Spring_LSTM) compares input windows for one-month-ahead prediction.
- **Chapter 5** · [Earthquake catalogues](https://github.com/chengshu228/Earthquake_LSTM) examines retrospective tests on historical events.

For a local build, use a copy of the source tree with Chinese fonts and a TeX installation that includes XeLaTeX and BibTeX. Check [the build script](artratex.bat) and [document entry point](thesis.tex) before replacing any generated files. The archived PDF can be read without compiling.
