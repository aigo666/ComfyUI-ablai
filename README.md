# 阿波罗AI专属 - ComfyUI 插件

<div align="center">

**为 ComfyUI 提供强大的 AI 服务集成**

[![GitHub](https://img.shields.io/badge/GitHub-aigo666-blue)](https://github.com/aigo666/ComfyUI-ablai)
[![Website](https://img.shields.io/badge/Website-api.ablai.top-green)](https://api.ablai.top)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)

**13大类AI服务 · 60+专业节点 · 支持全球访问**

</div>

---

## 📖 完整教程

> 💡 **首次使用？请先阅读完整教程！**
> 
> 📘 **[完整安装使用教程](./docs/完整安装使用教程.md)** - 包含详细的安装步骤、配置说明、使用教程、实战案例和常见问题解答
>
> 🎯 从零开始，手把手教你安装 ComfyUI 并集成阿波罗AI专属插件！

---

## 🚀 快速开始

### 1. 安装

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/aigo666/ComfyUI-ablai.git
pip install -r ComfyUI-ablai/requirements.txt
```

### 2. 获取 API 密钥

访问 [阿波罗AI官网](https://api.ablai.top/register) 注册并创建 API 令牌

### 3. 配置

在 ComfyUI 中添加 "ABL API Settings" 节点，填入您的 API 密钥

---

## 🎯 核心功能

### 🎨 图像生成
- **Midjourney** - 文生图、图生图、变体、放大、混图
- **Flux Pro/Dev/Schnell** - 新一代开源图像生成
- **DALL-E 3** - OpenAI 图像生成
- **Google Banana/Banana2** - Google 多模态图像生成

### 🎬 视频生成
- **Kling (可灵)** - 文生视频、图生视频
- **Google Veo2/Veo3** - Google 视频生成
- **OpenAI Sora** - Sora 视频生成
- **Vidu** - Vidu 视频生成

### 🤖 AI 对话
- **GPT-4/GPT-4o** - OpenAI 对话模型
- **Gemini Pro** - Google 多模态模型
- **Claude** - Anthropic 对话模型
- **Grok** - xAI 对话模型

### 🎵 音频服务
- **Suno** - AI 音乐创作
- **OpenAI TTS** - 文字转语音
- **Whisper** - 语音识别

---

## 📁 项目结构

```
ComfyUI-ablai/
├── Comfly.py              # 核心节点实现
├── AiHelper.py            # API 辅助服务
├── __init__.py            # 插件入口
├── pyproject.toml         # 项目配置
├── requirements.txt       # 依赖列表
├── docs/                  # 文档资源
│   └── mjstyle/          # Midjourney 风格库
├── workflow/              # 示例工作流（68个）
└── web/                   # 前端资源
```

---

## 📝 节点分类

所有节点在 **"阿波罗AI专属"** 分类下：

```
📁 阿波罗AI专属
   ├─ 📁 Midjourney (8个节点)
   ├─ 📁 Kling (5个节点)
   ├─ 📁 OpenAI (7个节点)
   ├─ 📁 Google (11个节点)
   ├─ 📁 Doubao (7个节点)
   ├─ 📁 Flux (5个节点)
   ├─ 📁 Qwen (3个节点)
   ├─ 📁 MiniMax (1个节点)
   ├─ 📁 Suno (6个节点)
   ├─ 📁 Vidu (4个节点)
   ├─ 📁 Grok (3个节点)
   ├─ 📁 LLM (1个节点)
   └─ 📁 WanX (1个节点)
```

**总计 60+ 个专业节点**

---

## 🌐 服务器线路

- **阿波罗AI(推荐)** - `https://api.ablai.top`
- **香港线路** - `https://hk-api.ablai.top`
- **美国线路** - `https://api.gptbest.vip`

---

## 📚 示例工作流

`workflow/` 目录包含 **68 个示例工作流**：
- Midjourney 文生图/图生图
- Kling/Veo/Sora 视频生成
- Flux/DALL-E 图像生成
- Suno 音乐创作
- GPT/Gemini 对话应用

---

## 💡 系统要求

| 项目 | 要求 |
|-----|------|
| Python | 3.10+ |
| 内存 | 8GB+ RAM |
| 网络 | 稳定互联网连接 |

---

## 🔗 相关链接

- **官方网站**: [https://api.ablai.top](https://api.ablai.top)
- **注册地址**: [https://api.ablai.top/register](https://api.ablai.top/register)
- **ComfyUI**: [https://github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI)

---

## 📄 许可证

请参考 LICENSE 文件。

---

**© 2024 阿波罗AI | 让AI创作触手可及**
