`line-reader` 定位为一个 **TTS 引擎研究、测试、选型与实际使用的工作空间**。

整体目录结构

```text
line-reader/
│
├── doc/                         # 项目讨论与研究记录
│
├── benchmark/                   # 标准测试集
│   ├── texts/                   # 测试语料
│   ├── audio/                   # 各引擎生成的测试音频
│   └── results/                 # 测试结果与横向比较
│
├── engines/                     # 第三方 TTS 引擎
│
├── models/                      # 模型权重与音色资源
│
├── scripts/                     # 调用脚本、测试脚本、适配工具
│
├── input/                       # 日常使用的输入文件
│
├── output/                      # 日常使用的输出文件
│
├── .gitignore
└── README.md
```
