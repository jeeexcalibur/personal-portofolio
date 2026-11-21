<script setup lang="ts">
import { certificates } from '~/data/portfolio'

const rail = ref<HTMLElement | null>(null)
const active = ref(0)
const distances = ref<number[]>(certificates.map(() => 0))
const progress = ref(0)
let frame = 0

const pad = (value: number) => String(value).padStart(2, '0')

const measure = () => {
  const el = rail.value
  if (!el) return
  const railRect = el.getBoundingClientRect()
  const center = railRect.left + railRect.width / 2
  const half = railRect.width / 2 || 1
  const cards = Array.from(el.querySelectorAll<HTMLElement>('.cert-card'))
  const next = cards.map((card) => {
    const rect = card.getBoundingClientRect()
    return Math.min(1, Math.abs(rect.left + rect.width / 2 - center) / half)
  })
  distances.value = next
  const scrollable = el.scrollWidth - el.clientWidth
  progress.value = scrollable > 4 ? Math.min(1, Math.max(0, el.scrollLeft / scrollable)) : 1
  let best = 0
  next.forEach((distance, index) => { if (distance < next[best]) best = index })
  active.value = best
}

const onScroll = () => {
  if (frame) return
  frame = requestAnimationFrame(() => {
    frame = 0
    measure()
  })
}

const scrollToIndex = (index: number) => {
  const el = rail.value
  if (!el) return
  const card = el.querySelectorAll<HTMLElement>('.cert-card')[index]
  if (!card) return
  el.scrollTo({ left: card.offsetLeft - (el.clientWidth - card.clientWidth) / 2, behavior: 'smooth' })
}

const step = (direction: number) => {
  const next = Math.min(certificates.length - 1, Math.max(0, active.value + direction))
  scrollToIndex(next)
}

// drag-to-scroll untuk mouse; sentuhan pakai scroll native.
// pointer capture baru diambil setelah gerakan melewati ambang, supaya klik biasa
// tetap mendarat di kartu dan bukan di rail.
let dragging = false
let captured = false
let startX = 0
let startLeft = 0
let movedPx = 0

const onPointerDown = (event: PointerEvent) => {
  if (event.pointerType === 'touch') return
  const el = rail.value
  if (!el) return
  dragging = true
  captured = false
  movedPx = 0
  startX = event.clientX
  startLeft = el.scrollLeft
}
const onPointerMove = (event: PointerEvent) => {
  const el = rail.value
  if (!dragging || !el) return
  const delta = event.clientX - startX
  movedPx = Math.max(movedPx, Math.abs(delta))
  if (!captured && Math.abs(delta) > 6) {
    captured = true
    el.setPointerCapture(event.pointerId)
  }
  if (captured) el.scrollLeft = startLeft - delta
}
const onPointerUp = (event: PointerEvent) => {
  const el = rail.value
  if (captured && el && el.hasPointerCapture?.(event.pointerId)) el.releasePointerCapture(event.pointerId)
  dragging = false
  window.setTimeout(() => {
    captured = false
    movedPx = 0
  }, 140)
}

const select = (index: number) => {
  if (movedPx > 8) { movedPx = 0; return }
  if (index !== active.value) { scrollToIndex(index); return }
  const pdf = certificates[index].pdf
  window.open(pdf, '_blank', 'noopener')
}

const current = computed(() => certificates[active.value] ?? certificates[0])

onMounted(() => {
  useReveal()
  window.addEventListener('resize', measure)
  measure()
})
onBeforeUnmount(() => window.removeEventListener('resize', measure))
</script>

<template>
  <section id="certificates" class="section certificates-section reveal">
    <div class="certificates-head section-head reveal">
      <span class="certificates-background-word" aria-hidden="true">CERTIFICATION</span>
      <div><p class="section-kicker">VERIFIED TRAINING</p><h2>CERTIFICATIONS</h2></div>
      <p>Courses and exams completed in 2026 — cloud, networking, and secure development. Drag the strip, then open any certificate as a PDF.</p>
    </div>

    <div class="certificates-stage">
      <div
        ref="rail"
        class="certificates-rail"
        tabindex="0"
        role="group"
        aria-label="Certificates"
        @scroll="onScroll"
        @pointerdown="onPointerDown"
        @pointermove="onPointerMove"
        @pointerup="onPointerUp"
        @pointercancel="onPointerUp"
        @pointerleave="onPointerUp"
        @keydown.left.prevent="step(-1)"
        @keydown.right.prevent="step(1)"
      >
        <article
          v-for="(cert, index) in certificates"
          :key="cert.title"
          class="cert-card"
          :class="{ 'is-active': index === active }"
          :style="{
            transform: `scale(${1 - 0.13 * (distances[index] ?? 0)}) translateY(${10 * (distances[index] ?? 0)}px)`,
            opacity: String(1 - 0.5 * (distances[index] ?? 0)),
            zIndex: String(100 - Math.round((distances[index] ?? 0) * 40))
          }"
          @click="select(index)"
        >
          <img :src="cert.preview" :alt="`${cert.title} certificate`" loading="lazy" decoding="async" draggable="false" />
        </article>
      </div>
      <div class="certificates-progress" aria-hidden="true"><span :style="{ width: `${Math.max(6, progress * 100)}%` }"></span></div>
    </div>

    <div class="certificates-caption">
      <div class="certificates-meta">
        <span class="certificates-count">{{ pad(active + 1) }} / {{ pad(certificates.length) }}</span>
        <span>{{ current.issuer }}</span>
        <span>{{ current.date }}</span>
        <span v-if="current.pages">{{ current.pages }} {{ current.pages === 1 ? 'page' : 'pages' }}</span>
      </div>
      <h3>{{ current.title }}</h3>
      <p v-if="current.note">{{ current.note }}</p>
      <p v-if="current.credentialId" class="certificates-id">CREDENTIAL ID · {{ current.credentialId }}</p>
      <div class="certificates-actions">
        <a :href="current.pdf" target="_blank" rel="noopener noreferrer" class="certificates-cta">VIEW CERTIFICATE <span>↗</span></a>
        <a v-if="current.verifyUrl" :href="current.verifyUrl" target="_blank" rel="noopener noreferrer" class="certificates-verify">VERIFY ONLINE ↗</a>
        <div class="certificates-arrows">
          <button type="button" :disabled="active === 0" aria-label="Previous certificate" @click="step(-1)">←</button>
          <button type="button" :disabled="active === certificates.length - 1" aria-label="Next certificate" @click="step(1)">→</button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.certificates-section {
  background: var(--paper);
  overflow: hidden;
  position: relative;
}
.certificates-background-word {
  color: rgba(30, 30, 30, 0.045);
  font-size: clamp(44px, 13vw, 190px);
  font-weight: 800;
  left: 50%;
  letter-spacing: -0.1em;
  line-height: 0.9;
  margin: 0;
  pointer-events: none;
  position: absolute;
  text-align: center;
  top: 50%;
  transform: translate(-50%, -50%);
  white-space: nowrap;
  width: max-content;
  z-index: 0;
}
.certificates-head {
  align-items: end;
  display: flex;
  gap: 40px;
  justify-content: space-between;
  margin: 0 auto;
  max-width: 1295px;
  position: relative;
  width: calc(100% - 96px);
  z-index: 1;
}
.certificates-head > div,
.certificates-head > p { position: relative; z-index: 1; }
.certificates-head h2 {
  font-size: clamp(26px, 2.8vw, 42px);
  font-weight: 500;
  letter-spacing: -0.08em;
  line-height: 0.9;
  margin: 12px 0 0;
}
.certificates-head > p {
  color: var(--muted);
  font-size: 14px;
  line-height: 1.5;
  margin: 0;
  max-width: 380px;
}

.certificates-stage {
  margin-top: 64px;
  position: relative;
  z-index: 1;
}
.certificates-rail {
  --card-w: clamp(280px, 42vw, 620px);
  cursor: grab;
  display: flex;
  gap: 0;
  margin-left: calc(50% - 50vw);
  overflow-x: auto;
  overflow-y: hidden;
  padding: 18px calc(50vw - var(--card-w) / 2) 42px;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
  width: 100vw;
}
.certificates-rail::-webkit-scrollbar { display: none; }
.certificates-rail:active { cursor: grabbing; }
.certificates-rail:focus-visible { outline: 2px solid var(--ink, #151515); outline-offset: -4px; }
.cert-card {
  background: #fdfdfb;
  border: 1px solid var(--line);
  border-radius: 3px;
  box-shadow: 0 6px 18px rgba(21, 21, 21, 0.06);
  flex: 0 0 var(--card-w);
  overflow: hidden;
  scroll-snap-align: center;
  position: relative;
  transition: box-shadow 0.4s ease, transform 0.25s ease-out, opacity 0.25s ease-out;
  user-select: none;
}
.cert-card + .cert-card { margin-left: -46px; }
.cert-card:not(.is-active) { filter: saturate(0.92); }
.cert-card:hover { box-shadow: 0 10px 26px rgba(21, 21, 21, 0.1); }
.cert-card.is-active { box-shadow: 0 22px 54px rgba(21, 21, 21, 0.16); }
.cert-card img {
  aspect-ratio: 1.414 / 1;
  display: block;
  height: auto;
  object-fit: cover;
  pointer-events: none;
  width: 100%;
}

.certificates-progress {
  background: rgba(21, 21, 21, 0.1);
  height: 1px;
  margin: 0 auto;
  max-width: 1295px;
  position: relative;
  width: calc(100% - 96px);
}
.certificates-progress span {
  background: var(--ink, #151515);
  display: block;
  height: 1px;
  transition: width 0.2s ease-out;
}
.certificates-caption {
  margin: 26px auto 0;
  max-width: 860px;
  padding: 0 24px;
  position: relative;
  text-align: center;
  z-index: 1;
}
.certificates-meta {
  color: var(--muted);
  display: flex;
  flex-wrap: wrap;
  font-size: 10px;
  gap: 8px 18px;
  justify-content: center;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}
.certificates-count { color: var(--ink, #151515); font-weight: 700; }
.certificates-caption h3 {
  font-size: clamp(20px, 2.2vw, 30px);
  min-height: 2.3em;
  font-weight: 500;
  letter-spacing: -0.04em;
  line-height: 1.15;
  margin: 20px 0 0;
}
.certificates-caption > p {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.55;
  margin: 12px auto 0;
  max-width: 520px;
}
.certificates-id {
  font-size: 10px !important;
  letter-spacing: 0.14em;
  margin-top: 14px !important;
  text-transform: uppercase;
  word-break: break-all;
}
.certificates-actions {
  align-items: center;
  display: flex;
  flex-wrap: wrap;
  gap: 12px 20px;
  justify-content: center;
  margin-top: 26px;
}
.certificates-cta {
  align-items: center;
  border: 1px solid var(--ink, #151515);
  color: var(--ink, #151515);
  display: inline-flex;
  font-size: 10px;
  font-weight: 700;
  gap: 8px;
  letter-spacing: 0.16em;
  padding: 13px 22px;
  text-decoration: none;
  transition: background 0.25s ease, color 0.25s ease;
}
.certificates-cta:hover { background: var(--ink, #151515); color: var(--paper, #e9e9e6); }
.certificates-verify {
  color: var(--muted);
  font-size: 10px;
  letter-spacing: 0.16em;
  text-decoration: none;
  border-bottom: 1px solid transparent;
  transition: border-color 0.25s ease, color 0.25s ease;
}
.certificates-verify:hover { border-color: currentColor; color: var(--ink, #151515); }
.certificates-arrows { display: flex; gap: 8px; }
.certificates-arrows button {
  background: transparent;
  border: 1px solid var(--line);
  border-radius: 999px;
  color: var(--ink, #151515);
  cursor: pointer;
  font-size: 13px;
  height: 38px;
  transition: background 0.25s ease, opacity 0.25s ease;
  width: 38px;
}
.certificates-arrows button:hover:not(:disabled) { background: rgba(21, 21, 21, 0.06); }
.certificates-arrows button:disabled { cursor: default; opacity: 0.3; }

@media (max-width: 800px) {
  .certificates-head { align-items: start; display: block; width: calc(100% - 40px); }
  .certificates-head > p { margin-top: 16px; max-width: 100%; }
  .certificates-stage { margin-top: 36px; }
  .certificates-rail { --card-w: min(84vw, 520px); padding-bottom: 28px; }
  .cert-card + .cert-card { margin-left: -22px; }
  .certificates-caption { padding: 0 20px; }
  .certificates-progress { width: calc(100% - 40px); }
  .certificates-caption h3 { min-height: 0; }
  .certificates-actions { margin-top: 22px; }
}
</style>
