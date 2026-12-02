# CoxFormer Reproduction & Learning Notes

我在学习论文 *CoxFormer enables spatial omics inference with multimodal generative modeling* 时，用发布的 512 维基因向量做了骨髓细胞分析、HBC1 空间表达预测和基因属性分类。这份仓库按我的实验报告记录六项工作，保留用来核对结果的图和指标。论文、官方代码和数据来源见[引用与来源](CITATION.md)。

## 实验一到六

| 实验 | 我做的事 | 主要结果或记录 |
| --- | --- | --- |
| 一 · 骨髓基因嵌入与细胞聚类 | 将 5,780 个细胞投影到 512 维，用 K-means 聚类并画 UMAP | 五折平均 ARI 为 0.426395，Expression PCA 为 0.471299。[UMAP](results/cell_umap.png) |
| 二 · 骨髓细胞类型分类 | 在同一批细胞、同一套五折划分上比较两种细胞表示 | CoxFormer 的 Accuracy 为 0.641869，Expression PCA 为 0.731488。[对照图](results/cell_baseline_comparison.png) |
| 三 · HBC1 留出基因表达预测 | 用 192 个 spot、180 个训练基因和 20 个留出基因，做仅坐标输入的预测 | CoxFormer-Loc 的 log1p RMSE 更低，余弦对照的 PCC 和 SSIM 更高。[空间对照图](results/spatial_gene_comparison.png) |
| 四 · 基因向量文件检查 | 读取作者发布的 32,016 × 512 向量，检查数值并画 PCA | 未发现 NaN、Inf、重复基因符号或零范数行。[PCA](results/gene_embedding_pca.png) |
| 五 · 剂量敏感性分类 | 用 482 个匹配到向量的转录因子开展五折分类 | LR、SVM 和 RF 的五折平均 AUROC 分别为 0.948736、0.955096 和 0.923595。[指标](results/dosage_sensitivity_metrics.csv) |
| 六 · 早期空间演示和设备探针 | 在 64 个合成 spot 上走通训练和预测，再用合成张量检查 CPU 和 MPS 的更新 | 合成演示得到 64 × 4 的预测。探针的两个设备都通过梯度与参数更新检查。[合成损失](results/synthetic/loss_curve.png) · [探针结果](results/device_probe.json) |

实验一和二来自同一次骨髓运行，共用[五折指标](results/cell_metrics.csv)。实验三和五也使用真实数据或标签。实验四检查的是发布向量，实验六使用合成数据。

![HBC1 同一留出基因的实测表达、模型预测与余弦对照](results/spatial_gene_comparison.png)

## 文件导航

- [我的实验笔记](docs/CoxFormer_个人复现学习记录.md)记录输入、命令、代码流程、结果和我的理解。
- [实验状态](EXPERIMENT_STATUS.md)区分真实数据实验、发布向量检查和合成功能测试。
- [结果文件](results/)包含图、指标和少量可公开的训练记录。笔记中的命令来自原实验项目。
