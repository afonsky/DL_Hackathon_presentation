<script setup lang="ts">
import { computed, useId } from 'vue'

const props = defineProps<{
  curves: number[][][]
  buoys: { name: string, color: string, elapsed: number }[]
  russian: boolean
}>()

// Unique paint servers for the presenter, audience and overview copies.
const uid = useId()
const positions = [106, 320, 534]
const routes = positions.map((x, i) =>
  `M5 126 Q${(794-x)/2} ${200-27*i} ${787-x} 149`)
const surface = 'M0 105 Q11 102 22 105' + 't22 0'.repeat(41)
const references = computed(() => props.curves.slice(0, 3).map(curve => {
  const values = curve.map(([, f]) => f)
  const high = Math.max(...values)
  const range = high - Math.min(...values)
  const start = curve[0][0]
  const duration = curve[curve.length - 1][0] - start
  return curve.map(([t, f]) => `${116 * (t - start) / duration - 58},${28 + 24 * (high - f) / range}`).join(' ')
}))
</script>

<template>
  <svg viewBox="0 0 916 194" role="img" class="bay" stroke-linecap="round" stroke-linejoin="round"
    :aria-label="russian ? 'Три буя с эталонными сигналами и береговой гидрофон' : 'Three buoys with reference signals and a shore hydrophone'">
    <defs>
      <linearGradient :id="uid + '-sky'" x2="0" y2="1">
        <stop stop-color="#d8effa" />
        <stop offset="1" stop-color="#fff9e9" />
      </linearGradient>
      <linearGradient :id="uid + '-sea'" x2="0" y2="1">
        <stop stop-color="#b3e8ec" />
        <stop offset="1" stop-color="#73bed5" />
      </linearGradient>
      <g :id="uid + '-gull'" stroke="#254960" stroke-width="1.5" fill="#fff">
        <path d="M-19 4 Q-12 0 -7 0 Q-17 -10 -27 -11 Q-15 -15 0 -1 Q10 -16 21 -15 Q9 -10 6 0 Q12 -6 15 0 Q14 4 9 4 Q3 10 -11 4 L-19 7Z"/>
        <path d="M15 -1 L21 1 L15 2" fill="#efa33d" stroke-width="1"/>
        <circle cx="12" cy="0" r="1" fill="#254960" stroke="none"/>
        <path d="M-26 -11 Q-21 -13 -14 -10 L-17 -8Z M20 -15 Q13 -15 8 -11 L11 -9Z" fill="#254960"/>
      </g>
    </defs>

    <!-- Sky and headlands -->
    <path :fill="`url(#${uid}-sky)`" d="M0 0H916V108H0Z"/>
    <circle cx="872" cy="47" r="22" fill="#ffda88"/>
    <path fill="#fff" opacity=".85" d="M155 69q3-10 15-8q8-18 25-6q15-1 18 14Z M377 37q4-8 12-7q13-19 26-1q12-1 15 8Z M836 63q6-10 15-8q11-13 22 0q11-2 17 8Z"/>
    <path fill="#accdd2" d="M0 64Q31 62 68 87T165 91Q205 73 264 91T367 92Q405 85 486 102L612 99Q682 67 765 88L916 69V109H0Z"/>
    <path fill="#78b3ac" d="M0 77Q35 72 85 99L192 104Q260 85 302 101L603 105Q715 84 774 94Q844 91 916 73V108H0Z"/>
    <use :href="'#' + uid + '-gull'" transform="translate(662 33) rotate(-8) scale(.93)"/>
    <use :href="'#' + uid + '-gull'" transform="translate(705 53) rotate(9) scale(.65)"/>

    <!-- Water, light and surface ripples -->
    <path :fill="`url(#${uid}-sea)`" d="M0 105H916V194H0Z"/>
    <path d="M40 105L0 177V194H15L77 105ZM89 105L37 194H55L103 105ZM454 105L397 194H449L493 105ZM509 105L474 194H490L522 105Z" fill="#fff" opacity=".15"/>
    <path stroke="#368fa4" fill="none" stroke-width="1.6" :d="surface"/>
    <g v-for="i in 8" :key="i" :transform="`translate(${(i-1)*114} 0)`" stroke="#f4ffff" fill="none" opacity=".7" stroke-width="1.5">
      <path d="M10 114q6 2 14 0m5 0h4M66 121q8 -2 14 0M44 136h10M85 181h12m4 0h4"/>
    </g>

    <!-- A little whale beneath the first buoy -->
    <g transform="translate(41 139)" stroke="#173f60" stroke-width="1.6">
      <g stroke="white" fill="#ddfaff" fill-opacity=".4" stroke-width="1.2">
        <circle cx="-5" cy="11" r="3"/><circle cx="-12" cy="2" r="4.3"/><circle cx="-7" cy="-7" r="1.6"/>
      </g>
      <path fill="#457eb5" d="M1 22C1 1 32 -5 47 12Q61 28 72 15Q61 12 62 2Q72 1 76 9Q81 1 91 4Q89 15 79 16Q70 46 27 42C12 41 1 35 1 22Z"/>
      <path fill="#e1f7f9" stroke="none" d="M3 27Q10 32 22 29Q39 24 48 32Q53 36 66 32Q52 44 24 41Q7 39 3 27"/>
      <path d="M3 27Q12 33 21 27M20 25l2 3" fill="none"/>
      <path fill="#336498" d="M35 26Q41 35 54 35Q52 26 42 23"/>
      <circle cx="17" cy="19" r="3.3" fill="#102e4c"/>
      <circle cx="18" cy="18" r="1.3" fill="white" stroke="none"/>
      <ellipse cx="24" cy="23" rx="3.7" ry="1.9" fill="#ffb5a0" stroke="none"/>
      <path d="M12 11Q18 6 26 7" stroke="#97d3f0" stroke-width="2.6" fill="none"/>
    </g>

    <!-- Shore station and suspended receiver -->
    <g stroke="#284b5d" stroke-width="1.7">
      <path d="M891 99L916 90V194H864L886 150Z" fill="#7fa3a6" stroke="none"/>
      <path d="M818 97V129M850 97V133M882 97V127" stroke-width="5"/>
      <path d="M773 92H916V99H773Z" fill="#ad8060"/>
      <path d="M782 92V62H833V92Z" fill="#fff8e4"/>
      <path d="M817 46V30l6 -4M776 62L807 45L839 62Z" fill="#ed8050"/>
      <path d="M788 69H802V81H788ZM795 69V81M812 92V70H824V92Z" fill="#77b6c8"/>
      <path d="M794 99V149" />
      <rect x="789" y="139" width="10" height="19" rx="5" fill="#213f58"/>
      <path d="M790 146H798" stroke="#fff"/>
    </g>
    <text x="805" y="20">{{ russian ? 'Станция' : 'Station' }}</text>
    <text x="794" y="180">{{ russian ? 'Гидрофон' : 'Hydrophone' }}</text>

    <g v-for="({ name, color, elapsed }, i) in buoys" :key="name" :transform="`translate(${positions[i]} 0)`">
      <text y="20">{{ russian ? 'Буй' : 'Buoy' }} {{ name }}</text>
      <polyline :points="references[i]" fill="none" stroke-width="3" :stroke="color"/>
      <g stroke="#284b5d" stroke-width="1.7" :fill="color">
        <path d="M0 66V106M-10 98L-4 76H4L10 98M-7 92L6 82H-6L7 92" fill="none"/>
        <path d="M-6 71H6V77H-6Z M-18 103L-12 96H12L18 103L12 110H-12Z"/>
        <path d="M-15 103H15" stroke="#fff" stroke-width="3"/>
        <path d="M0 110V127"/>
        <rect x="-3.5" y="121" width="7" height="9" rx="2" fill="#294a60"/>
        <circle cy="64" r="3.5" :fill="elapsed >= 0 ? color : '#97abb8'"/>
      </g>
      <g v-if="elapsed >= 0" :stroke="color" fill="none">
        <circle cy="64" r="7" stroke-width="2"/>
        <circle cy="64" r="11" opacity=".36" stroke-width="2"/>
        <path :d="routes[i]" stroke="#e1f8fb" stroke-width="5"/>
        <path :d="routes[i]" stroke-width="2.5"/>
        <path :d="routes[i]" stroke-width="7" pathLength="36"
          stroke-dasharray="0.01 11.99" :stroke-dashoffset="-(elapsed % 12)"/>
      </g>
    </g>
  </svg>
</template>

<style scoped>
.bay { display: block; width: 100%; border-radius: 8px; }
text { font: 600 15px system-ui, sans-serif; fill: #183b52; text-anchor: middle; }
</style>
