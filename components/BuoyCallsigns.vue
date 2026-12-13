<script setup lang="ts">
import { computed, onUnmounted, ref } from 'vue'
import { onSlideLeave } from '@slidev/client'
import episodes from '../data/buoy-callsigns.json'
import BuoyBay from './BuoyBay.vue'

const cases = {
  overlap: { en: 'Overlap', ru: 'Наложение', frame: 33 },
  repeat: { en: 'Repeat', ru: 'Повтор', frame: 39 },
  error: { en: 'Model error', ru: 'Ошибка модели', frame: 14 },
}
type Scenario = keyof typeof cases
const scenario = ref<Scenario>('overlap')
const frame = ref(cases.overlap.frame)
const lang = ref<'en' | 'ru'>('en')
const highlight = ref(true)
const tr = (en: string, ru: string) => lang.value === 'en' ? en : ru
const names = ['A', 'B', 'C']
const colors = ['#155abc', '#bd4c09', '#006f5a']
const entry = computed(() => episodes[scenario.value])
const correct = computed(() => entry.value.pred === entry.value.label)

// Each class encodes an ordered pair of transmitters in base three.
const decode = (code: number) => [Math.floor(code / 3), code % 3]
const pair = (code: number) => decode(code).map(id => names[id]).join(' → ')
const signals = computed(() => decode(entry.value.label).map((id, i) => {
  const [start, end] = entry.value.windows[i]
  const curve = entry.value.curves[i + 3].map(([t, f]) => [(t + 0.5) * 916 / 64, (23.5 - f) * 4])
  const [x, y] = i === 0 ? curve[0] : curve[curve.length - 1]
  const marker = `translate(${x + (i === 0 ? -13 : 13)} ${y})`
  const points = curve.join(' ')
  return { id, start, end, points, marker, label: `${names[id]} · ${start}–${end}` }
}))
const transmitting = computed(() => signals.value.filter(s => frame.value >= s.start && frame.value <= s.end))
const status = computed(() => transmitting.value.length
  ? tr('Transmitting · ', 'Сигнал · ') + transmitting.value.map(s => names[s.id]).join(' + ')
  : tr('Background only', 'Только фон'))
const buoys = computed(() => names.map((name, i) => {
  const active = transmitting.value.find(s => s.id === i)
  return { name, color: colors[i], elapsed: active ? frame.value - active.start : -1 }
}))

// Batch the 24 frequency bins × 64 frames into one SVG path per intensity.
const levels = computed(() => {
  const paths = Array<string>(16).fill('')
  entry.value.mix.forEach((row, f) => row.forEach((value, t) => {
    const level = Math.min(15, Math.round(15 * Math.max(0, value - 14) / 136))
    if (level) paths[level] += `M${t} ${23 - f}h1v1h-1Z`
  }))
  return paths
})

const playing = ref(false)
let timer: ReturnType<typeof setInterval>
let resume = false
function pause() {
  clearInterval(timer)
  playing.value = false
  resume = true
}
function select(key: Scenario) {
  pause()
  scenario.value = key
  frame.value = cases[key].frame
  resume = false
}
function togglePlay() {
  if (playing.value) return pause()
  if (!resume || frame.value === 63) frame.value = 0
  playing.value = true
  timer = setInterval(() => {
    if (++frame.value >= 63) pause()
  }, 115)
}
onSlideLeave(pause)
onUnmounted(pause)
</script>

<template>
  <section class="monitor" :lang="lang">
    <header>
      <h1>{{ tr('Which buoys checked in?', 'Какие буи вышли на связь?') }}</h1>
      <div class="cases">
        <button v-for="(item, key) in cases" :key="key" type="button"
          :aria-pressed="scenario === key" @click="select(key)">{{ item[lang] }}</button>
      </div>
      <button class="language" type="button" @click="lang = lang === 'en' ? 'ru' : 'en'">
        <carbon-language /> {{ tr('RU', 'EN') }}
      </button>
    </header>

    <BuoyBay :curves="entry.curves" :buoys="buoys" :russian="lang === 'ru'" />

    <div class="recording">
      <strong>{{ tr('Simulated hydrophone recording', 'Симуляция записи гидрофона') }}</strong>
      <span>{{ tr('↑ Frequency · Time in frames →', '↑ Частота · Время в кадрах →') }}</span>
      <small v-if="!highlight">{{ tr('Darker cells mean stronger signals', 'Чем темнее, тем сильнее сигнал') }}</small>
      <small v-else>{{ entry.id }} · {{ tr('validation', 'валидация') }}</small>
      <label>
        <input v-model="highlight" type="checkbox">
        {{ tr('Highlight signals', 'Выделить сигналы') }}
      </label>
    </div>

    <div class="chart">
      <svg viewBox="0 0 916 96" role="img" :aria-label="tr('Frequency over time. ', 'Частота во времени. ') + signals.map(s => s.label).join(', ')">
        <g transform="scale(14.3125 4)" shape-rendering="crispEdges" fill="#163a54">
          <path v-for="(path, i) in levels" :key="i" :d="path" :opacity="i / 15 * (highlight ? 0.34 : 0.95)"/>
        </g>
        <path d="M0 24H916M0 48H916M0 72H916" stroke="#193c54" opacity=".12"/>
        <g v-if="highlight" fill="none" stroke-linejoin="round" stroke-linecap="round">
          <g v-for="s in signals" :key="s.start">
            <polyline :points="s.points" stroke="white" stroke-width="6"/>
            <polyline :points="s.points" :stroke="colors[s.id]" stroke-width="3.3"/>
            <g :transform="s.marker">
              <circle r="10" :fill="colors[s.id]" stroke="white" stroke-width="1.5"/>
              <text y="4" fill="white" text-anchor="middle">{{ names[s.id] }}</text>
            </g>
          </g>
        </g>
      </svg>
      <div v-for="s in signals" :key="s.start" class="window" :style="{
        marginLeft: 100 * s.start / 64 + '%', width: 100 * (s.end - s.start + 1) / 64 + '%',
        color: colors[s.id], background: colors[s.id] + '21',
      }">{{ s.label }}</div>
      <div class="cursor" :style="{ left: (frame + 0.5) * 100 / 64 + '%' }"></div>
    </div>
    <div class="ticks"><span v-for="t in [0, 16, 32, 48, 63]" :key="t">{{ t }}</span></div>

    <div class="controls">
      <button type="button" @click="togglePlay">
        <carbon-pause-filled v-if="playing" /><carbon-play-filled-alt v-else />
        {{ playing ? tr('Pause', 'Пауза') : tr('Play', 'Пуск') }}
      </button>
      <input v-model.number="frame" type="range" min="0" max="63" step="1"
        :aria-label="tr('Recording frame', 'Кадр записи')" :aria-valuetext="frame + ' · ' + status"
        @input="pause" @keydown.stop>
      <span>{{ tr('Frame', 'Кадр') }} {{ frame }}</span>
      <strong>{{ status }}</strong>
    </div>

    <div class="results" aria-live="polite">
      <span>{{ tr('CNN prediction', 'Прогноз CNN') }} <b>{{ pair(entry.pred) }}</b></span>
      <span>{{ tr('True order', 'Верный порядок') }} <b>{{ pair(entry.label) }}</b></span>
      <strong v-if="correct"><carbon-checkmark-filled /> {{ tr('Both identified', 'Обе передачи распознаны') }}</strong>
      <strong v-else class="incorrect"><carbon-close-filled /> {{ tr('First transmission misidentified', 'Ошибка в первой передаче') }}</strong>
    </div>
  </section>
</template>

<style scoped>
.monitor {
  background: white;
  color: #17364b;
  padding: 14px 32px 0;
  font: 15px/1.2 system-ui, sans-serif;
  font-variant-numeric: tabular-nums;
  color-scheme: light;
  --accent: #216880;
}
header, .recording, .controls, .results, .ticks, label, button, .results strong {
  display: flex;
  align-items: center;
  gap: 8px;
}
header { height: 44px; margin-bottom: 8px; }
h1 { margin-right: auto; font: 32px/1.1 Georgia, serif; color: #446f80; }
:lang(ru) h1 { font-size: 28px; }
.cases { display: flex; border-radius: 6px; background: #e9f1f5; }
button { font-size: 14px; font-weight: 600; padding: 7px 12px; border-radius: 6px; cursor: pointer; }
.language { padding-inline: 8px; gap: 5px; }
button:hover { background: #d7e8ef; }
button[aria-pressed="true"], .controls button { background: var(--accent); color: white; }
.recording { height: 36px; gap: 18px; font-size: 14px; }
.recording strong { font-size: 17px; }
.recording span, small, .ticks { color: #4a6575; font-size: 13px; }
small { margin-left: auto; }
input, label { accent-color: var(--accent); cursor: pointer; }
input[type=checkbox] { width: 16px; height: 16px; }
.chart { position: relative; }
.chart svg { display: block; width: 100%; background: #eff5f8; }
.chart text { font: 700 12px system-ui, sans-serif; }
.window { margin-top: 2px; text-align: center; font: 650 13px/16px system-ui, sans-serif; border-radius: 3px; }
.cursor { position: absolute; inset-block: 0; width: 2px; margin-left: -1px; background: #102c41; box-shadow: 0 0 0 1px #ffffffbc; }
.ticks { justify-content: space-between; height: 17px; }
.controls { height: 43px; gap: 15px; }
.controls button { justify-content: center; width: 94px; }
.controls button:hover { background: #155469; }
.controls input { flex: 1; }
.controls span { width: 74px; }
.controls strong { width: 195px; text-align: right; }
.results { border-top: 1px solid #b5cfd7; margin-top: 3px; height: 44px; justify-content: space-between; font-size: 16px; }
.results b { font-size: 19px; margin-left: 6px; }
.results strong { color: #007359; }
.results .incorrect { color: #ae4026; }
</style>
