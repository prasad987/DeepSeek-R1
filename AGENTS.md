# AGENTS.md - Agent Activity Log

This document tracks significant changes and updates made to the DeepSeek-R1 repository through automated agents and contributors.

## Overview

This repository contains the DeepSeek-R1 model series, including reasoning models trained via reinforcement learning. The project includes model weights, documentation, and evaluation benchmarks.

---

## Recent Updates

### 2025-01-26 - Initial Repository Setup
**Commit:** `ed4409d2a9ff2620d88914f3ba2ca5600bceb749`  
**Author:** stack-heap-overflow <creativex@qq.com>

#### Changes:
- **Added DeepSeek_R1.pdf** - Research paper documenting the DeepSeek-R1 model architecture, training methodology, and evaluation results
- **Added LICENSE** - MIT License allowing commercial use, modifications, and derivative works including distillation
- **Added comprehensive README.md** with:
  - Introduction to DeepSeek-R1-Zero and DeepSeek-R1 models
  - Model architecture details (671B total params, 37B activated params, 128K context length)
  - Download links for HuggingFace model checkpoints
  - Evaluation benchmarks showing competitive performance with OpenAI o1 models
  - Distilled model variants (1.5B, 7B, 8B, 14B, 32B, 70B) based on Qwen and Llama
  - Usage recommendations and deployment instructions
  - Integration guides for vLLM and SGLang
  - API access information and chat interface details
- **Added benchmark visualization** (`figures/benchmark.jpg`) showing comparative performance metrics

#### Key Features Documented:
- **DeepSeek-R1-Zero**: First model trained purely via RL without SFT, demonstrating emergent reasoning capabilities
- **DeepSeek-R1**: Enhanced model with cold-start data achieving performance comparable to OpenAI o1
- **Distilled Models**: Smaller dense models (DeepSeek-R1-Distill-Qwen-32B outperforms o1-mini)
- **Performance Highlights**:
  - AIME 2024: 79.8% pass@1
  - MATH-500: 97.3% pass@1
  - Codeforces Rating: 2029
  - LiveCodeBench: 65.9% pass@1

#### Usage Recommendations:
- Temperature: 0.5-0.7 (0.6 recommended)
- No system prompts - use user prompts only
- Mathematical problems should include step-by-step reasoning directives
- Multiple test runs recommended for reliable performance evaluation

---

## Model Architecture

- **Type:** Mixture of Experts (MoE)
- **Total Parameters:** 671B
- **Activated Parameters:** 37B
- **Context Length:** 128K tokens
- **Base Model:** DeepSeek-V3-Base
- **Training Approach:** Large-scale reinforcement learning with optional SFT stages

---

## Available Models

### Main Models:
1. **DeepSeek-R1-Zero** - Pure RL trained model
2. **DeepSeek-R1** - Enhanced with cold-start data

### Distilled Models:
1. DeepSeek-R1-Distill-Qwen-1.5B (Qwen2.5-Math-1.5B base)
2. DeepSeek-R1-Distill-Qwen-7B (Qwen2.5-Math-7B base)
3. DeepSeek-R1-Distill-Llama-8B (Llama-3.1-8B base)
4. DeepSeek-R1-Distill-Qwen-14B (Qwen2.5-14B base)
5. DeepSeek-R1-Distill-Qwen-32B (Qwen2.5-32B base)
6. DeepSeek-R1-Distill-Llama-70B (Llama-3.3-70B-Instruct base)

---

## Access Points

- **Chat Interface:** https://chat.deepseek.com (with "DeepThink" toggle)
- **API Platform:** https://platform.deepseek.com (OpenAI-compatible API)
- **Model Downloads:** HuggingFace - deepseek-ai organization
- **Paper:** Included in repository as DeepSeek_R1.pdf

---

## License

MIT License - Supports commercial use, modifications, and derivative works including distillation.

**Note:** Distilled models inherit licenses from their base models:
- Qwen-based models: Apache 2.0 License
- Llama-based models: Respective Llama licenses (3.1 or 3.3)

---

## Future Updates

This document will be updated as new commits, features, and improvements are made to the repository. Check git history for detailed commit information.

---

*Last Updated: 2025-01-26*
