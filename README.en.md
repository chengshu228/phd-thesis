[简体中文](https://github.com/chengshu228/phd-thesis/blob/main/README.md)　|　[**English**](https://github.com/chengshu228/phd-thesis/blob/main/README.en.md)

# Machine learning for time series analysis

**Case studies in sunspots, spring discharge and earthquake forecasting**  
Doctoral dissertation by **Shu Cheng**, supervised by **Yaolin Shi** at the University of Chinese Academy of Sciences.

[Read the PDF](thesis.pdf) · [Bilingual abstract](Tex/02_abstract.tex) · [LaTeX entry point](thesis.tex) · [References](ref.bib) · [Research overview](https://chengshu228.github.io/en/projects/thesis/)

What temporal patterns in past observations carry useful information about the future? Three Earth and space science studies approach this question through periodic variability, delayed responses to rainfall and retrospective tests on rare events.

## Choose a case study

| Chapter | Research question | Code |
| --- | --- | --- |
| [3 · Sunspots](Tex/chap3_sunspot.tex) | How do counts and areas change across solar cycles and latitude bands? | [Sunspot_ANN](https://github.com/chengshu228/Sunspot_ANN/blob/main/README.en.md) |
| [4 · Longzici Spring](Tex/chap4_spring.tex) | How does the input window affect one-month-ahead discharge forecasts? | [Spring_LSTM](https://github.com/chengshu228/Spring_LSTM/blob/main/README.en.md) |
| [5 · Seismicity](Tex/chap5_seism.tex) | How can an earthquake catalogue be converted to time series and evaluated retrospectively? | [Earthquake_LSTM](https://github.com/chengshu228/Earthquake_LSTM/blob/main/README.en.md) |

For the full argument, start with the [introduction](Tex/chap1_intro.tex) and [machine learning methods](Tex/chap2_ml.tex), then read the case studies, [conclusions](Tex/chap6_conclusion.tex) and [appendix](Tex/11_appendix.tex).

## Read or compile

Open [thesis.pdf](thesis.pdf) to read the archived dissertation. The editable chapters are in [Tex](Tex/), figures in [Img](Img/) and templates and styles in [Style](Style/).

The [Windows build script](artratex.bat) defaults to XeLaTeX and calls BibTeX. Compile from the root of a working copy with Chinese fonts and the required TeX packages installed. The archive contains generated files, so keep new build output separate from the original PDF.
