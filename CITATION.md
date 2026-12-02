# 引用与来源

## 原论文

Yang, Y., Liao, X., Zhang, H., et al. (2026). *CoxFormer enables spatial omics inference with multimodal generative modeling*. Nature Communications. [DOI 10.1038/s41467-026-76404-8](https://doi.org/10.1038/s41467-026-76404-8)

## 官方代码与作者结果

- [CoxFormer 官方 GitHub 仓库](https://github.com/yyyancy/CoxFormer)
- [此次阅读和实验记录对应的官方提交](https://github.com/yyyancy/CoxFormer/tree/72bdce769f6eebc2e49340d10c90dcec00d14b7c)
- [作者公开结果与嵌入目录](https://huggingface.co/datasets/Yiyang817/CoxFormer-results)

## 本地实验的数据来源

- 剂量敏感性分类标签。[Genecorpus-30M 基因分类输入](https://huggingface.co/datasets/ctheodoris/Genecorpus-30M/tree/main/example_input_files/gene_classification)
- Bone Marrow 单细胞数据。[scVelo 的骨髓数据入口](https://scvelo.readthedocs.io/en/latest/scvelo.datasets.bonemarrow.html)
- HBC1 / CID4535 空间转录组切片。[Wu 等人的 Visium 数据](https://doi.org/10.5281/zenodo.4739739)

`results/` 的图表和指标由本地实验生成。基因向量 PCA 使用了作者发布的预训练向量。
