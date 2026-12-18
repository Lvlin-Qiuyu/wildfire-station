<template>
  <div class="page">
    <NuxtLink to="/" class="back">← 返回工具箱</NuxtLink>
    <h1 class="page-title">🔳 二维码工具</h1>
    <p class="page-sub">
      生成二维码 + 扫码解码，全部在浏览器本地完成，不上传任何数据。
    </p>

    <div class="seg tabs">
      <button :class="{ on: tab === 'gen' }" @click="switchTab('gen')">生成二维码</button>
      <button :class="{ on: tab === 'scan' }" @click="switchTab('scan')">二维码解码</button>
    </div>

    <!-- ================= 生成 ================= -->
    <div v-show="tab === 'gen'" class="layout">
      <section class="panel">
        <label class="field">
          <span class="label">内容 <em>必填</em></span>
          <textarea
            v-model="content"
            rows="6"
            maxlength="1500"
            placeholder="输入文字、网址、WiFi 配置等任意内容…"
            @input="scheduleRender"
          ></textarea>
          <span class="hint">{{ content.length }} / 1500</span>
        </label>

        <div class="row">
          <label class="field">
            <span class="label">尺寸</span>
            <div class="seg">
              <button v-for="s in sizes" :key="s" :class="{ on: size === s }" @click="size = s; scheduleRender()">
                {{ s }}
              </button>
            </div>
          </label>
          <label class="field">
            <span class="label">容错级别</span>
            <div class="seg">
              <button v-for="l in levels" :key="l.v" :class="{ on: level === l.v }" @click="level = l.v; scheduleRender()">
                {{ l.n }}
              </button>
            </div>
          </label>
        </div>

        <div class="row">
          <label class="field">
            <span class="label">前景色</span>
            <div class="colors">
              <button
                v-for="c in fgPresets"
                :key="c"
                class="dot"
                :class="{ on: fg === c }"
                :style="{ background: c }"
                @click="fg = c; scheduleRender()"
              ></button>
              <input type="color" :value="fg" @input="fg = ($event.target as HTMLInputElement).value; scheduleRender()" />
            </div>
          </label>
          <label class="field">
            <span class="label">背景色</span>
            <div class="colors">
              <button
                v-for="c in bgPresets"
                :key="c"
                class="dot"
                :class="{ on: bg === c }"
                :style="{ background: c, 'border-color': '#999' }"
                @click="bg = c; scheduleRender()"
              ></button>
              <input type="color" :value="bg" @input="bg = ($event.target as HTMLInputElement).value; scheduleRender()" />
            </div>
          </label>
        </div>
      </section>

      <section class="result-wrap">
        <div class="qr-box">
          <canvas ref="qrCanvas" class="qr-canvas" :class="{ empty: !content.trim() }"></canvas>
          <p v-if="!content.trim()" class="qr-placeholder">左边输入内容，这里实时生成二维码</p>
        </div>
        <p v-if="genError" class="err">{{ genError }}</p>
        <div class="actions" style="margin-top: 14px">
          <button class="btn-primary" :disabled="!content.trim() || !!genError" @click="download">⬇️ 下载 PNG</button>
          <button class="btn-ghost" :disabled="!content.trim() || !!genError" @click="copyImage">📋 复制图片</button>
        </div>
      </section>
    </div>

    <!-- ================= 解码 ================= -->
    <div v-show="tab === 'scan'" class="layout">
      <section class="panel">
        <div class="field">
          <span class="label">选择方式</span>
          <div class="seg">
            <button :class="{ on: src === 'camera' }" @click="src = 'camera'">📷 摄像头扫描</button>
            <button :class="{ on: src === 'file' }" @click="src = 'file'">🖼️ 上传图片</button>
          </div>
        </div>

        <!-- 摄像头 -->
        <div v-if="src === 'camera'" class="cam-wrap">
          <div class="cam-view">
            <video ref="videoEl" playsinline muted class="cam-video"></video>
            <div class="cam-frame"></div>
            <p v-if="!camOn" class="cam-tip">{{ camError || '点击下方按钮开启摄像头，对准二维码' }}</p>
          </div>
          <button v-if="!camOn" class="btn-primary" style="width: 100%; margin-top: 12px" @click="startCamera">
            📷 开启摄像头
          </button>
          <button v-else class="btn-ghost" style="width: 100%; margin-top: 12px; color: #ff6a2b" @click="stopCamera">
            ⏹ 停止扫描
          </button>
          <p class="hint" style="text-align: left">
            {{ isMobile ? '支持后置摄像头，对准二维码自动识别' : '已检测到桌面设备，也可以直接用手机打开本站扫码' }}
          </p>
        </div>

        <!-- 文件 -->
        <div v-else class="upload-wrap">
          <label class="upload-area" :class="{ dragging }" @dragover.prevent="dragging = true" @dragleave.prevent="dragging = false" @drop.prevent="onDrop">
            <input type="file" accept="image/*" hidden @change="onFilePick" />
            <span class="upload-icon">📁</span>
            <span>点击选择图片，或拖拽图片到这里</span>
            <span class="upload-sub">支持拖拽 / 粘贴（Ctrl+V）截图</span>
          </label>
        </div>
      </section>

      <section class="result-wrap">
        <div class="result-head">
          <span>解码结果</span>
          <span class="dim">{{ decoded ? `${decoded.length} 字符` : '—' }}</span>
        </div>
        <pre class="result-box" :class="{ empty: !decoded }">{{ decoded || scanPlaceholder }}</pre>

        <div v-if="decoded" class="actions" style="margin-top: 12px; flex-wrap: wrap">
          <button class="btn-primary" @click="copyText">📋 复制内容</button>
          <a v-if="isUrl" class="btn-ghost as-link" :href="decoded.trim()" target="_blank" rel="noopener">🔗 打开链接</a>
        </div>
        <img v-if="preview" :src="preview" class="preview-img" alt="图片预览" />
      </section>
    </div>

    <transition name="toast">
      <div v-if="toast" class="toast">{{ toast }}</div>
    </transition>
  </div>
</template>

<script setup lang="ts">
useHead({ title: '二维码工具 - 野火小站' })

const tab = ref<'gen' | 'scan'>('gen')
const toast = ref('')
let timer: ReturnType<typeof setTimeout> | null = null
function showToast(msg: string) {
  toast.value = msg
  if (timer) clearTimeout(timer)
  timer = setTimeout(() => (toast.value = ''), 1800)
}

/* ============ 生成 ============ */
const content = ref('')
const size = ref(320)
const sizes = [220, 320, 512]
const level = ref<'L' | 'M' | 'Q' | 'H'>('M')
const levels = [
  { v: 'L', n: '7%' },
  { v: 'M', n: '15%' },
  { v: 'Q', n: '25%' },
  { v: 'H', n: '30%' },
] as const
const fg = ref('#12100e')
const bg = ref('#ffffff')
const fgPresets = ['#12100e', '#ff7a1a', '#d93025', '#1a73e8', '#188038', '#7b1fa2']
const bgPresets = ['#ffffff', '#faf8f5', '#fff5ec', '#e8f5e9', '#e3f2fd', '#ffe4e6']

const qrCanvas = ref<HTMLCanvasElement | null>(null)
const genError = ref('')
let renderTimer: ReturnType<typeof setTimeout> | null = null

function scheduleRender() {
  if (renderTimer) clearTimeout(renderTimer)
  renderTimer = setTimeout(renderQR, 120)
}

async function renderQR() {
  const canvas = qrCanvas.value
  if (!canvas) return
  genError.value = ''
  const text = content.value.trim()
  if (!text) {
    const ctx = canvas.getContext('2d')
    ctx?.clearRect(0, 0, canvas.width, canvas.height)
    return
  }
  try {
    const QRCode = (await import('qrcode')).default
    await QRCode.toCanvas(canvas, text, {
      width: size.value,
      margin: 2,
      errorCorrectionLevel: level.value,
      color: { dark: fg.value, light: bg.value },
    })
  } catch (e: any) {
    genError.value = e?.message?.includes('too big') ? '内容太长，超出二维码容量，试试降低容错级别或缩短内容' : '生成失败：' + (e?.message || e)
  }
}

function download() {
  const canvas = qrCanvas.value
  if (!canvas || !content.value.trim()) return
  const a = document.createElement('a')
  a.download = `qrcode-${Date.now()}.png`
  a.href = canvas.toDataURL('image/png')
  a.click()
}

async function copyImage() {
  const canvas = qrCanvas.value
  if (!canvas) return
  try {
    const blob: Blob = await new Promise((res, rej) =>
      canvas.toBlob((b) => (b ? res(b) : rej(new Error('toBlob failed'))), 'image/png'),
    )
    await navigator.clipboard.write([new ClipboardItem({ 'image/png': blob })])
    showToast('图片已复制 ✅')
  } catch {
    showToast('当前浏览器不支持复制图片，请用下载 ⬇️')
  }
}

/* ============ 解码 ============ */
const src = ref<'camera' | 'file'>(typeof window !== 'undefined' && matchMedia('(pointer: coarse)').matches ? 'camera' : 'file')
const isMobile = ref(typeof window !== 'undefined' && matchMedia('(pointer: coarse)').matches)
if (typeof window !== 'undefined') onMounted(() => (isMobile.value = matchMedia('(pointer: coarse)').matches))

const decoded = ref('')
const preview = ref('')
const scanPlaceholder = '用摄像头扫描或上传一张带二维码的图片，结果会显示在这里。'
const dragging = ref(false)

const isUrl = computed(() => /^https?:\/\//i.test(decoded.value.trim()))

async function decodeFromImage(source: CanvasImageSource, w: number, h: number): Promise<string | null> {
  const jsQR = (await import('jsqr')).default
  const canvas = document.createElement('canvas')
  // 大图缩到 1200 以内，解码更快
  const scale = Math.min(1, 1200 / Math.max(w, h))
  canvas.width = Math.round(w * scale)
  canvas.height = Math.round(h * scale)
  const ctx = canvas.getContext('2d', { willReadFrequently: true })!
  ctx.drawImage(source, 0, 0, canvas.width, canvas.height)
  const data = ctx.getImageData(0, 0, canvas.width, canvas.height)
  const res = jsQR(data.data, data.width, data.height, { inversionAttempts: 'attemptBoth' })
  return res?.data ?? null
}

async function handleImageFile(file: File) {
  if (!file.type.startsWith('image/')) {
    showToast('请选择图片文件')
    return
  }
  if (preview.value) URL.revokeObjectURL(preview.value)
  preview.value = URL.createObjectURL(file)
  const img = new Image()
  img.src = preview.value
  await img.decode().catch(() => {})
  const r = await decodeFromImage(img, img.naturalWidth, img.naturalHeight)
  if (r) {
    decoded.value = r
    showToast('识别成功 ✅')
  } else {
    decoded.value = ''
    showToast('没识别到二维码，换张清晰的图试试')
  }
}

function onFilePick(e: Event) {
  const f = (e.target as HTMLInputElement).files?.[0]
  if (f) handleImageFile(f)
  ;(e.target as HTMLInputElement).value = ''
}

function onDrop(e: DragEvent) {
  dragging.value = false
  const f = e.dataTransfer?.files?.[0]
  if (f) handleImageFile(f)
}

function onPaste(e: ClipboardEvent) {
  if (tab.value !== 'scan') return
  const item = Array.from(e.clipboardData?.items || []).find((i) => i.type.startsWith('image/'))
  const f = item?.getAsFile()
  if (f) handleImageFile(f)
}
if (typeof window !== 'undefined') {
  onMounted(() => window.addEventListener('paste', onPaste))
  onBeforeUnmount(() => window.removeEventListener('paste', onPaste))
}

/* ---- 摄像头 ---- */
const videoEl = ref<HTMLVideoElement | null>(null)
const camOn = ref(false)
const camError = ref('')
let stream: MediaStream | null = null
let rafId = 0
let scanning = false

async function startCamera() {
  camError.value = ''
  if (!navigator.mediaDevices?.getUserMedia) {
    camError.value = '当前浏览器不支持摄像头（需 HTTPS 环境）'
    return
  }
  try {
    stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: { ideal: 'environment' }, width: { ideal: 1280 }, height: { ideal: 720 } },
      audio: false,
    })
    const v = videoEl.value!
    v.srcObject = stream
    await v.play()
    camOn.value = true
    scanLoop()
  } catch (e: any) {
    camOn.value = false
    camError.value =
      e?.name === 'NotAllowedError' ? '摄像头权限被拒绝，请在浏览器设置中允许访问' : '无法开启摄像头：' + (e?.message || e)
  }
}

function stopCamera() {
  camOn.value = false
  cancelAnimationFrame(rafId)
  stream?.getTracks().forEach((t) => t.stop())
  stream = null
}

async function scanLoop() {
  const v = videoEl.value
  if (!v || !camOn.value || scanning || v.readyState < 2) {
    if (camOn.value) rafId = requestAnimationFrame(scanLoop)
    return
  }
  scanning = true
  try {
    const r = await decodeFromImage(v, v.videoWidth, v.videoHeight)
    if (r) {
      decoded.value = r
      navigator.vibrate?.(60)
      showToast('识别成功 ✅')
      stopCamera()
    }
  } catch {
    /* ignore frame errors */
  }
  scanning = false
  if (camOn.value) rafId = requestAnimationFrame(scanLoop)
}

function switchTab(t: 'gen' | 'scan') {
  if (tab.value === t) return
  if (t !== 'scan') stopCamera()
  tab.value = t
  if (t === 'gen') nextTick(renderQR)
}

async function copyText() {
  try {
    await navigator.clipboard.writeText(decoded.value)
    showToast('已复制 ✅')
  } catch {
    showToast('复制失败，请手动选择复制')
  }
}

onMounted(() => {
  if (tab.value === 'gen') renderQR()
})

onBeforeUnmount(() => {
  stopCamera()
  if (preview.value) URL.revokeObjectURL(preview.value)
})
</script>

<style scoped>
.back {
  display: inline-block;
  font-size: 13px;
  color: var(--muted);
  margin-bottom: 14px;
  transition: color 0.15s;
}
.back:hover {
  color: var(--accent-soft);
}

.tabs {
  max-width: 360px;
  margin-bottom: 22px;
}

.layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  gap: 26px;
  align-items: start;
}

.panel {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 22px;
}

.field {
  display: block;
  margin-bottom: 16px;
}

.label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12.5px;
  color: var(--text);
  margin-bottom: 7px;
  font-weight: 500;
}
.label em {
  font-style: normal;
  font-size: 10px;
  color: #fff;
  background: var(--accent-soft);
  padding: 1px 6px;
  border-radius: 4px;
}

textarea {
  width: 100%;
  background: var(--bg-soft);
  border: 1px solid var(--line);
  color: var(--text);
  border-radius: 10px;
  padding: 11px 13px;
  font-size: 14px;
  line-height: 1.7;
  resize: vertical;
  outline: none;
  transition: border-color 0.16s;
  min-height: 130px;
}
textarea:focus {
  border-color: rgba(255, 106, 43, 0.6);
}

.hint {
  display: block;
  text-align: right;
  font-size: 11px;
  color: var(--muted);
  margin: 5px 0 0;
}

.row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.seg {
  display: flex;
  background: var(--bg-soft);
  border: 1px solid var(--line);
  border-radius: 9px;
  overflow: hidden;
}
.seg button {
  flex: 1;
  border: 0;
  background: transparent;
  color: var(--muted);
  font-size: 12.5px;
  padding: 10px 0;
  transition: all 0.15s;
  cursor: pointer;
}
.seg button.on {
  background: var(--accent-dim);
  color: var(--accent-soft);
  font-weight: 600;
}

.colors {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  min-height: 38px;
}
.dot {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 2px solid transparent;
  padding: 0;
  cursor: pointer;
  transition: transform 0.15s;
}
.dot:hover {
  transform: scale(1.1);
}
.dot.on {
  border-color: var(--accent);
  box-shadow: 0 0 0 2px var(--accent-dim);
}
.colors input[type='color'] {
  width: 28px;
  height: 28px;
  border: 1px solid var(--line);
  border-radius: 6px;
  background: transparent;
  padding: 2px;
  cursor: pointer;
}

.result-wrap {
  position: sticky;
  top: 88px;
}

.qr-box {
  position: relative;
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  min-height: 340px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.qr-canvas {
  max-width: 100%;
  height: auto;
  border-radius: 8px;
  background: #fff;
}
.qr-canvas.empty {
  display: none;
}
.qr-placeholder {
  color: var(--muted);
  font-size: 13px;
  text-align: center;
  padding: 0 20px;
}

.err {
  color: #ff6a2b;
  font-size: 12.5px;
  margin: 10px 0 0;
}

.actions {
  display: flex;
  gap: 10px;
}
.btn-primary {
  flex: 1;
  border: 0;
  border-radius: 10px;
  padding: 12px 0;
  font-size: 14px;
  font-weight: 600;
  background: linear-gradient(100deg, var(--accent), #ff9d3d);
  color: #fff;
  box-shadow: 0 6px 18px rgba(255, 106, 43, 0.28);
  transition: all 0.16s;
  cursor: pointer;
}
.btn-primary:hover:not(:disabled) {
  filter: brightness(1.06);
  transform: translateY(-1px);
}
.btn-primary:disabled {
  opacity: 0.45;
  cursor: not-allowed;
  box-shadow: none;
}
.btn-ghost {
  flex: 1;
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 12px 0;
  font-size: 14px;
  font-weight: 600;
  background: var(--bg-soft);
  color: var(--text);
  transition: all 0.16s;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
}
.btn-ghost:hover:not(:disabled) {
  border-color: rgba(255, 106, 43, 0.5);
  color: var(--accent-soft);
}
.btn-ghost:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

/* 摄像头 */
.cam-view {
  position: relative;
  width: 100%;
  aspect-ratio: 4 / 3;
  background: #000;
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}
.cam-video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.cam-frame {
  position: absolute;
  width: 60%;
  aspect-ratio: 1;
  border: 2px solid rgba(255, 122, 26, 0.9);
  border-radius: 14px;
  box-shadow: 0 0 0 9999px rgba(0, 0, 0, 0.35);
  pointer-events: none;
}
.cam-tip {
  position: absolute;
  color: #ddd;
  font-size: 13px;
  text-align: center;
  padding: 0 24px;
  line-height: 1.7;
}

/* 上传 */
.upload-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border: 2px dashed var(--line);
  border-radius: 12px;
  padding: 44px 16px;
  color: var(--muted);
  font-size: 13.5px;
  cursor: pointer;
  transition: all 0.16s;
  text-align: center;
}
.upload-area:hover,
.upload-area.dragging {
  border-color: var(--accent);
  background: var(--accent-dim);
  color: var(--accent-soft);
}
.upload-icon {
  font-size: 34px;
}
.upload-sub {
  font-size: 11.5px;
  opacity: 0.75;
}

.result-head {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: var(--muted);
  margin-bottom: 10px;
}
.dim {
  opacity: 0.6;
}
.result-box {
  background: var(--panel-2);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 18px;
  font-family: ui-monospace, 'SFMono-Regular', Menlo, Consolas, monospace;
  font-size: 13.5px;
  line-height: 1.75;
  color: var(--text);
  white-space: pre-wrap;
  word-break: break-all;
  min-height: 140px;
  margin: 0;
}
.result-box.empty {
  color: var(--muted);
  opacity: 0.7;
  font-family: inherit;
  word-break: normal;
}
.preview-img {
  display: block;
  max-width: 100%;
  max-height: 180px;
  margin-top: 14px;
  border-radius: 10px;
  border: 1px solid var(--line);
  object-fit: contain;
}
.as-link {
  font-weight: 600;
}

.toast {
  position: fixed;
  left: 50%;
  bottom: 40px;
  transform: translateX(-50%);
  background: var(--panel);
  border: 1px solid var(--line);
  padding: 10px 18px;
  border-radius: 999px;
  font-size: 13px;
  z-index: 100;
  box-shadow: var(--shadow-hover);
}
.toast-enter-active,
.toast-leave-active {
  transition: opacity 0.2s, transform 0.2s;
}
.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateX(-50%) translateY(8px);
}

@media (max-width: 900px) {
  .layout {
    grid-template-columns: 1fr;
  }
  .result-wrap {
    position: static;
  }
}
@media (max-width: 480px) {
  .row {
    grid-template-columns: 1fr;
  }
  .panel {
    padding: 16px;
  }
}
</style>
