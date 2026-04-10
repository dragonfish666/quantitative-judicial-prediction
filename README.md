# quantitative-judicial-prediction
Quantitative judicial prediction for Chinese criminal cases. Machine learning analysis of sentencing patterns, currently focused on illegal drug possession using the CAIL2018 dataset.
# 量化司法预测

> 基于机器学习的中国毒品犯罪案件量刑预测与特征分析

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-In%20Progress-orange.svg)]()

---

## 项目简介

本项目运用机器学习技术对中国刑事司法数据进行量化建模，专注于**毒品类犯罪案件**的量刑预测与影响因素分析。通过对大规模真实判决数据的特征工程、模型训练与可解释性分析，本研究试图回答两个核心问题：第一，机器学习模型能在多大程度上还原中国法院对毒品犯罪的量刑逻辑；第二，哪些案件特征对最终刑期具有最强的解释力。

本项目是 **DragonLex** 法律情报平台的早期技术原型之一。DragonLex 是一家由我与合伙人共同创办的法律科技初创公司，致力于将量化方法引入跨境诉讼分析与司法预测领域。作为公司的联合创始人 (co-founder) 与核心建模工程师，我在本仓库中开发的模型与特征工程方案将作为 DragonLex 平台未来产品迭代的技术基础。

>  **当前阶段说明**：本仓库是一个早期 demo 项目，重点在于验证方法论的可行性、跑通端到端的建模流程，并为后续的产品化建模工作提供原型基础。

---

## 研究问题

### 1. 量刑预测

能否基于案件事实描述，建立机器学习模型准确预测被告刑期？

### 2. 影响因素分析

哪些因素对量刑结果有显著影响？本项目将系统性地分析以下特征的作用：

- **案件本身**：涉案毒品种类、数量、纯度、犯罪手段
- **被告背景**：年龄、性别、前科记录、是否累犯
- **量刑情节**：自首、立功、坦白、退赃等法定从轻情节
- **共犯结构**：单独作案 vs 团伙作案、主犯 vs 从犯
- **地域因素**：审理法院所在地，是否存在系统性区域差异
- **其他**：是否当庭认罪、辩护策略等

### 3. 模型可解释性

如何向法律从业者传达模型的预测逻辑与不确定性，使其成为可信赖的决策支持工具？

---

## 数据集

**来源**：CAIL2018 (China AI and Law Challenge 2018)

CAIL2018 包含约 **260 万份**中国刑事案件判决书，由中华人民共和国最高人民法院公开发布，是目前最大规模的中文法律判决预测数据集。本项目从中筛选毒品类犯罪相关案件作为研究样本。

**引用**：

> Xiao, C., Zhong, H., Guo, Z., Tu, C., Liu, Z., Sun, M., Feng, Y., Han, X., Hu, Z., Wang, H., & Xu, J. (2018). *CAIL2018: A Large-Scale Legal Dataset for Judgment Prediction*. arXiv:1807.02478.

**下载链接**：[CAIL2018_ALL_DATA.zip](https://cail.oss-cn-qingdao.aliyuncs.com/CAIL2018_ALL_DATA.zip)

---

## 方法论

| 阶段 | 内容 |
|------|------|
| **数据处理** | 案件筛选、中文分词、标签提取 |
| **特征工程** | 结构化特征 + TF-IDF / 句向量文本特征，基于互信息 (Mutual Information) 进行特征筛选 |
| **建模** | LightGBM 主模型 + SVM Baseline |
| **评估** | 时间序列划分、模型校准、SHAP 可解释性分析 |
| **对比** | 与 CAIL2018 论文中报告的基线模型对比 |

---

