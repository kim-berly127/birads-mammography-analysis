# BI-RADS Risk Stratification from Mammography Reports

**English** | [中文版](#中文版)

I built this during a 2026 summer practical-training program: a pipeline that turns
free-text mammography examination reports into structured features and predicts
BI-RADS risk levels. It runs the whole chain — cleaning, exploratory analysis, Chinese
text mining, model selection, ordinal classification, class-imbalance handling, SHAP and
LIME explanation — and finishes with an interactive dashboard.

I did not want it to be another "train a classifier, report accuracy" exercise. What I
actually cared about is whether a model built on clinical report text can be trusted,
and where its decisions come from. That is why most of the notebook goes into
feature-set ablation, the ordinal structure of BI-RADS, imbalance strategies and
explanation methods instead of chasing the last point of accuracy.

## What the notebook does

Ten parts, in order:

| # | Part | What happens |
|---|---|---|
| 1 | Setup and data loading | Read the pre-processed report table |
| 2 | Cleaning and standardisation | Field standardisation, type fixing, missing values |
| 3 | Exploratory analysis | BI-RADS and risk-level distributions, breast-composition types, cross-tabs |
| 4 | Text mining and feature engineering | jieba segmentation, TF-IDF, medical entity extraction; Word2Vec (100-d), BERT (768-d) and TF-IDF (50-d) combined into seven feature sets S1–S7 and compared by 5-fold CV |
| 5 | Modelling | Eight classifiers, hyper-parameter search, probability calibration |
| 6 | Explainability | SHAP (global and local), LIME (local) |
| 7 | SHAP vs. LIME | Where the two methods agree, and where they disagree |
| 8 | Ordinal classification | XGBoost ordinal regression, cumulative-link model, ordinal-constrained random forest, against plain multiclass |
| 9 | Class imbalance | Seven strategies compared on the same split |
| 10 | Interactive dashboard | Pyecharts board with seven tabs |

## Results

| Stage | Result |
|---|---|
| Feature sets (5-fold CV) | **S5 (structured + all text features)** came out best; BERT embeddings (S6) *made it worse* — domain mismatch plus dimensionality |
| Eight classifiers, default settings | **LightGBM best — accuracy 0.682, AUC (OVR) 0.803.** Random forest 0.655 / 0.795, XGBoost 0.673 / 0.801, gradient boosting 0.673 / 0.791, KNN 0.636 / 0.759, decision tree 0.627 / 0.758, logistic regression 0.609 / 0.762, SVM 0.600 / 0.749 |
| Imbalance experiment | The **untreated baseline was the most accurate at 0.718** (weighted F1 0.718, macro F1 0.717). Cost-sensitive learning and SMOTE reached 0.709, SMOTE+Tomek 0.700, custom class weights 0.673, random undersampling 0.645 — nothing beat leaving the data alone |
| Ordinal structure (6-level target) | XGBoost ordinal regression **0.400 with MAE 0.791**, against **0.327 / MAE 1.046** for plain multiclass — honouring the ordering gains about 7 points and cuts MAE by 0.26. Cumulative link 0.391 / 0.873, ordinal-constrained forest 0.382 / 0.855, ordinal logistic 0.373 / 0.800 |
| SHAP | Top three features: **mass size, breast composition, mass margin** |
| LIME | One high-risk sample showed all top-10 features negative yet a predicted probability of 0.92. It traced back to the LIME intercept (1.19) plus hidden feature contributions (0.79) — a property of the method, not a model error |

Random forest appears twice with different scores — 0.655 in the classifier
comparison, 0.718 in the imbalance experiment. These are different setups, not the same
run: the first is the default-parameter comparison across eight algorithms, the second
is the tuned model that every resampling strategy is measured against. They should not
be compared with each other.

## Design decisions

- **BI-RADS is ordinal, so I modelled it twice.** As three risk classes it is a plain
  multiclass problem; as the six BI-RADS grades it carries order that a multiclass
  classifier throws away. Running both showed the ordering is worth roughly 7 accuracy
  points and 0.26 MAE, which is the single most useful finding in the project.
- **More text features are not automatically better.** BERT embeddings were the worst
  of the seven feature sets. With 550 samples, 768 dimensions of a general-domain
  pretrained model mostly add noise; Word2Vec at 100 dimensions generalised better.
- **No resampling strategy helped.** Every one of the six treatments lost to the
  untreated baseline on accuracy. That is a conclusion about the data: the bottleneck
  here is not class imbalance, so pushing SMOTE harder would have been wasted effort.
- **The LIME result that looked wrong was not wrong.** A sample with all negative
  feature contributions but 0.92 probability looked like a bug; it comes from how LIME
  fits a local surrogate. I kept the finding in the write-up rather than quietly
  dropping the sample.
- **The SHAP ranking hides the embedding dimensions on purpose.** The raw ranking is
  dominated by `w2v_*` vector dimensions, which have no clinical reading. The dashboard
  filters them out for display and prints how many were excluded, so the omission is
  visible rather than silent.
- **Every number in the notebook comes from code.** The model, ordinal, imbalance and
  feature-set tables are all read from result DataFrames, and the model comparison is
  exported to `results_model_comparison.csv`. Earlier drafts carried hand-typed numbers
  that drifted out of sync with the figures; that is a bug class worth designing away.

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
  birads_mammography_analysis.ipynb   the whole analysis, 65 cells
figures/
  eda/                                 data quality and distribution figures
  model/                               model, ablation, ordinal and imbalance figures
  explainability/                      SHAP and LIME figures
  interactive/                         Pyecharts dashboard and LIME HTML reports
data/
  README.md                            data contract: fields, targets, how to plug in your own table
```

## Data

The dataset comes from mammography examination reports and contains patient-level
clinical descriptions, so it cannot be distributed with the code. What I can share is
the contract: the notebook reads a single table, `result_process3_result.csv`, with
these fields.

- BI-RADS grade and risk level (the two prediction targets)
- Mass size, mass margin, calcification, lymph-node description
- Breast composition type
- The free-text imaging description, split into its breast and lesion components

Because that file is not here, the notebook stops at the first cell that reads it. Put
a table with the same schema next to the notebook and it runs end to end. `data/README.md`
documents each field and what it is used for.

## Running it

```bash
pip install pandas numpy scikit-learn xgboost lightgbm jieba wordcloud \
            shap lime pyecharts matplotlib seaborn gensim transformers
jupyter notebook notebooks/birads_mammography_analysis.ipynb
```

The first code cell creates `figures/eda`, `figures/model`, `figures/explainability` and
`figures/interactive`. Part 5 also writes `results_model_comparison.csv`, which every
later table and the dashboard read from — change a model and the numbers follow.

## Known limitations

- The test set is small, so one or two points of difference between models is noise and
  should not be read as a ranking.
- The report text is Chinese clinical prose from one source; I have not validated the
  pipeline on another institution's data.
- The ordinal experiment buys MAE, not accuracy. That is the expected trade-off when the
  metric rewards getting the distance right rather than hitting the exact class, but it
  means the two experiments are not comparable as "which model is better".
- Feature engineering and SHAP are computed on the same 550 reports, so the feature-set
  ranking carries the noise of a small sample.
- The dashboard's sample-prediction tab uses a fixed illustrative table rather than live
  predictions; it is there to show the layout.

---

Code released under the MIT License (see `LICENSE`).

---

# 中文版

这是我 2026 年暑期实训期间做的一个项目：把乳腺 X 线检查报告的自由文本转成结构化特征，预测 BI-RADS 风险等级。整条链都跑通了——数据清洗、探索性分析、中文文本挖掘、模型选择、有序分类、类别不平衡处理、SHAP 与 LIME 解释，最后落到一个交互式看板。

我不想把它做成"训一个分类器、报一个准确率"就结束的东西。我真正关心的是：一个建立在临床报告文本上的模型能不能被信任，它的判断依据从哪来。所以 notebook 的大部分篇幅花在特征集消融、BI-RADS 的序数结构、不平衡策略和解释方法上，而不是刷最后那一个百分点。

## notebook 做了什么

十个部分，按顺序：

| # | 部分 | 做了什么 |
|---|---|---|
| 1 | 环境准备与数据加载 | 读取预处理后的报告数据表 |
| 2 | 数据清洗与字段标准化 | 字段标准化、类型修正、缺失值处理 |
| 3 | 探索性数据分析 | BI-RADS 与风险等级分布、乳腺构成类型、字段交叉关系 |
| 4 | 文本挖掘与特征工程 | jieba 分词、TF-IDF、医学实体提取；Word2Vec（100 维）、BERT（768 维）、TF-IDF（50 维）组合成 S1–S7 七种特征集，5 折交叉验证对比 |
| 5 | 建模预测 | 八种分类器、超参数搜索、概率校准 |
| 6 | 模型可解释性 | SHAP（全局与局部）、LIME（局部） |
| 7 | SHAP 与 LIME 对比 | 两种方法在哪些地方一致、哪些地方给出不同答案 |
| 8 | 有序分类 | XGBoost 有序回归、累计链接模型、有序约束随机森林，与普通多分类对比 |
| 9 | 类别不平衡处理 | 七种策略在同一划分上对比 |
| 10 | 交互看板 | Pyecharts 七个选项卡 |

## 结果

| 环节 | 结果 |
|---|---|
| 特征集对比（5 折 CV） | **S5（结构化 + 全部文本特征）最优**；BERT 嵌入（S6）反而更差，是领域不匹配叠加维度灾难 |
| 八分类器（默认参数） | **LightGBM 最优：准确率 0.682，AUC（OVR）0.803。** 随机森林 0.655 / 0.795，XGBoost 0.673 / 0.801，梯度提升 0.673 / 0.791，K 近邻 0.636 / 0.759，决策树 0.627 / 0.758，逻辑回归 0.609 / 0.762，SVM 0.600 / 0.749 |
| 不平衡实验 | **无处理基线准确率最高，0.718**（加权 F1 0.718，宏 F1 0.717）。代价敏感学习与 SMOTE 均 0.709，SMOTE+Tomek 0.700，自定义权重 0.673，随机欠采样 0.645——没有一种处理超过不处理 |
| 有序分类（6 级目标） | XGBoost 有序回归 **0.400，MAE 0.791**；普通多分类仅 **0.327 / MAE 1.046**。利用 BI-RADS 的序数信息带来约 7 个百分点提升、MAE 降低 0.26。累计链接模型 0.391 / 0.873，有序约束随机森林 0.382 / 0.855，有序逻辑回归 0.373 / 0.800 |
| SHAP | 重要性前三位：**肿块大小、乳腺构成、肿块边缘** |
| LIME | 某高风险样本出现"Top10 特征全为负向、但预测概率 0.92"的表面矛盾，追查后确认由 LIME 截距（1.19）与隐藏特征贡献（0.79）共同支撑，属方法机制导致，不是模型错误 |

随机森林在两张表里数值不同——分类器对比是 0.655，不平衡实验是 0.718。这不是同一次运行：前者是八种算法在默认参数下的横向对比，后者是被所有重采样策略作为对照的调优后模型。两者不应互相比较。

## 几个设计取舍

- **BI-RADS 是有序的，所以我把目标做了两遍。** 当作三个风险等级时它是普通多分类；当作六级 BI-RADS 时它带顺序，而普通多分类会把这个信息丢掉。两遍跑下来，序数信息值约 7 个准确率点和 0.26 的 MAE——这是整个项目里最有用的一个发现。
- **文本特征不是越多越好。** BERT 嵌入在七种特征集里表现最差。550 条样本配 768 维通用领域预训练表示，大部分维度带来的是噪声；100 维的 Word2Vec 泛化得更好。
- **没有一种重采样策略有效。** 六种处理全部输给不处理的基线。这是一个关于数据的结论：这里的瓶颈不是类别不平衡，继续在 SMOTE 上调参是白费力气。
- **那个看起来算错的 LIME 结果不是错的。** "所有特征贡献为负、概率却高达 0.92"初看像 bug，实际来自 LIME 拟合局部代理模型的方式。我把这个发现留在报告里，而不是悄悄换掉那个样本。
- **SHAP 排行里刻意隐藏了嵌入维度。** 原始排行被 `w2v_*` 这类向量维度占据，它们在临床上没有对应读法。看板展示时把它们过滤掉，并打印排除了多少个，让这个取舍是可见的而不是被悄悄做掉。
- **notebook 里的每个数字都来自代码。** 模型、有序分类、不平衡、特征集四张表都从结果 DataFrame 读取，模型对比另存为 `results_model_comparison.csv`。早期版本里手打的数字会和图脱节，这一类错误值得在设计上直接消掉。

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
  birads_mammography_analysis.ipynb   全部分析，65 个单元
figures/
  eda/                                 数据质量与分布图
  model/                               模型、消融、有序分类、不平衡对比图
  explainability/                      SHAP 与 LIME 图
  interactive/                         Pyecharts 看板与 LIME 解释页面
data/
  README.md                            数据契约：字段、目标列、如何接入自己的表
```

## 数据

数据来自乳腺 X 线检查报告，包含患者层面的临床描述，所以不能随代码一起分发。我能说清楚的是这份数据契约：notebook 只读一张表 `result_process3_result.csv`，字段包括

- BI-RADS 分级与风险等级（两个预测目标）
- 肿块大小、肿块边缘、钙化、淋巴结描述
- 乳腺构成类型
- 影像描述的自由文本，按乳腺侧与病变部位拆分

因为这个文件不在这里，notebook 会在读取它的第一个单元停下。把一张同结构的表放到 notebook 同目录，整条流程就能跑通。每个字段的含义和用途写在 `data/README.md` 里。

## 运行方法

```bash
pip install pandas numpy scikit-learn xgboost lightgbm jieba wordcloud \
            shap lime pyecharts matplotlib seaborn gensim transformers
jupyter notebook notebooks/birads_mammography_analysis.ipynb
```

第一个代码单元会创建 `figures/eda`、`figures/model`、`figures/explainability`、`figures/interactive`。第 5 部分还会写出 `results_model_comparison.csv`，后面所有表和看板都从它取值——改一个模型，数字会跟着变。

## 已知局限

- 测试集规模小，模型之间一两个百分点的差距属于噪声，不该当作排序解读。
- 报告文本来自单一来源的中文临床叙述，没在其他机构的数据上验证过。
- 有序分类换来的是 MAE 而不是准确率。这是"奖励判断距离正确、而不是精确命中类别"时的预期权衡，但也意味着两个实验不能当成"哪个模型更好"来比。
- 特征工程和 SHAP 都在同样这 550 条报告上计算，特征集排序本身带着小样本的噪声。
- 看板里"样本预测"那一页用的是固定的示例表，不是实时预测，作用只是展示版式。

---

代码以 MIT 许可证发布（见 `LICENSE`）。
