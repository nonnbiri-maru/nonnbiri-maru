# Hi, I'm Fujimaru (ふじ丸 / nonnbiri) 👋

Hardware & Local AI Content Creator / Empirical Inference Benchmarker

日本語 / [English](#english)

---

## 日本語

PCハードウェア・ローカルAIの実測検証と技術発信を行っています。GPUメモリ帯域、VRAM制約、PCIe世代別スケーリング、マルチGPU推論、ローカルモデルの量子化・高速化をテーマに、再現可能なベンチマークとOSS検証を公開していきます。

### 現在の取り組み

- **[`irodori-tts-ttnn-port`](https://github.com/nonnbiri-maru/irodori-tts-ttnn-port)**: 日本語特化TTSモデル `Aratako/Irodori-TTS-500M-v3`（Rectified Flow DiT・MIT）を Tenstorrent Blackhole（TTNN / TT-Metalium）へ移植し、Blackhole p150a マルチカード構成（1→2→4枚・QSFP-DD 800G）でスケーリング特性を検証するプロジェクト（Phase 0: ベースライン・演算監査・PCC検証基盤・CIを公開中）

### 検証・開発環境

- **Workstation**: NVIDIA GeForce RTX 5090 / 256GB DDR5 RAM
- **OS**: Ubuntu Linux
- **Focus Areas**: Local LLM / TTS Inference, Multi-GPU Scaling, Quantization, Hardware Power & Bandwidth Profiling

---

## English

I am a hardware and local AI creator focused on empirical performance benchmarking—covering GPU memory bandwidth, VRAM constraints, PCIe scaling, multi-GPU inference, and quantization.

### Current Focus

- **[`irodori-tts-ttnn-port`](https://github.com/nonnbiri-maru/irodori-tts-ttnn-port)**: Porting the Japanese TTS model `Aratako/Irodori-TTS-500M-v3` (Rectified Flow DiT, MIT License) to **Tenstorrent Blackhole (TTNN / TT-Metalium)** and benchmarking 1→2→4 card scaling on Blackhole p150a.

### Hardware Lab

- **Workstation**: NVIDIA GeForce RTX 5090, 256GB DDR5 RAM
- **OS**: Ubuntu Linux
- **Topics**: Local LLM / Speech Synthesis, Multi-GPU Systems, Quantization, Power & Throughput Profiling
