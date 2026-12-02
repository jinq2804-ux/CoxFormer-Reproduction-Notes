# 实验状态

| 实验 | 证据类型 | 实际完成范围 | 结果文件 |
| --- | --- | --- | --- |
| 实验一 · 骨髓基因嵌入与细胞聚类 | 本地真实数据 | Human CD34⁺ Bone Marrow，5,780 个细胞，10 类参考标签。完成了表达加权、UMAP 和五折 K-means 评价。 | [逐折指标](results/cell_metrics.csv) · [UMAP](results/cell_umap.png) |
| 实验二 · 骨髓细胞类型分类 | 本地真实数据 | 复用实验一的同一轮运行和划分，用 kNN 五折比较 CoxFormer 表示和 50 维 Expression PCA。 | [逐折指标](results/cell_metrics.csv) · [对照图](results/cell_baseline_comparison.png) |
| 实验三 · HBC1 留出基因表达预测 | 本地真实数据 | CID4535 的 48 spot 子集完成 CPU/MPS 试跑，192 spot 子集完成 MPS 训练与 20 个留出基因的预测。模型使用坐标和基因向量。公开指标对应 192 spot 版本。 | [主实验配置](results/training_config.json) · [逐轮 loss](results/train_loss.csv) · [逐基因指标](results/spatial_metrics.csv) |
| 实验四 · 基因向量文件检查 | 作者预训练产物、本地检查 | 读取 32,016 × 512 向量，核对内容并计算 PCA。基因向量由作者训练并发布。 | [向量摘要](results/embedding_summary.json) · [PCA](results/gene_embedding_pca.png) |
| 实验五 · 剂量敏感性分类 | 本地真实标签 | 使用 482 个匹配到向量的基因，完成 LR、SVM、RF 的分层五折分类。公开 CSV 记录本地均值和标准差。 | [本地指标](results/dosage_sensitivity_metrics.csv) |
| 实验六 · 早期空间演示和设备探针 | 本地合成功能测试 | 先用 CPU 完成 64 spot 的模拟训练和留出预测，另用合成张量确认 CPU、MPS 都能更新参数。 | [模拟输出](results/synthetic/) · [设备探针](results/device_probe.json) |

这里的状态仅对应上表六项及其运行规模。更详细的数据流和指标见[我的实验笔记](docs/CoxFormer_个人复现学习记录.md)。
