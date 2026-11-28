# yinxinag
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HU-044 立体声蓝牙音箱｜双通道音频分析仪 · 演示版</title>
<style>
:root {
  --blue-deep: #050f2b;
  --blue-light: #8ed8ff;
  --accent-yellow: #eaff44;
  --white-soft: #f0f7ff;
  --card-bg: rgba(14, 26, 60, 0.62);
  --card-border: rgba(142, 216, 255, 0.16);
  --shadow-soft: 0 12px 40px rgba(0, 40, 120, 0.25);
  --radius-sm: 8px;
  --radius-md: 14px;
  --radius-lg: 20px;
  --transition: all 0.24s ease;
  --green: #34c759;
  --orange: #ff9500;
  --red: #ff6b6b;
}
* { box-sizing: border-box; margin: 0; padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Consolas", "Microsoft YaHei", monospace; }
body {
  min-height: 100vh;
  background: linear-gradient(180deg, #03091b 0%, #0a245e 50%, #1b74d8 100%);
  color: var(--white-soft);
  padding: 20px; overflow-x: hidden; position: relative;
}
#halftoneBg { position: fixed; inset: 0; z-index: 0; pointer-events: none; }
.container {
  max-width: 1460px; margin: 0 auto; position: relative; z-index: 2;
  display: grid; gap: 18px;
  grid-template-columns: 1fr 1fr;
  grid-template-areas:
    "header header"
    "music music"
    "alarm alarm"
    "waveL waveR"
    "spec spec"
    "info ctrl";
}
.header {
  grid-area: header; display: flex; align-items: center; justify-content: space-between;
  gap: 20px; padding: 20px 24px; border-radius: var(--radius-lg);
  background: var(--card-bg); backdrop-filter: blur(14px);
  border: 1px solid var(--card-border); box-shadow: var(--shadow-soft);
}
.header-left h2 { font-size: 22px; font-weight: 600; letter-spacing: 0.5px; margin-bottom: 7px; }
.header-desc { font-size: 13px; color: rgba(200,230,255,0.7); }
.led-row { display: flex; gap: 18px; align-items: center; flex-wrap: wrap; }
.led-item { display: inline-flex; align-items: center; gap: 7px; font-size: 13px; color: rgba(200,230,255,0.7); }
.led-dot { width: 11px; height: 11px; border-radius: 50%; transition: var(--transition); }
.led-off { background: #2c3b5c; box-shadow: none; }
.led-run { background: var(--blue-light); box-shadow: 0 0 10px var(--blue-light); }
.led-rec { background: var(--accent-yellow); box-shadow: 0 0 10px var(--accent-yellow); }
.led-speech { background: #72e0ff; box-shadow: 0 0 10px #72e0ff; }
.led-gesture { background: #a78bfa; box-shadow: 0 0 10px #a78bfa; }
.led-alarm { background: var(--red); box-shadow: 0 0 10px var(--red); }
.led-err { background: var(--orange); box-shadow: 0 0 10px var(--orange); }

.card {
  border-radius: var(--radius-md); padding: 18px; background: var(--card-bg);
  backdrop-filter: blur(12px); border: 1px solid var(--card-border);
  box-shadow: var(--shadow-soft); position: relative; overflow: hidden;
}
.card h3 { font-size: 16px; font-weight: 500; margin-bottom: 14px; color: var(--blue-light); display: flex; align-items: center; gap: 7px; }
#musicCard { grid-area: music; }
#alarmCard { grid-area: alarm; }
#waveL { grid-area: waveL; }
#waveR { grid-area: waveR; }
#spec { grid-area: spec; }
#info { grid-area: info; }
#ctrl { grid-area: ctrl; }
canvas { width: 100%; background: rgba(6,16,40,0.45); border-radius: var(--radius-sm); display: block; }

.ctrl-group { display: flex; flex-wrap: wrap; gap: 11px; margin: 14px 0; }
.btn { padding: 10px 15px; border-radius: 10px; font-size: 13px; font-weight: 500; border: none; cursor: pointer; transition: var(--transition); }
.btn-primary { background: rgba(142,216,255,0.12); color: var(--blue-light); border: 1px solid rgba(142,216,255,0.32); }
.btn-primary:hover { background: rgba(142,216,255,0.22); transform: translateY(-1px); }
.btn-fill { background: var(--accent-yellow); color: #050f2b; }
.btn-fill:hover { filter: brightness(1.08); transform: translateY(-1px); }
.btn-danger { background: rgba(255,107,107,0.16); color: var(--red); border: 1px solid rgba(255,107,107,0.35); }
.btn:disabled { opacity: 0.36; cursor: not-allowed; transform: none; }

.slider-row { margin: 16px 0; display: flex; flex-direction: column; gap: 9px; }
.slider-wrap { display: flex; align-items: center; gap: 11px; }
.slider-wrap label { font-size: 13px; color: rgba(200,230,255,0.7); min-width: 82px; }
.slider-wrap span { min-width: 54px; font-family: Consolas; color: var(--blue-light); }
input[type="range"] { flex: 1; height: 7px; -webkit-appearance: none; background: rgba(142,216,255,0.14); border-radius: 999px; outline: none; }
input[type="range"]::-webkit-slider-thumb { -webkit-appearance: none; width: 15px; height: 15px; border-radius: 50%; background: var(--blue-light); box-shadow: 0 0 7px rgba(142,216,255,0.4); }
input[type="time"], input[type="number"] {
  background: rgba(6,16,40,0.5); border: 1px solid rgba(142,216,255,0.25);
  color: var(--white-soft); border-radius: 8px; padding: 8px 10px; font-family: Consolas; font-size: 13px;
}

.data-panel { font-size: 13px; line-height: 1.8; font-family: Consolas, monospace; padding: 12px; background: rgba(0,0,0,0.22); border-radius: var(--radius-sm); }
.ok { color: var(--green); } .warn { color: var(--orange); } .err { color: var(--red); }
.subtitle-box { margin-top: 16px; padding: 13px; border: 1px dashed rgba(142,216,255,0.2); border-radius: var(--radius-sm); min-height: 80px; max-height: 150px; overflow-y: auto; font-size: 14px; background: rgba(0,0,0,0.14); }
.gesture-preview { width: 100%; height: 170px; background: #000512; border-radius: var(--radius-sm); object-fit: cover; margin-top: 11px; border: 1px solid rgba(142,216,255,0.18); }
.gesture-tip { font-size: 12px; margin-top: 7px; color: rgba(180,210,240,0.55); line-height: 1.7; }

.toast-container { position: fixed; bottom: 26px; left: 50%; transform: translateX(-50%); display: flex; flex-direction: column; gap: 9px; z-index: 9999; pointer-events: none; }
.toast { padding: 11px 18px; border-radius: 12px; background: rgba(10,20,45,0.92); backdrop-filter: blur(12px); border: 1px solid rgba(142,216,255,0.35); font-size: 13px; animation: toastIn 0.28s ease; }
@keyframes toastIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

.mode-tabs { display: flex; gap: 8px; margin: 4px 0 12px; }
.mode-tab { padding: 7px 14px; border-radius: 999px; font-size: 12px; cursor: pointer; background: rgba(142,216,255,0.08); color: rgba(200,230,255,0.6); border: 1px solid transparent; transition: var(--transition); }
.mode-tab.active { background: rgba(142,216,255,0.18); color: var(--blue-light); border-color: rgba(142,216,255,0.35); }

.music-top { display: flex; align-items: center; gap: 14px; flex-wrap: wrap; }
.music-track { flex: 1; min-width: 220px; display: flex; flex-direction: column; gap: 6px; }
.track-name { font-size: 14px; font-weight: 500; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.progress-wrap { display: flex; align-items: center; gap: 10px; }
.progress-time { font-size: 12px; font-family: Consolas; color: var(--blue-light); min-width: 42px; text-align: center; }

.alarm-row { display: flex; align-items: center; gap: 14px; flex-wrap: wrap; }
.alarm-clock { font-family: Consolas; font-size: 22px; color: var(--accent-yellow); min-width: 110px; text-align: center; }
.status-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px,1fr)); gap: 10px; margin-top: 12px; }
.status-item { padding: 10px 12px; border-radius: var(--radius-sm); background: rgba(0,0,0,0.18); font-size: 12px; }
.status-item .label { color: rgba(200,230,255,0.6); margin-bottom: 4px; }
.status-item .val { font-family: Consolas; }

@media (max-width: 920px) {
  .container { grid-template-columns: 1fr; grid-template-areas: "header" "music" "alarm" "waveL" "waveR" "spec" "info" "ctrl"; }
  .header { flex-direction: column; align-items: flex-start; }
}
</style>
</head>
<body>
<canvas id="halftoneBg"></canvas>

<div class="container">
  <!-- 顶部：标题 + 全局状态灯 -->
  <div class="header">
    <div class="header-left">
      <h2>HU-044 立体声蓝牙音箱 双通道分析仪</h2>
      <div class="header-desc">频响 100Hz~20kHz｜分离度 / 均衡调试｜本地音乐分析｜字幕 · 手势 · 闹钟</div>
    </div>
    <div class="led-row">
      <div class="led-item"><span class="led-dot led-off" id="ledStatus"></span>采集</div>
      <div class="led-item"><span class="led-dot led-off" id="ledRec"></span>录音</div>
      <div class="led-item"><span class="led-dot led-off" id="ledSpeech"></span>字幕</div>
      <div class="led-item"><span class="led-dot led-off" id="ledGesture"></span>手势</div>
      <div class="led-item"><span class="led-dot led-off" id="ledAlarm"></span>闹钟</div>
    </div>
  </div>

  <!-- 本地音乐导入与播放 -->
  <div class="card" id="musicCard">
    <h3>🎵 本地音乐播放 / 导入分析</h3>
    <div class="mode-tabs">
      <div class="mode-tab active" id="tabMic">麦克风拾音模式</div>
      <div class="mode-tab" id="tabMusic">本地音乐模式</div>
    </div>
    <div class="music-top">
      <button class="btn btn-fill" id="btnImport">导入音乐文件</button>
      <button class="btn btn-primary" id="btnPlayMusic" disabled>播放 / 暂停</button>
      <button class="btn btn-primary" id="btnStopMusic" disabled>停止</button>
      <div class="music-track">
        <div class="track-name" id="trackName">未导入音频文件（支持 mp3 / wav / ogg / flac / m4a）</div>
        <div class="progress-wrap">
          <span class="progress-time" id="curTime">0:00</span>
          <input type="range" id="musicProgress" min="0" max="1000" value="0">
          <span class="progress-time" id="totalTime">0:00</span>
        </div>
      </div>
      <div class="slider-wrap" style="min-width:150px;">
        <label>音量</label>
        <input type="range" id="musicVolume" min="0" max="100" value="80">
      </div>
    </div>
    <input type="file" id="fileInput" accept="audio/*" hidden>
    <audio id="musicAudio" crossorigin="anonymous"></audio>
  </div>

  <!-- 定时闹钟（新增） -->
  <div class="card" id="alarmCard">
    <h3>⏰ 定时闹钟（到点自动播放音乐）</h3>
    <div class="alarm-row">
      <div class="mode-tabs" style="margin:0;">
        <div class="mode-tab active" id="alarmModeTime">定点时间</div>
        <div class="mode-tab" id="alarmModeCount">倒计时</div>
      </div>
      <input type="time" id="alarmTime" value="07:30">
      <input type="number" id="alarmCountMin" min="1" max="1440" value="5" style="width:90px;" placeholder="分钟">
      <button class="btn btn-primary" id="btnAlarmArm">启用闹钟</button>
      <button class="btn btn-danger" id="btnAlarmStop" disabled>停止闹铃</button>
      <div class="alarm-clock" id="alarmClock">--:--</div>
    </div>
    <div class="gesture-tip" id="alarmTip">铃声优先播放已导入的音乐；未导入音乐时使用内置蜂鸣提示音。</div>
  </div>

  <div class="card" id="waveL">
    <h3>◀ 左声道 时域波形</h3>
    <canvas id="canvasWaveL" height="175"></canvas>
  </div>
  <div class="card" id="waveR">
    <h3>▶ 右声道 时域波形</h3>
    <canvas id="canvasWaveR" height="175"></canvas>
  </div>

  <div class="card" id="spec">
    <h3>📊 双通道频谱对比（左｜右）</h3>
    <canvas id="canvasSpec" height="240"></canvas>
  </div>

  <div class="card" id="info">
    <h3>📈 实时测试数据 &amp; 调试提示</h3>
    <div class="data-panel" id="infoPanel">等待采集启动...</div>
    <div class="status-grid" id="statusGrid">
      <div class="status-item"><div class="label">麦克风输入</div><div class="val" id="stMic">未启动</div></div>
      <div class="status-item"><div class="label">字幕引擎</div><div class="val" id="stSpeech">未开启</div></div>
      <div class="status-item"><div class="label">摄像头 / 手势</div><div class="val" id="stGesture">未开启</div></div>
      <div class="status-item"><div class="label">闹钟状态</div><div class="val" id="stAlarm">未启用</div></div>
    </div>
    <div class="subtitle-box" id="subtitleBox">语音字幕：点击下方「开启字幕识别」后，音箱播放人声时在此滚动显示。</div>
  </div>

  <div class="card" id="ctrl">
    <h3>🎛 控制面板</h3>
    <div class="ctrl-group">
      <button class="btn btn-fill" id="btnStart">开始收音采集</button>
      <button class="btn btn-primary" id="btnStop">停止采集</button>
      <button class="btn btn-primary" id="btnRec">开始录音</button>
      <button class="btn btn-primary" id="btnPlayRec">回放录音</button>
      <button class="btn btn-primary" id="btnExport">导出测试JSON</button>
      <button class="btn btn-primary" id="btnExportSub">导出字幕文本</button>
    </div>
    <div class="ctrl-group">
      <button class="btn btn-primary" id="btnSpeechToggle">开启字幕识别</button>
      <button class="btn btn-primary" id="btnGestureToggle">开启手势控制</button>
    </div>
    <div class="slider-row">
      <div class="slider-wrap">
        <label>高通滤波</label>
        <input type="range" id="hpSlider" min="0" max="1000" value="100">
        <span id="hpVal">100Hz</span>
      </div>
      <div class="slider-wrap">
        <label>低通滤波</label>
        <input type="range" id="lpSlider" min="2000" max="20000" value="18000">
        <span id="lpVal">18000Hz</span>
      </div>
    </div>
    <div>
      <div style="font-size:13px;color:rgba(200,230,255,0.7);margin-bottom:7px;">手势预览（可选 MediaPipe）</div>
      <video class="gesture-preview" id="gestureVideo" autoplay muted playsinline></video>
      <div class="gesture-tip" id="gestureTip">手势动作：✋ 张开手掌 = 切换采集启停；✊ 握拳 = 音乐播放 / 暂停。点击「开启手势控制」授权摄像头。</div>
    </div>
  </div>
</div>

<div class="toast-container" id="toastBox"></div>

<script>
/* =====================================================================
 * HU-044 立体声蓝牙音箱 双通道音频分析仪（完善版）
 * 模块：麦克风拾音 / 本地音乐、双通道波形频谱、录音回放、语音字幕、
 *       MediaPipe 手势控制、定时闹钟、高低通滤波、JSON/字幕导出
 * ===================================================================== */

// ---------- 全局状态 ----------
let audioCtx = null;
let analyserL, analyserR, splitter, busGain, monitorGain, hpFilter, lpFilter;
let micSource = null, musicSource = null;
let stream = null;
let mode = 'mic';
let isRunning = false;
let isRec = false, recorder = null, recChunks = [], recBlob = null;
let animationId = null;

// 语音识别状态
let speechRec = null;
let speechEnabled = false;
let speechRestartTimer = null;
let speechCoolDown = false;
let subtitleHistory = [];

// 手势状态
let hands = null, cameraInst = null;
let gestureOn = false;
let gestureScriptLoaded = false;
let lastGestureAction = 0;

// 闹钟状态
let alarmEnabled = false;
let alarmMode = 'time';           // 'time' | 'count'
let alarmTriggered = false;
let countdownEnd = 0;
let alarmBeepTimer = null;
let alarmNodes = null;

// ---------- DOM ----------
const $ = id => document.getElementById(id);
const cvsWaveL = $('canvasWaveL'), ctxWaveL = cvsWaveL.getContext('2d');
const cvsWaveR = $('canvasWaveR'), ctxWaveR = cvsWaveR.getContext('2d');
const cvsSpec = $('canvasSpec'), ctxSpec = cvsSpec.getContext('2d');

const ledStatus = $('ledStatus'), ledRec = $('ledRec'), ledSpeech = $('ledSpeech');
const ledGesture = $('ledGesture'), ledAlarm = $('ledAlarm');
const infoPanel = $('infoPanel'), subtitleBox = $('subtitleBox'), toastBox = $('toastBox');
const stMic = $('stMic'), stSpeech = $('stSpeech'), stGesture = $('stGesture'), stAlarm = $('stAlarm');

const btnStart = $('btnStart'), btnStop = $('btnStop'), btnRec = $('btnRec');
const btnPlayRec = $('btnPlayRec'), btnExport = $('btnExport'), btnExportSub = $('btnExportSub');
const btnSpeechToggle = $('btnSpeechToggle'), btnGestureToggle = $('btnGestureToggle');
const hpSlider = $('hpSlider'), lpSlider = $('lpSlider'), hpVal = $('hpVal'), lpVal = $('lpVal');

const musicAudio = $('musicAudio'), fileInput = $('fileInput');
const btnImport = $('btnImport'), btnPlayMusic = $('btnPlayMusic'), btnStopMusic = $('btnStopMusic');
const trackName = $('trackName'), curTime = $('curTime'), totalTime = $('totalTime');
const musicProgress = $('musicProgress'), musicVolume = $('musicVolume');
const tabMic = $('tabMic'), tabMusic = $('tabMusic');

const alarmTime = $('alarmTime'), alarmCountMin = $('alarmCountMin');
const btnAlarmArm = $('btnAlarmArm'), btnAlarmStop = $('btnAlarmStop'), alarmClock = $('alarmClock');
const alarmModeTime = $('alarmModeTime'), alarmModeCount = $('alarmModeCount'), alarmTip = $('alarmTip');

const gestureVideo = $('gestureVideo'), gestureTip = $('gestureTip');

let testLog = [];

// ---------- 半调点阵背景 ----------
const halftoneCanvas = $('halftoneBg'), htCtx = halftoneCanvas.getContext('2d');
let dotGrid = [];
const DOT_SPACING = 22;
function resizeHalftone(){
  halftoneCanvas.width = innerWidth; halftoneCanvas.height = innerHeight;
  dotGrid = [];
  for(let y = 0; y < halftoneCanvas.height; y += DOT_SPACING)
    for(let x = 0; x < halftoneCanvas.width; x += DOT_SPACING)
      dotGrid.push({x, y, baseR: Math.random() * 1.2 + 0.3});
}
resizeHalftone(); addEventListener('resize', resizeHalftone);
function drawHalftone(level){
  htCtx.clearRect(0, 0, halftoneCanvas.width, halftoneCanvas.height);
  htCtx.fillStyle = 'rgba(142,216,255,0.35)';
  for(const d of dotGrid){
    const r = d.baseR + level * 4.2;
    if(r > 0.08){ htCtx.beginPath(); htCtx.arc(d.x, d.y, r, 0, Math.PI * 2); htCtx.fill(); }
  }
}

// ---------- Toast ----------
function showToast(msg){
  const t = document.createElement('div');
  t.className = 'toast'; t.innerText = msg;
  toastBox.appendChild(t);
  setTimeout(() => t.remove(), 2400);
}

// ---------- 分析画布自适应 ----------
function resizeCanvas(){
  const set = c => { c.width = c.clientWidth; c.height = c.clientHeight; };
  set(cvsWaveL); set(cvsWaveR); set(cvsSpec);
}
resizeCanvas(); addEventListener('resize', resizeCanvas);

// ---------- Web Audio 链路 ----------
// 源 -> busGain -> 高通 -> 低通 -> 立体声分离 -> 左右分析器；低通 -> monitorGain -> 扬声器
function ensureAudioGraph(){
  if(audioCtx) return;
  audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  busGain = audioCtx.createGain(); busGain.gain.value = 1;
  hpFilter = audioCtx.createBiquadFilter(); hpFilter.type = 'highpass'; hpFilter.frequency.value = Number(hpSlider.value);
  lpFilter = audioCtx.createBiquadFilter(); lpFilter.type = 'lowpass'; lpFilter.frequency.value = Number(lpSlider.value);
  splitter = audioCtx.createChannelSplitter(2);
  analyserL = audioCtx.createAnalyser(); analyserR = audioCtx.createAnalyser();
  analyserL.fftSize = 2048; analyserR.fftSize = 2048;
  analyserL.smoothingTimeConstant = 0.72; analyserR.smoothingTimeConstant = 0.72;
  monitorGain = audioCtx.createGain(); monitorGain.gain.value = 0;

  busGain.connect(hpFilter); hpFilter.connect(lpFilter);
  lpFilter.connect(splitter);
  splitter.connect(analyserL, 0); splitter.connect(analyserR, 1);
  lpFilter.connect(monitorGain); monitorGain.connect(audioCtx.destination);
}

function switchMode(next){
  if(next === mode) return;
  mode = next;
  tabMic.classList.toggle('active', mode === 'mic');
  tabMusic.classList.toggle('active', mode === 'music');
  if(!audioCtx) return;
  if(micSource) { try{ micSource.disconnect(busGain); }catch(e){} }
  if(musicSource) { try{ musicSource.disconnect(busGain); }catch(e){} }
  if(mode === 'mic'){
    monitorGain.gain.value = 0;
    if(micSource) micSource.connect(busGain);
    musicAudio.pause();
  } else {
    monitorGain.gain.value = 1;
    if(musicSource) musicSource.connect(busGain);
  }
}

// ---------- 麦克风采集 ----------
async function startCapture(){
  if(isRunning && mode === 'mic') return showToast('音频采集已经在运行');
  try{
    ensureAudioGraph();
    if(audioCtx.state === 'suspended') await audioCtx.resume();
    if(!stream){
      stream = await navigator.mediaDevices.getUserMedia({audio: true, video: false});
      micSource = audioCtx.createMediaStreamSource(stream);
    }
    switchMode('mic');
    micSource.connect(busGain);
    isRunning = true;
    ledStatus.className = 'led-dot led-run';
    stMic.textContent = '✅ 正常拾音'; stMic.className = 'val ok';
    showToast('✅ 麦克风采集启动成功');
    ensureLoop();
  }catch(e){
    stMic.textContent = '❌ 权限被拒绝'; stMic.className = 'val err';
    infoPanel.innerHTML = `<span class="err">麦克风权限失败：${e.message}</span>`;
    showToast('❌ 麦克风权限被拒绝');
  }
}
function stopCapture(){
  if(!isRunning) return;
  isRunning = false;
  if(animationId) cancelAnimationFrame(animationId);
  animationId = null;
  if(stream) stream.getTracks().forEach(t => t.stop());
  if(micSource) { try{ micSource.disconnect(busGain); }catch(e){} }
  stream = null; micSource = null;
  ledStatus.className = 'led-dot led-off';
  stMic.textContent = '已停止'; stMic.className = 'val';
  stopSpeechRec();
  showToast('已停止音频采集');
  drawHalftone(0);
}

// ---------- 录音 ----------
function startRec(){
  if(!stream) return showToast('请先启动麦克风采集再录音');
  if(isRec) return;
  recChunks = [];
  try{
    recorder = new MediaRecorder(stream);
    recorder.ondataavailable = e => { if(e.data.size > 0) recChunks.push(e.data); };
    recorder.onstop = () => { recBlob = new Blob(recChunks, {type:'audio/webm'}); showToast('✅ 录音已保存'); };
    recorder.onerror = err => { showToast('❌ 录音异常：' + err.message); isRec = false; ledRec.className = 'led-dot led-off'; };
    recorder.start();
    isRec = true; ledRec.className = 'led-dot led-rec';
    showToast('🎙 开始录音');
  }catch(err){ showToast('❌ 无法启动录音：' + err.message); }
}
function stopRec(){
  if(!recorder || !isRec) return;
  recorder.stop(); isRec = false; ledRec.className = 'led-dot led-off';
}
function playRec(){
  if(!recBlob) return showToast('没有录音文件');
  new Audio(URL.createObjectURL(recBlob)).play().catch(e => showToast('回放失败：' + e.message));
}

/* =====================================================================
 * 语音字幕模块（修复版）
 * - 手动开启/关闭，避免自动启动失败
 * - 区分：不支持 / 无网络 / 麦克风权限 / 静音
 * - 终稿累积进历史，临时结果实时显示，可导出 txt
 * ===================================================================== */
function speechSupported(){
  return ('webkitSpeechRecognition' in window) || ('SpeechRecognition' in window);
}
function startSpeechRec(){
  if(!speechSupported()){
    stSpeech.textContent = '❌ 浏览器不支持'; stSpeech.className = 'val err';
    gestureTip.innerText = '当前浏览器不支持 Web Speech 语音识别';
    return;
  }
  if(speechRec) return;
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  speechRec = new SR();
  speechRec.continuous = true;
  speechRec.interimResults = true;
  speechRec.lang = 'zh-CN';

  speechRec.onresult = e => {
    let interim = '';
    for(let i = e.resultIndex; i < e.results.length; i++){
      const text = e.results[i][0].transcript;
      if(e.results[i].isFinal) subtitleHistory.push(text.trim());
      else interim += text;
    }
    const hist = subtitleHistory.join(' ');
    subtitleBox.innerHTML = (hist ? '字幕：' + hist : '字幕：') +
      (interim ? ` <span style="opacity:0.6">${interim}</span>` : '');
  };
  speechRec.onstart = () => {
    ledSpeech.className = 'led-dot led-speech';
    stSpeech.textContent = '🎙 监听中'; stSpeech.className = 'val ok';
  };
  speechRec.onend = () => {
    ledSpeech.className = 'led-dot led-off';
    speechRec = null;
    // 仅在用户保持开启状态下冷却后重启，避免死循环
    if(speechEnabled && !speechCoolDown){
      speechCoolDown = true;
      speechRestartTimer = setTimeout(() => { speechCoolDown = false; startSpeechRec(); }, 900);
    }
  };
  speechRec.onerror = ev => {
    speechRec = null;
    ledSpeech.className = 'led-dot led-err';
    let msg = '识别错误';
    if(ev.error === 'network'){ msg = '❌ 网络异常（字幕需联网）'; stSpeech.className = 'val err'; }
    else if(ev.error === 'not-allowed' || ev.error === 'service-not-allowed'){ msg = '❌ 麦克风权限被拒'; stSpeech.className = 'val err'; }
    else if(ev.error === 'no-speech'){ msg = '未检测到人声'; stSpeech.className = 'val warn'; }
    else { msg = '❌ ' + ev.error; stSpeech.className = 'val err'; }
    stSpeech.textContent = msg;
    if(ev.error !== 'no-speech') showToast('字幕：' + msg);
  };
  try{ speechRec.start(); }catch(e){ speechRec = null; stSpeech.textContent = '❌ 启动失败'; stSpeech.className = 'val err'; }
}
function stopSpeechRec(){
  speechEnabled = false;
  clearTimeout(speechRestartTimer);
  if(speechRec){ speechRec.stop(); speechRec = null; }
  ledSpeech.className = 'led-dot led-off';
  stSpeech.textContent = '已关闭'; stSpeech.className = 'val';
  btnSpeechToggle.textContent = '开启字幕识别';
}
function toggleSpeech(){
  if(speechEnabled){ stopSpeechRec(); return; }
  if(!speechSupported()){ showToast('当前浏览器不支持语音识别'); return; }
  speechEnabled = true;
  btnSpeechToggle.textContent = '关闭字幕识别';
  startSpeechRec();
}

/* =====================================================================
 * 手势识别模块（修复版）
 * - 先加载 hands.js，再加载 camera_utils.js（之前缺失导致 Camera 未定义）
 * - 用户点击后请求摄像头，失败给出明确状态
 * - 张开手掌=切换采集；握拳=音乐播放/暂停；2 秒动作防抖
 * ===================================================================== */
function loadScript(src){
  return new Promise((res, rej) => {
    const s = document.createElement('script');
    s.src = src; s.onload = res; s.onerror = rej;
    document.head.appendChild(s);
  });
}
async function enableGesture(){
  if(gestureOn) return disableGesture();
  btnGestureToggle.disabled = true;
  stGesture.textContent = '⏳ 加载模型…'; stGesture.className = 'val warn';
  try{
    if(!gestureScriptLoaded){
      await loadScript('https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js');
      await loadScript('https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js');
      gestureScriptLoaded = true;
    }
    // 先申请摄像头权限，失败可明确捕获
    const camStream = await navigator.mediaDevices.getUserMedia({video: true, audio: false});
    camStream.getTracks().forEach(t => t.stop());

    hands = new Hands({locateFile: f => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${f}`});
    hands.setOptions({maxNumHands: 1, modelComplexity: 0, minDetectionConfidence: 0.6, minTrackingConfidence: 0.6});
    hands.onResults(onHandResults);

    cameraInst = new Camera(gestureVideo, {
      onFrame: async () => { if(hands) await hands.send({image: gestureVideo}); },
      width: 320, height: 240
    });
    await cameraInst.start();

    gestureOn = true;
    ledGesture.className = 'led-dot led-gesture';
    stGesture.textContent = '✅ 识别中'; stGesture.className = 'val ok';
    btnGestureToggle.textContent = '关闭手势控制';
    showToast('✅ 手势控制已开启');
  }catch(e){
    stGesture.textContent = '❌ 摄像头/模型不可用'; stGesture.className = 'val err';
    gestureTip.innerText = '手势启动失败：' + (e.message || '请检查摄像头权限与网络');
    showToast('❌ 手势启动失败（音频功能不受影响）');
  }finally{
    btnGestureToggle.disabled = false;
  }
}
function disableGesture(){
  gestureOn = false;
  if(cameraInst){ try{ cameraInst.stop(); }catch(e){} cameraInst = null; }
  if(hands){ try{ hands.close(); }catch(e){} hands = null; }
  gestureVideo.srcObject = null;
  ledGesture.className = 'led-dot led-off';
  stGesture.textContent = '已关闭'; stGesture.className = 'val';
  btnGestureToggle.textContent = '开启手势控制';
  showToast('手势控制已关闭');
}
// 指尖到手腕距离 > 指根到手腕距离，判定为手指伸直
function dist(a, b){ return Math.hypot(a.x - b.x, a.y - b.y); }
function countExtended(lm){
  const tips = [8, 12, 16, 20], pips = [6, 10, 14, 18];
  let ext = 0;
  for(let i = 0; i < 4; i++) if(dist(lm[tips[i]], lm[0]) > dist(lm[pips[i]], lm[0]) * 1.1) ext++;
  return ext;
}
function onHandResults(res){
  if(!gestureOn) return;
  if(!res.multiHandLandmarks || res.multiHandLandmarks.length === 0){
    gestureTip.innerText = '未检测到手部，请将手掌伸入画面。';
    return;
  }
  const lm = res.multiHandLandmarks[0];
  const ext = countExtended(lm);
  const now = Date.now();
  if(now - lastGestureAction < 2000) return; // 防抖
  if(ext >= 4){
    lastGestureAction = now;
    gestureTip.innerText = '✋ 张开手掌：切换采集启停';
    if(!isRunning) startCapture(); else stopCapture();
  } else if(ext <= 1){
    lastGestureAction = now;
    gestureTip.innerText = '✊ 握拳：音乐播放 / 暂停';
    toggleMusicPlay();
  }
}

/* =====================================================================
 * 定时闹钟模块
 * - 定点时间 / 倒计时两种模式；到点优先播放导入音乐，否则内置蜂鸣
 * ===================================================================== */
function fmtClock(sec){
  if(!isFinite(sec) || sec < 0) return '--:--';
  const m = Math.floor(sec / 60), s = Math.floor(sec % 60);
  return `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
}
function armAlarm(){
  alarmEnabled = true;
  alarmTriggered = false;
  if(alarmMode === 'count'){
    const min = Math.max(1, Number(alarmCountMin.value) || 5);
    countdownEnd = Date.now() + min * 60 * 1000;
  }
  btnAlarmArm.disabled = true;
  btnAlarmStop.disabled = false;
  stAlarm.textContent = '⏰ 已启用'; stAlarm.className = 'val warn';
  alarmTip.textContent = alarmMode === 'time'
    ? `将在 ${alarmTime.value} 响铃。`
    : `倒计时 ${alarmCountMin.value} 分钟后响铃。`;
  showToast('✅ 闹钟已启用');
}
function triggerAlarm(){
  alarmTriggered = true;
  ledAlarm.className = 'led-dot led-alarm';
  stAlarm.textContent = '🔔 闹铃中'; stAlarm.className = 'val err';
  showToast('🔔 闹钟时间到！');
  ensureAudioGraph();
  if(audioCtx.state === 'suspended') audioCtx.resume();
  if(musicAudio.src){
    switchMode('music'); // 接通监听扬声器，确保闹铃音乐可被听到
    musicAudio.currentTime = 0;
    musicAudio.play().catch(() => startAlarmTone());
  } else {
    startAlarmTone();
  }
}
function startAlarmTone(){
  ensureAudioGraph();
  stopAlarmTone();
  const gain = audioCtx.createGain(); gain.gain.value = 0.22; gain.connect(audioCtx.destination);
  const osc = audioCtx.createOscillator(); osc.type = 'square'; osc.frequency.value = 880;
  osc.connect(gain); osc.start();
  alarmNodes = {osc, gain};
  alarmBeepTimer = setInterval(() => {
    if(alarmNodes) alarmNodes.osc.frequency.value = alarmNodes.osc.frequency.value === 880 ? 620 : 880;
  }, 500);
}
function stopAlarmTone(){
  if(alarmBeepTimer){ clearInterval(alarmBeepTimer); alarmBeepTimer = null; }
  if(alarmNodes){ try{ alarmNodes.osc.stop(); }catch(e){} alarmNodes = null; }
}
function stopAlarm(){
  alarmEnabled = false; alarmTriggered = false;
  musicAudio.pause();
  stopAlarmTone();
  btnAlarmArm.disabled = false;
  btnAlarmStop.disabled = true;
  ledAlarm.className = 'led-dot led-off';
  stAlarm.textContent = '未启用'; stAlarm.className = 'val';
  alarmClock.textContent = '--:--';
  showToast('闹铃已停止');
}
// 每秒检查闹钟
setInterval(() => {
  if(!alarmEnabled) return;
  const now = new Date();
  let hit = false;
  if(alarmMode === 'time'){
    const cur = now.toTimeString().slice(0, 5);
    alarmClock.textContent = cur;
    if(cur === alarmTime.value) hit = true;
  } else {
    const remain = Math.max(0, (countdownEnd - Date.now()) / 1000);
    alarmClock.textContent = fmtClock(remain);
    if(remain <= 0) hit = true;
  }
  if(hit && !alarmTriggered) triggerAlarm();
}, 1000);

// ---------- 音乐播放控制 ----------
function toggleMusicPlay(){
  if(!musicAudio.src){ showToast('请先导入音乐文件'); return; }
  ensureAudioGraph();
  if(audioCtx.state === 'suspended') audioCtx.resume();
  switchMode('music'); ensureLoop();
  if(musicAudio.paused) musicAudio.play().catch(e => showToast('播放失败：' + e.message));
  else musicAudio.pause();
}
btnImport.onclick = () => fileInput.click();
fileInput.onchange = e => {
  const file = e.target.files[0];
  if(!file) return;
  ensureAudioGraph();
  if(audioCtx.state === 'suspended') audioCtx.resume();
  musicAudio.src = URL.createObjectURL(file);
  trackName.textContent = file.name;
  if(!musicSource) musicSource = audioCtx.createMediaElementSource(musicAudio);
  switchMode('music');
  btnPlayMusic.disabled = false; btnStopMusic.disabled = false;
  musicAudio.volume = Number(musicVolume.value) / 100;
  ensureLoop();
  musicAudio.play().then(() => showToast('✅ 音乐开始播放，已接入双通道分析'))
    .catch(err => showToast('播放失败：' + err.message));
};
btnPlayMusic.onclick = toggleMusicPlay;
btnStopMusic.onclick = () => { musicAudio.pause(); musicAudio.currentTime = 0; };

function fmtTime(sec){
  if(!isFinite(sec)) return '0:00';
  const m = Math.floor(sec / 60), s = Math.floor(sec % 60);
  return m + ':' + (s < 10 ? '0' + s : s);
}
musicAudio.addEventListener('timeupdate', () => {
  curTime.textContent = fmtTime(musicAudio.currentTime);
  totalTime.textContent = fmtTime(musicAudio.duration);
  if(musicAudio.duration) musicProgress.value = (musicAudio.currentTime / musicAudio.duration) * 1000;
});
musicAudio.addEventListener('loadedmetadata', () => totalTime.textContent = fmtTime(musicAudio.duration));
musicProgress.oninput = () => { if(musicAudio.duration) musicAudio.currentTime = (musicProgress.value / 1000) * musicAudio.duration; };
musicVolume.oninput = () => musicAudio.volume = Number(musicVolume.value) / 100;

tabMic.onclick = startCapture;
tabMusic.onclick = toggleMusicPlay;

// 闹钟模式切换
alarmModeTime.onclick = () => { alarmMode = 'time'; alarmModeTime.classList.add('active'); alarmModeCount.classList.remove('active'); };
alarmModeCount.onclick = () => { alarmMode = 'count'; alarmModeCount.classList.add('active'); alarmModeTime.classList.remove('active'); };
btnAlarmArm.onclick = armAlarm;
btnAlarmStop.onclick = stopAlarm;

/* ---------- 绘图主循环 ---------- */
function ensureLoop(){ if(!animationId) drawLoop(); }
function drawLoop(){
  if(!analyserL){ animationId = null; return; }
  animationId = requestAnimationFrame(drawLoop);
  const fftL = new Uint8Array(analyserL.frequencyBinCount);
  const fftR = new Uint8Array(analyserR.frequencyBinCount);
  const timeL = new Uint8Array(analyserL.frequencyBinCount);
  const timeR = new Uint8Array(analyserR.frequencyBinCount);
  analyserL.getByteFrequencyData(fftL); analyserR.getByteFrequencyData(fftR);
  analyserL.getByteTimeDomainData(timeL); analyserR.getByteTimeDomainData(timeR);

  drawWave(ctxWaveL, timeL, cvsWaveL, '#8ed8ff');
  drawWave(ctxWaveR, timeR, cvsWaveR, '#77bbff');
  drawSpec(ctxSpec, fftL, fftR, cvsSpec);

  const dB_L = getDB(fftL), dB_R = getDB(fftR);
  const peakL = getPeak(fftL), peakR = getPeak(fftR);
  const mainFreqL = getMainFreq(fftL, analyserL), mainFreqR = getMainFreq(fftR, analyserR);
  const diff = Math.abs(dB_L - dB_R);
  const avgAmp = (peakL + peakR) / 2 / 255;
  drawHalftone(avgAmp);

  let balanceTip = '';
  if(diff < 2.5) balanceTip = "<span class='ok'>✅ 声道均衡良好</span>";
  else if(diff < 6) balanceTip = "<span class='warn'>⚠️ 轻微失衡，检查电位器</span>";
  else balanceTip = "<span class='err'>❌ 声道失衡！检查焊接/喇叭接线</span>";
  let soundType = (dB_L + dB_R) / 2 > -32 ? '人声/音乐信号' : '环境噪声 / 静音';
  const modeText = mode === 'mic' ? '麦克风拾音' : '本地音乐播放';

  infoPanel.innerHTML = `
当前音源：${modeText}<br>
左声道：${dB_L.toFixed(1)} dB | 峰值：${peakL.toFixed(1)} | 主频率：${mainFreqL.toFixed(0)} Hz<br>
右声道：${dB_R.toFixed(1)} dB | 峰值：${peakR.toFixed(1)} | 主频率：${mainFreqR.toFixed(0)} Hz<br>
声道差值：${diff.toFixed(1)} dB ${balanceTip}<br>
当前信号类型：${soundType}<br>
频响区间：100Hz ~ 20kHz 监测`;

  testLog.push({ ts: Date.now(), mode, dB_L, dB_R, peakL, peakR, mainFreqL, mainFreqR, diff });
  if(testLog.length > 1200) testLog.shift();
}

function drawWave(ctx, data, cvs, color){
  ctx.fillStyle = 'rgba(6,16,40,0.45)'; ctx.fillRect(0, 0, cvs.width, cvs.height);
  ctx.lineWidth = 2.2; ctx.strokeStyle = color; ctx.shadowBlur = 11; ctx.shadowColor = color;
  ctx.beginPath();
  const slice = cvs.width / data.length;
  for(let i = 0; i < data.length; i++){
    const y = (data[i] / 128.0) * cvs.height / 2;
    i === 0 ? ctx.moveTo(0, y) : ctx.lineTo(i * slice, y);
  }
  ctx.stroke(); ctx.shadowBlur = 0;
}
function drawSpec(ctx, fftL, fftR, cvs){
  ctx.fillStyle = 'rgba(6,16,40,0.45)'; ctx.fillRect(0, 0, cvs.width, cvs.height);
  const barW = 3.2, gap = 1.2; let x = 0;
  const maxBars = Math.min(180, fftL.length);
  for(let i = 0; i < maxBars; i++){
    const hL = fftL[i] / 255 * cvs.height * 0.85;
    const hR = fftR[i] / 255 * cvs.height * 0.85;
    ctx.fillStyle = 'rgba(142,216,255,0.65)';
    ctx.fillRect(x, cvs.height / 2 - hL / 2, barW, hL);
    ctx.fillStyle = 'rgba(100,170,255,0.65)';
    ctx.fillRect(x + barW + gap, cvs.height / 2 - hR / 2, barW, hR);
    x += (barW + gap) * 2;
    if(x > cvs.width) break;
  }
}
function getDB(d){ let s = 0; for(const v of d) s += v; return 20 * Math.log10(s / d.length / 255 + 0.0001); }
function getPeak(d){ let m = 0; for(const v of d) m = Math.max(m, v); return m; }
function getMainFreq(d, an){ let mv = 0, idx = 0; for(let i = 0; i < d.length; i++) if(d[i] > mv){ mv = d[i]; idx = i; } return idx * an.context.sampleRate / an.fftSize; }

// ---------- 导出 ----------
function exportJSON(){
  const blob = new Blob([JSON.stringify(testLog, null, 2)], {type:'application/json'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'HU044_audio_test_log_' + Date.now() + '.json';
  a.click(); showToast('✅ 测试数据已导出');
}
function exportSubtitle(){
  const text = subtitleHistory.length ? subtitleHistory.join('\n') : '（暂无字幕记录）';
  const blob = new Blob([text], {type:'text/plain;charset=utf-8'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'HU044_subtitle_' + Date.now() + '.txt';
  a.click(); showToast('✅ 字幕文本已导出');
}

// ---------- 控件绑定 ----------
btnStart.onclick = startCapture;
btnStop.onclick = stopCapture;
btnRec.onclick = () => isRec ? stopRec() : startRec();
btnPlayRec.onclick = playRec;
btnExport.onclick = exportJSON;
btnExportSub.onclick = exportSubtitle;
btnSpeechToggle.onclick = toggleSpeech;
btnGestureToggle.onclick = enableGesture;

hpSlider.oninput = () => { hpVal.textContent = hpSlider.value + 'Hz'; if(hpFilter) hpFilter.frequency.value = Number(hpSlider.value); };
lpSlider.oninput = () => { lpVal.textContent = lpSlider.value + 'Hz'; if(lpFilter) lpFilter.frequency.value = Number(lpSlider.value); };
</script>
</body>
</html>
