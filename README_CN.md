# ABRBench 数据集

[![Paper](https://img.shields.io/badge/Paper-IEEE%20WCNC%202026-00629B?logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/abstract/document/11555332/)
[![SABR](https://img.shields.io/badge/Method-SABR-7B1FA2)](https://github.com/luopeng69131/SABR)
[![ABR](https://img.shields.io/badge/Task-Adaptive%20Bitrate-1565C0)](https://github.com/luopeng69131/ABRBench)

**ABRBench** 是一个面向 **自适应码率 (Adaptive Bitrate, ABR)** 研究的基准数据集。它将多个公开网络 trace 集合重新组织为 **ABRBench-3G** 和 **ABRBench-4G+** 两个评测套件，并提供 train/test 划分和分布外 (out-of-distribution, OOD) trace 集。

ABRBench 被 **[SABR](https://github.com/luopeng69131/SABR)** 用于评估 ABR 策略在宽分布和未见网络条件下的稳定性、泛化能力和鲁棒性。相关论文链接：**[SABR: A Stable Adaptive Bitrate Framework Using Behavior Cloning Pretraining and Reinforcement Learning Fine-Tuning](https://ieeexplore.ieee.org/abstract/document/11555332/)**。


<!-- --- -->

## 视频介绍

- **envivio_3g**  
  - 来源于 [*hongzimao/pensieve*](https://github.com/hongzimao/pensieve) 的视频切片大小，与 `hongzimao/video_server` 中的视频一致。  
  - 用于 **ABRBench-3G**。  

- **big_buck_bunny**  
  - 由我们基于 **40 Mbps** 切割的 [*Big Buck Bunny*](https://peach.blender.org/) 视频片段。  
  - 用于 **ABRBench-4G+**。  


## Trace 数据集组织与分布

ABRBench 对多个公开 trace 数据进行了重新组织与划分（注意：这里的 trace 来源均为整理后版本，并非原始官方数据）。train的数据来源为test的汇总。


### ABRBench-3G

| Group | Trace Set      | Count | 带宽范围 (Mbps)  | Source                                                              |
| ----- | -------------- | ----- | ------------ | ------------------------------------------------------------------- |
| Train | same with test | 1828  | 0.00 – 45.38 | -                                                                   |
| Test  | FCC-16         | 69    | 0.00 – 8.95  | [comyco-lin](https://github.com/godka/comyco-lin)                   |
|       | FCC-18         | 100   | 0.00 – 41.76 | [merina](https://github.com/confiwent/merina)                       |
|       | Oboe           | 100   | 0.16 – 9.01  | [comyco-lin](https://github.com/godka/comyco-lin)                   |
|       | Puffer-21      | 100   | 0.00 – 25.14 | [merina](https://github.com/confiwent/merina)                       |
|       | Puffer-22      | 100   | 0.00 – 9.29  | [merina](https://github.com/confiwent/merina)                       |
| OOD   | HSR            | 34    | 0.00 – 44.68 | [pitree-dataset](https://github.com/newtrip-project/pitree-dataset) |

### ABRBench-4G+

| Group | Trace Set      | Count | 带宽范围 (Mbps)    | Source                                                              |
| ----- | -------------- | ----- | -------------- | ------------------------------------------------------------------- |
| Train | same with test | 262   | 0.00 – 1890.00 | -                                                                   |
| Test  | Norway 3G      | 41    | 0.11 - 7.27    | [pensieve\_retrain](https://github.com/GreenLv/pensieve_retrain)    |
|       | Lumos 4G       | 53    | 0.00 – 270.00  | [pensieve\_retrain](https://github.com/GreenLv/pensieve_retrain)    |
|       | Lumos 5G       | 37    | 0.00 – 1920.00 | [pensieve\_retrain](https://github.com/GreenLv/pensieve_retrain)    |
|       | Solis Wi-Fi    | 24    | 0.00 – 124.00  | [pensieve\_retrain](https://github.com/GreenLv/pensieve_retrain)    |
| OOD   | Ghent          | 40    | 0.00 – 110.97  | [pitree-dataset](https://github.com/newtrip-project/pitree-dataset) |
|       | Lab            | 61    | 0.16 – 175.91  | [pitree-dataset](https://github.com/newtrip-project/pitree-dataset) |




<!-- --- -->

## 数据集组织结构

ABRBench 数据集整体分为 **视频文件 (video)** 和 **网络 trace 文件 (trace)** 两个主要部分。
trace划分整体原则为：
* **训练/测试集 (Train/Test)**：每个 trace set 均包含 `train/` 和 `test/` 两个子目录；
* **分布外集合 (OOD)**：直接提供 trace 文件，不再划分 `train/test`。

```
ABRBench/
├── video/                # 视频文件目录
│   ├── big_buck_bunny/   # 4G+ 对应视频切片
│   └── envivio_3g/       # 3G 对应视频切片
│
└── trace/                # 网络 trace 目录
    ├── ABRBench-3G/      # 3G 网络子集
    │   ├── FCC-16/       # 每个 trace set 下分为 train / test
    │   │   ├── train/
    │   │   └── test/
    │   ├── FCC-18/
    │   │   ├── train/
    │   │   └── test/
    │   ├── Oboe/
    │   │   ├── train/
    │   │   └── test/
    │   ├── Puffer-21/
    │   │   ├── train/
    │   │   └── test/
    │   ├── Puffer-22/
    │   │   ├── train/
    │   │   └── test/
    │   └── HSR/          # OOD 数据集 (仅包含 trace，无 train/test 划分)
    │
    └── ABRBench-4G+/     # 4G+/5G 网络子集
        ├── Lumos4G/
        │   ├── train/
        │   └── test/
        ├── Lumos5G/
        │   ├── train/
        │   └── test/
        ├── SolisWi-Fi/
        │   ├── train/
        │   └── test/
        ├── Ghent/        # OOD 数据集 (仅包含 trace，无 train/test 划分)
        └── Lab/          # OOD 数据集 (仅包含 trace，无 train/test 划分)
```

## 引用

如果 ABRBench 或 SABR 对你的研究有帮助，请引用：

```bibtex
@inproceedings{luo2025sabr,
  title={Sabr: A stable adaptive bitrate framework using behavior cloning pretraining and reinforcement learning fine-tuning},
  author={Luo, Pengcheng and Zhao, Yunyang and Zhang, Bowen and Yang, Genke and Soong, Boon-Hee and Yuen, Chau},
  booktitle={2026 IEEE Wireless Communications and Networking Conference (WCNC)},
  pages={1--6},
  year={2026},
  organization={IEEE}
}
```

