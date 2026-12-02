# CoxFormer 个人复现学习记录

这份笔记和我的实验报告使用同一套编号。命令、脚本名和函数名来自原实验项目。公开仓库提供核对这些运行的图、指标和配置。

## 实验一 · 骨髓基因嵌入与细胞聚类

我用 Human CD34⁺ Bone Marrow 的 h5ad 检查基因向量能否组织出细胞结构。原始矩阵有 5,780 个细胞、14,319 个基因，`obs.clusters` 的 10 类标签用于评价和给 UMAP 着色。

`bash run_reproduction.sh cell` → `scripts/cell_embedding.py` → Scanpy 归一化到 10,000、`log1p` → `select_features` 选高变基因 → 按 symbol 匹配向量 → `project` 做表达加权 → K-means 和 UMAP。

全部基因中有 12,192 个找到向量，用于画图的 1,000 个高变基因中有 858 个找到向量。我把 5,780 × 1,000 的表达矩阵乘 1,000 × 512 的向量表，再除以各细胞对应的表达量总和。未匹配的向量行填零，得到 5,780 × 512 的细胞表示。

五折评价中，我在训练折上拟合 10 群 K-means，再为验证细胞分组。表达对照用同一折的 50 维 PCA。下面是[逐折指标](../results/cell_metrics.csv)的均值。

| 细胞表示 | ARI | NMI | AMI |
| --- | ---: | ---: | ---: |
| CoxFormer | 0.426395 | 0.595136 | 0.588215 |
| Expression PCA | 0.471299 | 0.620973 | 0.614324 |

三项聚类指标都是 Expression PCA 更高。[UMAP](../results/cell_umap.png)展示全数据的细胞表示，颜色来自原始标签。聚类指标来自各验证折。

## 实验二 · 骨髓细胞类型分类

我复用实验一的 `cell_embedding.py` 和骨髓标签，在同一轮 `cell` 运行里做监督分类。用 `StratifiedKFold` 分成五折，随机种子为 42，每折 4,624 个训练细胞和 1,156 个验证细胞。每折只用训练细胞选择 1,000 个高变基因，其中 870–875 个匹配到向量。两种表示使用同一批高变基因。

CoxFormer 分支用 `project` 生成 512 维表示。表达分支用训练折拟合 50 维 PCA，再转换验证折。两支均用 `KNeighborsClassifier`（`k=5`）拟合训练标签，预测验证折。

| 细胞表示 | Accuracy | Macro F1 |
| --- | ---: | ---: |
| CoxFormer | 0.641869 | 0.706422 |
| Expression PCA | 0.731488 | 0.780378 |

表达 PCA 的准确率高约 9 个百分点。加权平均可能削弱部分标记基因的差异，这个解释还需要单独验证。[分类与聚类对照图](../results/cell_baseline_comparison.png) · [逐折指标](../results/cell_metrics.csv)

## 实验三 · HBC1 留出基因表达预测

我从 CID4535 的 Visium 数据提取计数、基因名和坐标。原始计数矩阵是 1,127 × 19,237，1,125 个 spot 在组织内，有 16,210 个基因匹配到发布向量。

- `bash run_reproduction.sh spatial-prepare` → `scripts/spatial_prepare.py` → `open_payload` 读文件，按 barcode 对齐坐标 → 拆分训练与留出基因候选池 → 归一化、`log1p` 并用 `high_variability` 筛选 → 分别保存训练和评价输入。计算归一化总量时排除留出候选列，基因向量的 scaler 只在训练基因上拟合。
- `spatial-smoke` 先在 48 个 spot 上试跑，36 个基因训练、4 个留出。CPU 和 Apple MPS 各跑两轮、八次更新，均输出 48 × 4 预测。
- `spatial-train` → `scripts/spatial_train.py` → `normalize_spatial_coords` → `CoxformerSpatialTrainer` → `FourierCoordEncoder`、`CoxformerSpatial.forward` → `weighted_huber_loss` 与 L1 项 → AdamW 更新。主实验输入是 180 × 512 的训练基因向量、180 × 192 的训练表达及 192 × 2 的坐标。一个完整 batch 输入 8 × 512，输出与标签都是 8 × 192。模型使用 location 模态。
- `spatial-predict` → `scripts/spatial_predict.py` → 加载本地训练的 checkpoint，给 `predict_gene_expression` 传入 20 × 512 的留出基因向量和原坐标 → 得到 192 × 20 的预测。真实表达单独读取，用于最终评分。余弦对照对每个目标基因使用最相近的五个训练基因，对它们的表达做加权平均。

主实验在 Apple MPS 上跑 16 轮，batch size 8，共更新 352 次。训练与保存约 12.189 秒，loss 从 0.133256 降到 0.060987。[训练配置](../results/training_config.json) · [逐轮 loss](../results/train_loss.csv) · [损失图](../results/loss_curve.png)

| 方法 | PCC | log1p RMSE | z-score RMSE | SSIM |
| --- | ---: | ---: | ---: | ---: |
| CoxFormer-Loc | 0.396805 | 0.684848 | 1.064557 | 0.336193 |
| Cosine top-5 | 0.418033 | 0.747515 | 1.040794 | 0.377248 |

CoxFormer-Loc 的 log1p 数值误差较小。余弦对照在空间相关性、标准化后的误差及向量 SSIM 上更好。这里的均值来自 20 个留出基因，我会把逐基因图和整体指标一起看。[逐基因指标](../results/spatial_metrics.csv) · [空间表达图](../results/spatial_gene_comparison.png)

## 实验四 · 基因向量文件检查

我用 `bash run_reproduction.sh embedding` 运行 `scripts/check_embedding.py`，从 `common.load_embedding` 读取作者发布的文件，并检查基因名与向量格式。两列分别是 `gene_name` 和 `Coexpress`，堆叠后是 32,016 × 512 的 float32 矩阵。向量值约为 −151.67 到 160.03，NaN、Inf、重复基因符号和零范数行均为 0。

`PCA.fit_transform` 将每个向量压成两个坐标，前两轴分别解释 7.63% 和 5.29% 的方差。我用 PCA 和复核示例基因近邻来熟悉向量。CD3D 和 CD3E 的余弦相似度约为 0.674。[检查摘要](../results/embedding_summary.json) · [PCA 图](../results/gene_embedding_pca.png)

## 实验五 · 剂量敏感性分类

我用 Genecorpus-30M 的剂量敏感标签和缓存的 Ensembl ID 到 symbol 映射，与发布的 512 维向量匹配。122 个敏感标签命中 121 个，368 个不敏感标签命中 361 个。输入分类器的是 482 × 512 矩阵。

我通过 `python outputs/reproduce_dosage.py` 运行原脚本，经 `evaluate_embeddings`、`evaluate_embedding_method` 做分层五折。在每个训练折拟合 `StandardScaler`，再比较 Logistic Regression、RBF-SVM 与 Random Forest。

| 模型 | AUROC | Accuracy | F1 |
| --- | ---: | ---: | ---: |
| Logistic Regression | 0.948736 | 0.902470 | 0.793994 |
| RBF-SVM | 0.955096 | 0.916946 | 0.831805 |
| Random Forest | 0.923595 | 0.825666 | 0.485216 |

表中是本地五折均值。和作者结果核对时，LR 和 SVM 在所显示位数内一致。RF 的 AUROC 是 0.923595，作者公布的值是 0.923878，差异原因仍待确认。SVC 的概率参数提示了版本弃用，原运行仍输出了五折结果。[本地指标及标准差](../results/dosage_sensitivity_metrics.csv)

## 实验六 · 早期空间演示和设备探针

我先从发布的向量取 40 个基因，生成 8 × 8 网格和 Poisson 模拟表达，检查空间训练和预测能否连起来。原命令为 `bash outputs/run_coxformer_demo.sh`。脚本生成计数、坐标、基因清单，再经 `spatial.cli.run_impute` 调用 `CoxformerSpatialTrainer` 和 `predict_gene_expression`。

CPU location 演示训练两轮，batch size 8，36 个基因训练、4 个留出。存下来的预测和模拟真值均为 64 × 4，列顺序一致，预测值均为有限值。旧终端记录首轮 loss 为 3.249355，整条命令约 6.644 秒，包含准备、训练与预测。[训练损失图](../results/synthetic/loss_curve.png) · [模拟预测](../results/synthetic/CoxFormer-Loc_impute.csv) · [模拟真值](../results/synthetic/groundtruth.csv)

我另用 `bash run_reproduction.sh device` 调用 `scripts/probe_device.py`。探针使用 4 × 512 的合成基因向量和 1 × 48 × 2 的坐标。CPU 和 MPS 都返回 4 × 48 的输出，梯度有限，参数发生了约 0.0001 的更新。这两次运行让我分别检查了完整 CLI 和最小训练步骤。[设备探针记录](../results/device_probe.json)
