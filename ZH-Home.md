# KPolaris 中文手册

[English manual](https://github.com/zelinzh/KPolaris/wiki/Home)

中文说明与英文手册分开维护，命令均从源码目录运行；参数名称和文件格式相同。

首次使用可先运行不需要模拟数据的 M87* 示例；已有 GRMHD 数据时，从输入指南
选择对应 reader，再设定物理单位和相机。生成时间序列则继续阅读慢光与批处理。
首次 CUDA 编译可能需要数十分钟，请按需构建并复用生成的程序。

- [安装、输入和成像](https://github.com/zelinzh/KPolaris/wiki/ZH-Image-workflows)
- [M87* 首次成图示例](https://github.com/zelinzh/KPolaris/wiki/ZH-First-image)
- [参数设定与模板注释](https://github.com/zelinzh/KPolaris/wiki/ZH-Parameter-reference)
- [相机、图像方向与偏振约定](https://github.com/zelinzh/KPolaris/wiki/ZH-Polarization-conventions)
- [物理诊断、参数响应与发射区域选择](https://github.com/zelinzh/KPolaris/wiki/ZH-Physical-diagnostics)
- [慢光、批处理和 DDC](https://github.com/zelinzh/KPolaris/wiki/ZH-Slow-light)

以下详细参考使用英文：

- [命令行辅助工具及全部子命令](https://github.com/zelinzh/KPolaris/wiki/Command-line-helper)
- [完整参数参考：含义、单位、默认值和适用范围](https://github.com/zelinzh/KPolaris/wiki/Parameter-reference)
- [安装与环境配置](https://github.com/zelinzh/KPolaris/wiki/Installation)
- [绘图工具](https://github.com/zelinzh/KPolaris/wiki/Plotting)
- [电子分布与辐射系数](https://github.com/zelinzh/KPolaris/wiki/Electron-distributions)
- [HDF5 字段和单位](https://github.com/zelinzh/KPolaris/wiki/HDF5-format)

参数模板不是任意 GRMHD 数据的通用物理设定。运行前应核对坐标、质量单位、
电子温度处方与相机，使用结果前检查光线完成状态及目标观测量的收敛性。

## 引用

在研究中使用 KPolaris 时，请引用 Zhang 和 Chen（2026）的论文
[arXiv:2609.26298](https://arxiv.org/abs/2609.26298)，以及所使用的软件版本。
v0.1.0 的版本 DOI：
[10.5281/zenodo.22879728](https://doi.org/10.5281/zenodo.22879728)。
作者和软件信息见 [CITATION.cff](https://github.com/zelinzh/KPolaris/blob/main/CITATION.cff)。
[所有版本的总 DOI](https://doi.org/10.5281/zenodo.22879727)用于指代持续维护的软件。
论文和软件的 BibTeX 条目见[仓库引用部分](https://github.com/zelinzh/KPolaris/blob/main/README_zh.md#引用)。
