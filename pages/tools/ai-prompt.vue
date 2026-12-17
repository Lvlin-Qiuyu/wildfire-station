<template>
  <div class="page">
    <NuxtLink to="/" class="back">← 返回工具箱</NuxtLink>
    <h1 class="page-title">🤖 摘抄图 AI 提示词</h1>
    <p class="page-sub">
      粘贴一段文字，自动生成可直接喂给 AI 生图模型的提示词。中文字必须一字不差——提示词已经把「限字数、引号圈字、只准用引号内文字」都写死了。
    </p>

    <div class="layout">
      <!-- 左侧：输入 -->
      <section class="panel">
        <label class="field">
          <span class="label">摘抄文字 <em>必填</em></span>
          <textarea
            v-model="quote"
            rows="4"
            maxlength="200"
            placeholder="例如：所谓自由，不是随心所欲，而是自我主宰。"
          ></textarea>
          <span class="hint" :class="{ over: quoteLen > 40 }">
            {{ quoteLen }} / 40 字（超过 40 字 AI 容易写错字）
          </span>
        </label>

        <div class="row">
          <label class="field">
            <span class="label">作者 <span class="opt">选填</span></span>
            <input v-model="author" type="text" maxlength="30" placeholder="例如：康德" />
          </label>
          <label class="field">
            <span class="label">出处 <span class="opt">选填</span></span>
            <input v-model="source" type="text" maxlength="40" placeholder="例如：实践理性批判" />
          </label>
        </div>

        <div class="field">
          <span class="label">背景风格</span>
          <div class="themes">
            <button
              v-for="t in backgrounds"
              :key="t.key"
              class="theme"
              :class="{ on: bg.key === t.key }"
              :style="{ background: t.css, color: t.color }"
              @click="bg = t"
            >
              <span>{{ t.name }}</span>
            </button>
          </div>
        </div>

        <div class="field">
          <span class="label">生图模型</span>
          <div class="seg">
            <button :class="{ on: model === 'cn' }" @click="model = 'cn'">中文模型（推荐）</button>
            <button :class="{ on: model === 'bk' }" @click="model = 'bk'">只画背景（零错字）</button>
          </div>
        </div>

        <div class="actions">
          <button class="btn-primary" :disabled="!quote.trim()" @click="copy">
            📋 复制提示词
          </button>
        </div>
        <p v-if="!quote.trim()" class="warn">先贴一段文字吧 ✍️</p>
      </section>

      <!-- 右侧：结果 -->
      <section class="result-wrap">
        <div class="result-head">
          <span>提示词</span>
          <span class="dim">{{ modelLabel }} · {{ prompt.length }} 字符</span>
        </div>
        <pre class="prompt-box" :class="{ empty: !quote.trim() }">{{ prompt || '在左边贴一段文字，这里会实时生成提示词。' }}</pre>
        <ul class="tips" v-if="model === 'cn'">
          <li>🔍 生成后放大检查，有错字就重生成，别将就</li>
          <li>🎲 同一句多出几张，挑文字全对的那张</li>
          <li>✂️ 模型老出错？切到「只画背景」，文字用语录卡片工具加</li>
        </ul>
        <ul class="tips" v-else>
          <li>🎨 AI 只负责画干净背景，文字自己用「语录卡片」工具或剪映加，100% 不错字</li>
          <li>📐 你可以在 MJ 里把 --ar 3:4 改成 1:1 或 9:16</li>
          <li>🧭 背景图配上大字排版，就是小红书爆款款式</li>
        </ul>
      </section>
    </div>

    <transition name="toast">
      <div v-if="toast" class="toast">{{ toast }}</div>
    </transition>
  </div>
</template>

<script setup lang="ts">
useHead({ title: '摘抄图 AI 提示词 - 野火小站' })

interface Bg {
  key: string
  name: string
  cn: string
  en: string
  css: string
  color: string
  hex: string
}

const backgrounds: Bg[] = [
  { key: 'paper', name: '素纸', cn: '素纸米白，带轻微纸张纹理', en: 'off-white paper texture', css: 'linear-gradient(160deg,#f7f3e9,#e8dfcd)', color: '#3a332a', hex: '#f7f3e9' },
  { key: 'kraft', name: '牛皮', cn: '牛皮纸棕黄，复古纸感', en: 'kraft paper brown', css: 'linear-gradient(160deg,#d8b98a,#b08d5e)', color: '#3d2c17', hex: '#d8b98a' },
  { key: 'night', name: '深夜', cn: '深夜墨蓝，静谧深沉', en: 'deep midnight navy blue', css: 'linear-gradient(160deg,#1b2638,#0d1420)', color: '#e6e2d8', hex: '#141d2b' },
  { key: 'sakura', name: '樱粉', cn: '樱粉嫩色，柔和治愈', en: 'soft sakura pink', css: 'linear-gradient(160deg,#f9e4e8,#e9c4cf)', color: '#5b3038', hex: '#f9e4e8' },
  { key: 'moss', name: '苔绿', cn: '苔绿色，安静自然', en: 'moss green', css: 'linear-gradient(160deg,#dfe8d8,#b7c9a8)', color: '#2f3d28', hex: '#dfe8d8' },
  { key: 'sea', name: '海蓝', cn: '海洋浅蓝，清爽干净', en: 'calm ocean blue', css: 'linear-gradient(160deg,#dcebf3,#b5d4e5)', color: '#1e3a4a', hex: '#dcebf3' },
  { key: 'fire', name: '暖火', cn: '暖橙火色，热烈明亮', en: 'warm amber orange', css: 'linear-gradient(160deg,#ffe0c2,#f6b087)', color: '#5a2c10', hex: '#ffe0c2' },
  { key: 'ink', name: '墨金', cn: '墨黑配金色，高级感', en: 'ink black with subtle gold', css: 'linear-gradient(160deg,#22201c,#12110f)', color: '#d9b877', hex: '#1a1916' },
  { key: 'bamboo', name: '青竹', cn: '青竹淡绿，清雅', en: 'bamboo pale green', css: 'linear-gradient(160deg,#e6f0e4,#c3d9c0)', color: '#2b3f2e', hex: '#e6f0e4' },
  { key: 'dusk', name: '暮紫', cn: '暮紫渐变，温柔夜色', en: 'dusk purple', css: 'linear-gradient(160deg,#e3d8ee,#bda4d6)', color: '#3a2b4d', hex: '#e3d8ee' },
  { key: 'retro', name: '复古', cn: '复古米黄偏暖，旧印刷感', en: 'vintage warm cream', css: 'linear-gradient(160deg,#efe2c6,#d3bf95)', color: '#4a3b1f', hex: '#efe2c6' },
  { key: 'minimal', name: '极简', cn: '极简冷白灰，干净留白', en: 'minimal cool light grey', css: 'linear-gradient(160deg,#f4f5f7,#dfe2e6)', color: '#2b2f36', hex: '#f4f5f7' },
]

const quote = ref('')
const author = ref('')
const source = ref('')
const bg = ref<Bg>(backgrounds[0])
const model = ref<'cn' | 'bk'>('cn')
const toast = ref('')

const quoteLen = computed(() => quote.value.replace(/\s/g, '').length)
const modelLabel = computed(() => (model.value === 'cn' ? '中文模型：即梦/通义万相/可灵' : 'Midjourney / Flux / DALL·E'))

const signature = computed(() => {
  const a = author.value.trim()
  const s = source.value.trim()
  if (a && s) return `${a} / ${s}`
  return a || s || ''
})

const prompt = computed(() => {
  const q = quote.value.trim()
  if (!q) return ''

  if (model.value === 'cn') {
    const sign = signature.value ? `\n右下角或末尾用小字标注——${signature.value}。` : ''
    return `生成一张小红书摘抄卡片图，3:4 竖版，极简文艺风。
画面正中是一段中文文字，必须一字不差地准确显示：
"${q}"
文字用衬线体（宋体/明朝体），居中排版，字号大、行距舒展，颜色深灰或墨黑。
背景是${bg.value.cn}纯色带轻微纸张质感，留白充足。${sign}
整体干净、克制、高级感，不要多余装饰、不要插画、不要水印、不要英文。
任何文字只能来自上面引号里的内容，禁止生成其他文字。`
  }

  const sign = signature.value
    ? `\nBackground only, leave empty space; a small caption "${signature.value}" will be added later — do NOT render it.`
    : ''
  return `minimalist paper texture background for a quote card, 3:4 vertical, ${bg.value.en} (${bg.value.hex}) solid color with subtle grain, soft natural lighting, lots of empty space in the center for text, elegant, calm, no text, no letters, no watermark --ar 3:4${sign}`
})

async function copy() {
  if (!prompt.value) return
  try {
    await navigator.clipboard.writeText(prompt.value)
    showToast('提示词已复制 ✅')
  } catch {
    const el = document.createElement('textarea')
    el.value = prompt.value
    el.style.position = 'fixed'
    el.style.opacity = '0'
    document.body.appendChild(el)
    el.select()
    document.execCommand('copy')
    document.body.removeChild(el)
    showToast('提示词已复制 ✅')
  }
}

let timer: ReturnType<typeof setTimeout> | null = null
function showToast(msg: string) {
  toast.value = msg
  if (timer) clearTimeout(timer)
  timer = setTimeout(() => (toast.value = ''), 1800)
}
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

.opt {
  font-size: 10px;
  color: var(--muted);
}

textarea,
input[type='text'] {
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
}

textarea:focus,
input[type='text']:focus {
  border-color: rgba(255, 106, 43, 0.6);
}

textarea {
  min-height: 96px;
}

.hint {
  display: block;
  text-align: right;
  font-size: 11px;
  color: var(--muted);
  margin-top: 4px;
}
.hint.over {
  color: #ff6a2b;
}

.row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.themes {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 7px;
}

.theme {
  position: relative;
  border: 2px solid transparent;
  border-radius: 9px;
  height: 46px;
  font-size: 11px;
  font-weight: 600;
  padding: 0;
  letter-spacing: 0.5px;
  transition: transform 0.15s, border-color 0.15s, box-shadow 0.15s;
}

.theme:hover {
  transform: translateY(-2px);
}

.theme.on {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(255, 106, 43, 0.18);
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
}

.seg button.on {
  background: var(--accent-dim);
  color: var(--accent-soft);
  font-weight: 600;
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

.warn {
  font-size: 12px;
  color: var(--muted);
  text-align: center;
  margin: 10px 0 0;
}

.result-wrap {
  position: sticky;
  top: 88px;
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

.prompt-box {
  background: var(--panel-2);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 18px;
  font-family: ui-monospace, 'SFMono-Regular', Menlo, Consolas, monospace;
  font-size: 13px;
  line-height: 1.75;
  color: var(--text);
  white-space: pre-wrap;
  word-break: break-word;
  min-height: 220px;
  margin: 0;
}

.prompt-box.empty {
  color: var(--muted);
  opacity: 0.7;
  font-family: inherit;
}

.tips {
  list-style: none;
  padding: 0;
  margin: 14px 0 0;
  font-size: 12.5px;
  color: var(--muted);
  line-height: 2;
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
  .themes {
    grid-template-columns: repeat(3, 1fr);
  }
  .panel {
    padding: 16px;
  }
}
</style>
