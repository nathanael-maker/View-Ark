# AI 白板视频生成器

## 安装（一次性）
```bash
bash setup-gaokao-video.sh
cd gaokao-video
npm install
```

## 日常使用

### 1. 生成白板脚本
```bash
node scripts/generate-script.mjs "你的文案内容"
```
或者直接编辑 `src/data/script.json`。

### 2. 生成 TTS 音频
```bash
python3 minimax_tts.py 文案.txt
cp output/xxx.mp3 gaokao-video/public/
```
然后在 `script.json` 里加 `"audioFile": "xxx.mp3"`。

### 3. 预览
```bash
npm run preview
```

### 4. 渲染视频
```bash
npm run render
```
输出在 `out/video.mp4`。
