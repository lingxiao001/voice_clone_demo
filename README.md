# AI 语音克隆课堂 — 部署指南

## 项目结构

```
voice_clone_demo/
├── frontend/
│   └── index.html          # 前端页面（可直接浏览器打开）
├── backend/
│   └── app.py              # FastAPI 后端服务
├── requirements.txt        # Python 依赖
└── README.md               # 本文件
```

## 快速开始

### 1. 环境要求

- Python 3.9+
- NVIDIA GPU（推荐 8GB+ 显存，用于语音克隆模型推理）
- CUDA 11.8+

### 2. 安装语音克隆引擎

#### 推荐方案：CosyVoice（中文效果最佳）

```bash
# 克隆 CosyVoice
git clone --recursive https://github.com/FunAudioLLM/CosyVoice.git
cd CosyVoice

# 安装依赖
pip install -r requirements.txt

# 下载预训练模型（自动下载到 pretrained_models/）
python -c "from cosyvoice.cli.cosyvoice import CosyVoice; CosyVoice('iic/CosyVoice-300M')"
```

#### 备选方案：GPT-SoVITS

```bash
git clone https://github.com/RVC-Boss/GPT-SoVITS.git
cd GPT-SoVITS
pip install -r requirements.txt

# 下载预训练模型（参考项目 README）
# 启动内置 API 服务
python api.py
```

### 3. 启动后端服务

```bash
pip install fastapi uvicorn python-multipart
cd voice_clone_demo/backend
python app.py
# 服务运行在 http://localhost:8000
```

### 4. 打开前端页面

直接在浏览器打开 `frontend/index.html`，或使用：

```bash
# 简单方式
open frontend/index.html

# 或用 Python 起一个静态服务
cd frontend && python -m http.server 3000
# 访问 http://localhost:3000
```

### 5. 使用流程

1. **上传音频**：上传 3~10 分钟老师的清晰讲话录音
2. **输入文稿**：粘贴需要朗读的讲课文稿
3. **选择引擎**：选择语音克隆引擎
4. **合成播放**：点击合成，等待几秒后即可播放

## 优化建议

### 提升克隆质量
- 参考音频越长越好（3 分钟起步，10 分钟效果更佳）
- 环境要安静，避免背景噪音
- 如果有多段录音，可以拼接后使用
- GPT-SoVITS 支持少量数据微调训练，效果最好但需要额外训练时间

### 部署优化
- 使用 GPU 加速推理（CPU 也能跑，但速度慢 10x+）
- 长文本建议分段合成后拼接，避免显存不足
- 可以用 Redis 缓存已合成的音频，避免重复计算

### 生产部署
- 前端部署到 Nginx / Vercel / Netlify
- 后端部署到带 GPU 的云服务器（如阿里云 GPU 实例、AutoDL 等）
- 添加用户认证和速率限制
# voice_clone_demo
