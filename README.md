# BI-RADS Risk Stratification from Mammography Reports

**English** | [中文版](#中文版)

*This project was completed as the final deliverable of a summer practical-training
program (2026) and is archived here for reference.*

An end-to-end pipeline that turns free-text mammography examination reports into
structured features and predicts BI-RADS risk levels. The project covers the full
analytical chain: data cleaning, exploratory analysis, Chinese text mining, model
selection, ordinal classification, class-imbalance handling, model explainability
(SHAP and LIME), and an interactive dashboard.

The work is deliberately not "train a classifier and report accuracy". The larger part
of it asks whether a model built on clinical report text can be trusted — which is why
two thirds of the notebook is spent on feature-set ablation, ordinal structure,
imbalance strategies and explanation methods rather than on squeezing out accuracy.

## What is inside

The notebook is organised into ten parts:

| # | Part | Content |
|---|---|---|
| 1 | Data loading | Load the pre-processed report table |
| 2 | Cleaning | Field standardisation, type fixing, missing-value handling |
| 3 | EDA | BI-RADS and risk-level distributions, breast-composition types, cross-tabs |
| 4 | Text mining | jieba segmentation, TF-IDF, medical entity extraction, text statistics |
| 5 | Feature engineering | Word2Vec (100-d), BERT (768-d), TF-IDF (50-d); seven combinations S1–S7 compared by 5-fold CV |
| 6 | Modelling | Eight classifiers compared, hyper-parameter tuning, probability calibration |
| 7 | Explainability | SHAP global and local explanations, LIME local explanations |
| 8 | Ordinal classification | XGBoost ordinal regression, cumulative-link model, ordinal-constrained random forest vs. plain multiclass |
| 9 | Class imbalance | Six strategies: cost-sensitive, SMOTE, SMOTE+Tomek, custom weights, random undersampling, baseline |
| 10 | Dashboard | Pyecharts interactive board with seven tabs |

## Key results

| Stage | Result |
|---|---|
| Feature sets | **S5 (structured + all text features)** was best; BERT embeddings (S6) *reduced* performance, likely domain mismatch plus dimensionality |
| 8 classifiers, default settings | **LightGBM best — accuracy 0.682, AUC (OVR) 0.803.** Random forest 0.655 / 0.795, XGBoost 0.673 / 0.801, gradient boosting 0.673 / 0.791, KNN 0.636 / 0.759, decision tree 0.627 / 0.758, logistic regression 0.609 / 0.762, SVM 0.600 / 0.749 |
| Imbalance experiment (random forest as baseline) | The **untreated baseline was the most accurate at 0.718** (weighted F1 0.718, macro F1 0.717). Cost-sensitive learning and SMOTE reached 0.709, SMOTE+Tomek 0.700, custom class weights 0.673, random undersampling 0.645 — no resampling strategy improved on leaving the data alone |
| Ordinal structure (6-level target) | XGBoost ordinal regression reached **0.400 with MAE 0.791**, against **0.327 / MAE 1.046** for plain multiclass — using the ordering of BI-RADS gains about 7 points and cuts MAE by 0.26. Cumulative link 0.391 / 0.873, ordinal-constrained forest 0.382 / 0.855, ordinal logistic 0.373 / 0.800 |
| SHAP | Top three features: **mass size, breast composition, mass margin** |
| LIME | A high-risk sample showed all top-10 features negative yet predicted probability 0.92; traced to the LIME intercept (1.19) plus hidden feature contributions (0.79) — a mechanism artefact, not a model error |

The two random-forest numbers above (0.655 in the classifier comparison, 0.718 in the
imbalance experiment) come from two different stages: the first is the default-settings
comparison, the second is the tuned model used as the baseline for the imbalance study.
They are not the same run and should not be compared directly.

## Figures

Exploratory analysis and data quality:

![EDA overview](figures/eda/eda_overview.png)
![Missing-value heatmap](figures/eda/missing_heatmap.png)

Model comparison and ablations:

![Model comparison](figures/model/model_comparison_overview.png)
![Ordinal classification](figures/model/ordinal_classification_comparison.png)
![Imbalance strategies](figures/model/imbalance_strategy_comparison.png)

Explainability:

![SHAP summary](figures/explainability/shap_summary_plot.png)
![SHAP dependence](figures/explainability/shap_dependence_matrix.png)

Interactive outputs (download and open in a browser): the Pyecharts dashboard
`figures/interactive/birads_interactive_dashboard.html`, and LIME explanations for a
high-, medium- and low-risk report under `figures/interactive/`.

## Repository layout

```
notebooks/
  birads_mammography_analysis.ipynb   full analysis, 64 cells
figures/
  eda/                                 data quality and distribution figures
  model/                               model, ablation, ordinal and imbalance figures
  explainability/                      SHAP and LIME figures
  interactive/                         Pyecharts dashboard and LIME HTML reports
data/
  README.md                            data description (raw data is not included)
```

## Data

The raw dataset is **not** included, because it contains patient-level clinical
information and is subject to privacy and authorisation restrictions. It is a
structured table (used as `result_process3_result.csv`) derived from mammography
examination reports, with fields covering:

- BI-RADS grade and risk level (the prediction targets)
- Mass size, mass margin, calcification, lymph node description
- Breast composition type
- The free-text imaging description, split into its breast/lesion components

Because the input file is absent, running the notebook as-is will stop at the first
cell that reads the CSV. That is a data restriction, not a defect in the code. To run
it, place a table with the same schema next to the notebook.

## How to run

```bash
pip install pandas numpy scikit-learn xgboost lightgbm jieba wordcloud \
            shap lime pyecharts matplotlib seaborn gensim transformers
jupyter notebook notebooks/birads_mammography_analysis.ipynb
```

The first code cell creates `figures/eda`, `figures/model`, `figures/explainability`
and `figures/interactive`; every figure and HTML report is written there.

## Limitations

- The test set is small, so differences of one or two percentage points between models
  are within noise and should not be read as a ranking.
- Text-derived features come from Chinese clinical narratives; the pipeline has not been
  validated on data from another institution.
- The ordinal-classification experiment improves MAE much more than accuracy, which is
  the expected trade-off when the metric rewards getting the *distance* right rather
  than an exact class.
- The dashboard reads the model, ordinal and imbalance tables directly from the result
  DataFrames, so those stay in sync with the code. The S1–S7 feature-set comparison and
  the SHAP Top-15 list are still transcribed values and need manual updating.

## Not archived here

The original written internship report, the presentation slides, the demo video and the
first-half coursework assignment are not included: the report and slides carry personal
and institutional identifying information, and the video is 76 MB. Only the analysis
code, figures and this documentation are published.

---

# 中文版

*本项目为 2026 年暑期实训课程（生产实习）的结项成果，仓库用于成果存档。*

把乳腺 X 线检查报告的自由文本转成结构化特征，并预测 BI-RADS 风险等级的完整流程。覆盖数据分析的全链条：数据清洗、探索性分析、中文文本挖掘、模型选择、有序分类、类别不平衡处理、模型可解释性（SHAP 与 LIME）以及交互式看板。

这个项目刻意不做"训一个分类器、报一个准确率"的事。核心问题是一个建立在临床报告文本上的模型能不能被信任——所以 notebook 有三分之二的内容花在特征集消融、序数结构、不平衡策略和解释方法上，而不是刷准确率。

## 内容构成

notebook 分为十个部分：

| # | 部分 | 内容 |
|---|---|---|
| 1 | 数据加载 | 读取预处理后的报告数据表 |
| 2 | 数据清洗 | 字段标准化、类型修正、缺失值处理 |
| 3 | 探索性分析 | BI-RADS 与风险等级分布、乳腺构成类型、字段交叉关系 |
| 4 | 文本挖掘 | jieba 分词、TF-IDF、医学实体提取、文本统计特征 |
| 5 | 特征工程 | Word2Vec（100 维）、BERT（768 维）、TF-IDF（50 维），S1–S7 七种组合用 5 折交叉验证对比 |
| 6 | 建模预测 | 八种分类器对比、超参数调优、概率校准 |
| 7 | 可解释性 | SHAP 全局与局部解释、LIME 局部解释 |
| 8 | 有序分类 | XGBoost 有序回归、累计链接模型、有序约束随机森林，与普通多分类对比 |
| 9 | 不平衡处理 | 六种策略：代价敏感、SMOTE、SMOTE+Tomek、自定义权重、随机欠采样、基线 |
| 10 | 交互看板 | Pyecharts 七个选项卡 |

## 主要结果

| 环节 | 结果 |
|---|---|
| 特征集对比 | **S5（结构化 + 全部文本特征）最优**；BERT 嵌入（S6）反而使性能下降，推测是预训练领域不匹配加维度灾难 |
| 八分类器对比（默认参数） | **LightGBM 最优：准确率 0.682，AUC（OVR）0.803。** 随机森林 0.655 / 0.795，XGBoost 0.673 / 0.801，梯度提升 0.673 / 0.791，K 近邻 0.636 / 0.759，决策树 0.627 / 0.758，逻辑回归 0.609 / 0.762，SVM 0.600 / 0.749 |
| 不平衡实验（以随机森林为基线） | **无处理基线准确率最高，0.718**（加权 F1 0.718，宏 F1 0.717）。代价敏感学习与 SMOTE 均为 0.709，SMOTE+Tomek 0.700，自定义权重 0.673，随机欠采样 0.645——没有任何重采样策略超过不处理 |
| 有序分类（6 级有序目标） | XGBoost 有序回归 **0.400，MAE 0.791**；普通多分类仅 **0.327 / MAE 1.046**。利用 BI-RADS 的序数信息带来约 7 个百分点提升，MAE 降低 0.26。累计链接模型 0.391 / 0.873，有序约束随机森林 0.382 / 0.855，有序逻辑回归 0.373 / 0.800 |
| SHAP | 重要性前三位：**肿块大小、乳腺构成、肿块边缘** |
| LIME | 某高风险样本出现"Top10 特征全为负向、但预测概率 0.92"的表面矛盾，追查后确认由 LIME 截距（1.19）与隐藏特征贡献（0.79）共同支撑，属方法机制导致，不是模型错误 |

上表中随机森林出现两个数字（分类器对比里是 0.655，不平衡实验里是 0.718），分别来自两个阶段：前者是默认参数下的横向对比，后者是被用作不平衡研究基线的调优后模型。两者不是同一次运行，不能直接比较。

## 图表

探索性分析与数据质量：

![EDA 总览](figures/eda/eda_overview.png)
![缺失值热图](figures/eda/missing_heatmap.png)

模型对比与消融实验：

![模型对比](figures/model/model_comparison_overview.png)
![有序分类对比](figures/model/ordinal_classification_comparison.png)
![不平衡策略对比](figures/model/imbalance_strategy_comparison.png)

可解释性：

![SHAP 摘要图](figures/explainability/shap_summary_plot.png)
![SHAP 依赖矩阵](figures/explainability/shap_dependence_matrix.png)

交互式产物（下载后用浏览器打开）：Pyecharts 看板 `figures/interactive/birads_interactive_dashboard.html`，以及高、中、低三档风险样本的 LIME 解释页面。

## 目录结构

```
notebooks/
  birads_mammography_analysis.ipynb   完整分析，64 个单元
figures/
  eda/                                 数据质量与分布图
  model/                               模型、消融、有序分类、不平衡对比图
  explainability/                      SHAP 与 LIME 图
  interactive/                         Pyecharts 看板与 LIME 解释页面
data/
  README.md                            数据字段说明（原始数据未收录）
```

## 数据说明

原始数据**不在仓库中**：它包含患者层面的临床信息，受隐私与授权限制。数据是一张结构化表（notebook 中读取为 `result_process3_result.csv`），由乳腺 X 线检查报告整理而来，字段覆盖：

- BI-RADS 分级与风险等级（预测目标）
- 肿块大小、肿块边缘、钙化、淋巴结描述
- 乳腺构成类型
- 影像描述的自由文本（按乳腺侧与病变部位拆分）

因为输入文件缺失，直接运行 notebook 会在读取 CSV 的那一步停下。这是数据限制，不是代码缺陷。要运行的话，把同样字段结构的表格放到 notebook 同目录即可。

## 运行方法

```bash
pip install pandas numpy scikit-learn xgboost lightgbm jieba wordcloud \
            shap lime pyecharts matplotlib seaborn gensim transformers
jupyter notebook notebooks/birads_mammography_analysis.ipynb
```

第一个代码单元会创建 `figures/eda`、`figures/model`、`figures/explainability`、`figures/interactive` 四个目录，所有图和 HTML 报告都写入其中。

## 局限

- 测试集规模较小，模型之间一两个百分点的差异属于噪声范围，不应解读为排序。
- 文本特征来自中文临床叙述，流程没有在其他机构的数据上验证过。
- 有序分类实验提升的是 MAE 而不是准确率，这是"奖励判断距离正确、而不是精确命中类别"时的预期权衡。
- 看板中模型对比、有序分类、不平衡策略三张表已改为直接读取结果 DataFrame，会随上游自动更新；S1–S7 特征集对比与 SHAP Top15 仍是转录值，需要手动同步。

## 未收录内容

原始实习报告、汇报幻灯片、演示视频以及前半段的课程作业均未收录：报告与幻灯片含个人与机构身份信息，视频为 76 MB。本仓库只发布分析代码、图表与说明文档。

---

Code released under the MIT License (see `LICENSE`). The clinical dataset is not part
of this repository.
