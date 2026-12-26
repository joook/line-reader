# 一、调查结论

这次调查让我发现，当前可供选择的 TTS 引擎比我们此前讨论的更加丰富。尤其值得关注的是，一些较新的模型已经在尝试解决精确时长控制、自然语言情绪控制、轻量化 CPU 推理等问题。

根据你已经确认的需求，我建议将以下项目列为优先研究对象。

| 优先级 | 引擎 | 主要应用场景 | 重点研究方向 |
|---|---|---|---|
| P0 | **Kokoro-82M v1.1-zh** | 阅读 | 轻量化、中文音色、CPU 推理 |
| P0 | **MeloTTS** | 阅读 | 中英文混读、实时性 |
| P0 | **MOSS-TTS-Nano** | 阅读 | CPU 推理、流式合成、长文本 |
| P0 | **Qwen3-TTS** | 阅读、创作 | 预设音色、自然语言指令、情绪 |
| P0 | **IndexTTS 2.5** | 创作 | 情绪控制、发音控制、角色配音 |
| P0 | **OmniVoice** | 创作 | 指定音频时长、声音设计 |
| P1 | **CosyVoice 3** | 阅读、创作 | 中文表现、发音修正、指令控制 |
| P1 | **MOSS-TTS v1.5** | 创作 | 精确停顿、时长控制、中英混读 |
| P1 | **VoxCPM2** | 创作 | 声音设计、可控声音克隆 |
| P1 | **ZipVoice** | 创作 | 双人对话、播客 |

这里的优先级表示**值得优先投入时间研究和测试的程度**。目前还没有通过实际试听确定它们的 L2、L3、L4 等级。

---

# 二、本次调查最值得关注的几个发现

## 1. 阅读场景可能完全不需要使用 GPU

此前我们比较关注你的 RTX 4060 和 8 GB 显存，但对于日常阅读，有三个值得优先测试的轻量级方案。

| 对比项 | Kokoro | MeloTTS | MOSS-TTS-Nano |
|---|---|---|---|
| 本地离线 | ✅ | ✅ | ✅ |
| CPU 推理 | 支持 | 支持 | 支持 |
| 中文 | 支持 | 支持 | 支持 |
| 英语 | 支持 | 支持 | 支持 |
| 中英文混读 | 待实测 | 官方明确支持 | 待实测 |
| 预设音色 | 丰富 | 支持 | 支持 |
| 模型规模 | 82M | 本轮未核实 | 约 100M |
| 主要优势 | 轻量、音色选择多 | 混读能力 | 新型轻量化生成方案 |

其中：

- [Kokoro 中文版](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh)通过 sherpa-onnx 提供了包含 103 个说话人 ID 的中英模型包，还有 INT8 量化版本。[模型列表及下载说明](https://k2-fsa.github.io/sherpa/onnx/tts/pretrained_models/kokoro.html)
- [MeloTTS](https://github.com/myshell-ai/MeloTTS) 官方特别说明中文说话人支持中英文混读，并具备 CPU 实时推理能力。
- [MOSS-TTS-Nano](https://github.com/OpenMOSS/MOSS-TTS-Nano) 官方推荐使用 ONNX CPU 版本，支持内置声音及流式解码，推理时无须依赖 PyTorch。

对于你的 i9-14900HX，这三个项目都值得实际尝试。

如果其中一个能够达到你要求的 L2～L3 听感，那么日常阅读就有机会采用这样的方案：

```text
                日常阅读
                   │
                   ▼
             轻量级 TTS
                   │
                   ▼
               CPU 推理
                   │
                   ▼
                音频输出

       GPU 可以继续用于其他工作
```

这对于你一边使用 Codex、一边阅读技术资料或者运行其他 AI 工具的场景尤其有价值。

## 2. Qwen3-TTS 可能同时覆盖阅读和创作

GitHub：[QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)

我认为这是本轮最值得系统研究的模型家族之一。

它提供了不同用途的模型版本。

| 模型 | 主要能力 | 潜在用途 |
|---|---|---|
| 0.6B CustomVoice | 9 种预设音色 | 日常阅读 |
| 1.7B CustomVoice | 预设音色、自然语言指令控制 | 视频配音 |
| 0.6B Base | 参考声音克隆 | 轻量化个性语音 |
| 1.7B Base | 参考声音克隆 | 创作配音 |
| 1.7B VoiceDesign | 根据文字描述设计声音 | 创建角色音色 |

来源：[Qwen3-TTS 官方模型说明](https://github.com/QwenLM/Qwen3-TTS)

这里有一个容易忽略的细节。

我进一步核对了它的[官方推理源码](https://github.com/QwenLM/Qwen3-TTS/blob/main/qwen_tts/inference/qwen3_tts_model.py)，发现 0.6B CustomVoice 虽然与 1.7B 共享相似的调用接口，但会忽略 `instruct` 指令。

因此，两个版本适合分别测试。

```text
                   Qwen3-TTS
                       │
           ┌───────────┴───────────┐
           ▼                       ▼
        0.6B 版本                1.7B 版本
           │                       │
           ▼                       ▼
         日常阅读                 内容创作
       关注推理效率              关注表达质量
```

如果两个版本的实际听感和运行效率都符合预期，我们甚至有机会使用同一个模型家族满足两个场景。

至于 1.7B 版本能否在你的 8 GB 显存环境中稳定运行，还需要实际测试。

## 3. OmniVoice 是一个值得特别关注的新候选

GitHub：[k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice)

这个项目值得关注的原因是，它直接提供了你在创作场景中明确要求的一项能力。

**指定生成音频的时长。**

其接口支持类似下面的调用方式：

```python
audio = model.generate(
    text="今天我们来介绍一个非常有趣的开源项目。",
    duration=3.5
)
```

根据[官方生成参数文档](https://github.com/k2-fsa/OmniVoice/blob/master/docs/generation-parameters.md)，`duration` 可以直接指定秒数，并且优先于语速参数。

官方文档还提醒，默认后处理可能裁掉尾部静音，使实际输出略短于目标时长。如果需要严格匹配，可以关闭相关后处理。

这一功能对于你此前的字幕生成项目具有很高的研究价值。

```text
             已有 SRT 字幕文件
                     │
                     ▼
              提取文字与时间轴
                     │
                     ▼
            计算每条字幕持续时间
                     │
                     ▼
                 OmniVoice
            指定每条音频的时长
                     │
                     ▼
               按时间轴排列
                     │
                     ▼
                 视频配音
```

当然，我们还需要测试一个重要问题：当文本较长而指定时间较短时，它能否保持发音完整和听感自然。

仅仅生成一个长度恰好为 3.5 秒的文件还不够。

## 4. IndexTTS 2.5 与我们之前了解的情况有所不同

GitHub：[index-tts/index-tts](https://github.com/index-tts/index-tts)

这个项目此前一直是我认为值得重点关注的视频配音候选。

其 2.5 版本提供了：

- 情绪控制。
- 情绪向量控制。
- 情绪文本控制。
- 中文拼音发音控制。
- 英文音素控制。
- 相对时长控制。
- 跨语言声音复现。

但需要注意，它公开的 `duration_factor` 是 **0.5～2.0 倍的相对时长控制**。而此前 IndexTTS 2 的发布记录也明确说明，当时尚未开放论文中的精准时长控制功能。[官方版本记录](https://github.com/index-tts/index-tts)

这使我们能够区分三种不同的控制方式。

| 控制方式 | 示例 |
|---|---|
| 语速控制 | 以正常语速的 1.2 倍朗读 |
| 相对时长控制 | 将自然生成时长调整至原来的 0.8 倍 |
| 绝对时长控制 | 将这句话控制在 3.5 秒内 |

对于已经存在视频时间轴的配音工作，第三种方式最直接。

对于没有严格时间轴要求的情绪配音，IndexTTS 仍然非常值得测试。

## 5. MOSS-TTS 系列可能是一个被我们低估的候选

GitHub：[OpenMOSS/MOSS-TTS](https://github.com/OpenMOSS/MOSS-TTS)

这是本次扩大调查范围后发现的一个值得关注的模型家族。

它覆盖了多种不同用途。

| 模型 | 侧重点 |
|---|---|
| MOSS-TTS-Nano | 轻量化、本地 CPU |
| MOSS-TTS v1.5 | 长文本、语音质量、时长控制 |
| MOSS-TTS-Realtime | 实时语音 |
| MOSS-TTSD | 多人对话 |
| MOSS-VoiceGenerator | 声音设计 |

其中，[MOSS-TTS v1.5 的模型说明](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-v1.5)明确提到了：

- 中英文等语言的混合表达。
- 长文本合成。
- 音频 token 级别的时长控制。
- 拼音和 IPA 发音控制。
- 显式停顿控制。

例如，它支持在文本中使用这样的标记。

```text
请记住这个数字。[pause 0.8s]我们稍后会用到它。
```

它同时覆盖了你关心的精确停顿、时长控制、自定义发音以及混读能力。

需要进一步研究的是不同版本的硬件需求。虽然官方仓库提到过针对 8 GB GPU 的推理优化，但不能直接认定所有版本都能在你的电脑上运行。

---

# 三、其他值得保留的候选项目

| 项目 | 值得关注的能力 | 暂时降低优先级的原因 |
|---|---|---|
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | 简洁、轻量、离线 | 需要进一步验证中文音色的英文混读表现 |
| [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) | 中文发音、指令控制、发音修正 | 需要评估具体模型和部署复杂度 |
| [VoxCPM](https://github.com/OpenBMB/VoxCPM) | 声音设计、声音克隆 | VoxCPM2 官方参考显存约 8 GB，本机余量有限 |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) | 个人音色、角色定制 | 声音克隆属于你的加分项 |
| [ZipVoice](https://github.com/k2-fsa/ZipVoice) | 中英文、双人对白 | 更适合后续专项研究播客 |
| [Confucius4-TTS](https://github.com/netease-youdao/Confucius4-TTS) | 跨语言音色保持 | 需要进一步验证句内混读 |
| [F5-TTS](https://github.com/SWivid/F5-TTS) | 参考音色合成 | 官方预训练模型存在非商业许可限制 |
| [Fish Speech](https://github.com/fishaudio/fish-speech) | 情绪表达、多角色、局部编辑 | 模型规模及使用许可需要单独评估 |
| [Step-Audio-EditX](https://github.com/stepfun-ai/Step-Audio-EditX) | 编辑已有声音的情绪和表达 | 属于进一步的创作增强能力 |

此外，还有一个知名项目 [Microsoft VibeVoice](https://github.com/microsoft/VibeVoice)。它原本在长篇多人播客方面很有吸引力，但微软官方仓库已经移除了对应的长篇 TTS 代码，并将相关模型标记为停用，因此本轮不将其作为主要部署候选。

---

# 四、在线付费服务也值得保留

按照你的要求，阅读尽量免费，创作可以为明显更好的质量付费。

我建议至少保留以下四个在线方案作为对照。

| 服务 | 研究价值 |
|---|---|
| [edge-tts](https://github.com/rany2/edge-tts) | 快速建立在线朗读听感基准 |
| [阿里云 CosyVoice 3.5 Plus](https://help.aliyun.com/zh/model-studio/cosyvoice-v3-5-plus) | 中文语音、字级时间戳、合成成本 |
| [Microsoft Azure Speech](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-synthesis-markup-voice) | SSML、多音色、停顿、时长控制 |
| [MiniMax](https://platform.minimax.io/docs/api-reference/speech-t2a-http) | 配音表现、音色、音调及发音控制 |

其中有两个发现值得注意。

### 付费 TTS 的实际成本可能没有想象中高

例如，根据阿里云当前公开的[CosyVoice 3.5 Plus 北京地域价格](https://help.aliyun.com/zh/model-studio/cosyvoice-v3-5-plus)，语音合成为每万字符 1.5 元。

按这个价格估算：

| 计费字符数 | 单次生成费用 |
|---:|---:|
| 1,000 | ¥0.15 |
| 5,000 | ¥0.75 |
| 10,000 | ¥1.50 |
| 50,000 | ¥7.50 |
| 100,000 | ¥15.00 |
| 300,000 | ¥45.00 |

以上为单纯的语音合成费用估算，不包含反复生成、声音定制及其他服务费用。

这意味着如果你主要制作短视频或者教程，即使最终选择付费服务，实际费用也可能处于非常容易接受的范围。

### 有些云端服务已经具备字幕同步相关能力

例如：

- 阿里云 CosyVoice 的部分模型及音色可以在流式输出时提供[字级时间戳](https://help.aliyun.com/zh/model-studio/cosyvoice-client-events)。
- Azure Speech 提供[目标音频时长控制](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-synthesis-markup-voice)以及[单词边界事件](https://learn.microsoft.com/en-us/dotnet/api/microsoft.cognitiveservices.speech.speechsynthesiswordboundaryeventargs?view=azure-dotnet)。

因此，付费服务的价值还可以包含减少后期制作的工作量。

---

# 五、一个与现有工程高度相关的发现

## Qwen3-ForcedAligner

GitHub：[QwenLM/Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR)

这个项目中的 ForcedAligner 是一个语音与文字强制对齐模型。

它的输入和输出关系非常有意思。

```text
ASR
音频 ─────────────────▶ 文字

TTS
文字 ─────────────────▶ 音频

Forced Alignment
音频 + 已知文字 ───────▶ 文字对应的时间戳
```

这恰好能够补充许多 TTS 引擎缺失的能力。

官方发布的 Qwen3-ForcedAligner-0.6B 支持中文、英文等 11 种语言，可以预测指定文字单位对应的时间位置，单次音频最长为 5 分钟。[官方模型说明](https://github.com/QwenLM/Qwen3-ASR)

如果将来你要制作视频，完全可以采用下面的组合。

```text
                   视频台词
                      │
                      ▼
                  TTS 引擎
                      │
                      ▼
                生成配音音频
                      │
                      ▼
              调整语速、时长、停顿
                      │
                      ▼
            Qwen3-ForcedAligner
                      │
                      ▼
               生成字词时间戳
                      │
                      ▼
                 SRT / ASS
```

这也进一步印证了你之前提出的选型原则：允许通过不同工具的组合获得最终能力。

以后即使某个引擎没有原生时间戳输出，只要声音质量足够优秀，我们依然可以考虑使用它。

---

# 六、针对你的电脑，我建议的实际测试顺序

经过这轮调查，我认为没有必要一次性安装所有候选模型。可以通过几轮有针对性的对照测试，逐步减少候选数量。

| 测试轮次 | 测试对象 | 主要回答的问题 |
|---|---|---|
| 第一轮 | Kokoro、MeloTTS | 轻量级 CPU 模型能否满足日常阅读？ |
| 第二轮 | MOSS-TTS-Nano、Qwen3-TTS 0.6B | 更复杂的模型能否明显改善阅读体验？ |
| 第三轮 | Qwen3-TTS 1.7B、IndexTTS 2.5 | 本地 GPU 能否达到专业配音级别？ |
| 第四轮 | OmniVoice、MOSS-TTS v1.5 | 能否实现高质量的时间轴配音？ |
| 第五轮 | CosyVoice、VoxCPM 等 | 是否存在表现更好的本地替代方案？ |
| 第六轮 | 本地优胜者与在线服务 | 是否值得为更好的效果付费？ |

每一轮都可以根据上一轮的结果决定是否继续。

测试时建议统一记录：

- 原始测试文本及规范化后的文本。
- 实际生成的音频样本。
- 首段音频等待时间。
- 总生成时间。
- 音频时长。
- CPU、内存、GPU、显存占用。
- 离线运行能力。
- 中英文混读错误。
- 漏读、重复、停顿和音色漂移。
- 主观听感及返工次数。

例如，统一使用这段技术类文本测试混读：

> 我在 Windows 11 上使用 Python 3.12 开发了一个 CLI 工具，通过 API 调用语音合成模型，再利用 FFmpeg 将 48kHz 的 WAV 文件转换为 128kbps 的 MP3 文件。整个过程耗时 3.5 秒，GPU 使用率达到 85%，显存占用约为 4.2 GB。

这个测试能够同时暴露中英文切换、版本号、缩写、数字、小数、单位等多方面的问题。

---

# 七、我目前的建议

如果现在让我选择第一批真正值得安装和体验的项目，我会选以下五个。

| 引擎 | 在我们工作流程中的预期角色 |
|---|---|
| **Kokoro** | 日常阅读的轻量级基准 |
| **MeloTTS** | 中英文混读的对照基准 |
| **Qwen3-TTS** | 阅读和创作的综合候选 |
| **IndexTTS 2.5** | 专业配音与情绪表达候选 |
| **OmniVoice** | 精确时长控制与字幕配音候选 |

其中，我建议**首先从 Kokoro 开始**。

原因是它体积小、具有现成的 CPU 推理方案、可选择的音色较多，适合用较低的试验成本建立我们自己的听感和性能基准。随后再通过其他模型判断，为了获得更好的语音效果，是否值得付出更多算力和部署成本。

**目前尚未安装任何引擎、下载模型、修改系统环境或产生付费调用。** 所有有关语音自然度、实际性能及本机显存适配性的判断，都保留到实际测试阶段验证。
