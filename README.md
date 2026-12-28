# 离线录制小工具 / Offline Recorder Toolkit

一个纯前端、单文件的浏览器录制工具，断网也能用。所有录制、裁剪、截图都在本地完成，数据不离开你的设备。

A pure front-end, single-file browser recording toolkit. Works offline. All recording, trimming, and screenshots happen locally — no data leaves your device.

🔗 **在线预览 / Live Demo**: https://hezhi9.github.io/hezhi/

---

## 中文说明

### 功能

- **录屏**：录制屏幕画面，可同时叠加系统音频和麦克风音频
- **电脑音频**：只录系统正在播放的声音，输出 WebM
- **麦克风**：纯麦克风录音，支持暂停/继续
- **摄像头录像**：摄像头画面录制，可同时录麦克风，支持实时截图
- **音频裁剪**：录完后可裁掉开头/结尾，输出 WAV
- **电平预览**：录制时实时显示音频波形，一眼看出有没有录到声音
- **时长限制**：可设置最长录制秒数，到点自动停止
- **实时大小**：录制中显示已录数据量

### 使用方式

1. 下载仓库里的 HTML 文件
2. 用 Chrome 或 Edge 打开（Safari 对屏幕录制和 WebM 支持不完整）
3. 按页面上的操作说明使用

也可以直接访问 GitHub Pages 在线预览：https://hezhi9.github.io/hezhi/

### 注意事项

- 录系统音频时，必须在浏览器的共享弹窗中选择「整个屏幕」并勾选「共享系统音频」
- 录制中不要插拔耳机或切换音频输出设备，否则后续可能静音
- 录制数据保存在内存中，不下载则关闭页面即释放
- 长时间录制注意内存占用，建议分段录制

### 浏览器兼容性

| 浏览器 | 支持情况 |
|---|---|
| Chrome / Edge | 推荐，功能完整 |
| Firefox | 屏幕录制可用，系统音频支持有限 |
| Safari | 不推荐，屏幕录制和 WebM 支持不完整 |

### 技术栈

纯 HTML + CSS + JavaScript，无外部依赖，无构建步骤。使用浏览器原生 API：

- `getDisplayMedia` / `getUserMedia` / `MediaRecorder`
- `AudioContext` / `OfflineAudioContext`
- `Canvas` / `Blob` / `URL.createObjectURL`

---

## English

### Features

- **Screen recording**: Record screen with optional system audio and microphone audio
- **System audio**: Record only the computer's playback audio, output WebM
- **Microphone**: Pure microphone recording with pause/resume
- **Camera recording**: Record camera video with optional microphone, supports real-time snapshots
- **Audio trimming**: Trim the beginning/end of a recording, output WAV
- **Level preview**: Real-time audio waveform while recording, so you can tell if audio is being captured
- **Duration limit**: Set a maximum recording time, auto-stop when reached
- **Live size**: Show recorded data size while recording

### Usage

1. Download the HTML file from this repository
2. Open it in Chrome or Edge (Safari has incomplete support for screen recording and WebM)
3. Follow the on-page instructions

Or try it online via GitHub Pages: https://hezhi9.github.io/hezhi/

### Notes

- To record system audio, choose "Entire Screen" in the browser share dialog and check "Share system audio"
- Do not plug/unplug headphones or switch audio output devices during recording, or audio may become silent afterward
- Recorded data stays in memory; if not downloaded, it is released when the page closes
- For long recordings, watch memory usage and consider recording in segments

### Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge | Recommended, full features |
| Firefox | Screen recording works, limited system audio support |
| Safari | Not recommended, incomplete screen recording and WebM support |

### Tech Stack

Pure HTML + CSS + JavaScript, no external dependencies, no build step. Uses native browser APIs:

- `getDisplayMedia` / `getUserMedia` / `MediaRecorder`
- `AudioContext` / `OfflineAudioContext`
- `Canvas` / `Blob` / `URL.createObjectURL`

---

## License

MIT
