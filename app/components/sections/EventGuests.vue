<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const AUTOPLAY_INTERVAL = 4200

const guestList = computed(() =>
  ['test1', 'test2', 'test3'].map((name, index) => ({
    name,
    desc: t(`event.guests.items.${name}.desc`),
    position: ['18% 50%', '50% 50%', '82% 50%'][index],
  }))
)

const activeIndex = ref(0)
let autoTimer = null
let autoEnabled = false

function clearTimer() {
  if (autoTimer) {
    clearInterval(autoTimer)
    autoTimer = null
  }
}

function scheduleAuto() {
  clearTimer()
  if (!autoEnabled) return
  autoTimer = setInterval(() => {
    if (document.hidden) return
    activeIndex.value = (activeIndex.value + 1) % guestList.value.length
  }, AUTOPLAY_INTERVAL)
}

function handleSectionEnter(event) {
  if (event.pointerType === 'mouse') clearTimer()
}

function handleSectionLeave(event) {
  if (event.pointerType === 'mouse') scheduleAuto()
}

function handlePanelEnter(index, event) {
  if (event.pointerType !== 'mouse') return
  activeIndex.value = index
}

function selectGuest(index) {
  activeIndex.value = index
  autoEnabled = false
  clearTimer()
}

onMounted(() => {
  autoEnabled = !window.matchMedia('(prefers-reduced-motion: reduce)').matches
  scheduleAuto()
})

onUnmounted(clearTimer)
</script>

<template>
  <section
    class="guests-section"
    :aria-label="$t('event.guests.title')"
    @pointerenter="handleSectionEnter"
    @pointerleave="handleSectionLeave"
  >
    <div class="guests-container">
      <SectionTitle :title="$t('event.guests.title')" />

      <div class="guests-panels">
        <article
          v-for="(guest, index) in guestList"
          :key="guest.name"
          class="guest-panel"
          :class="{ 'is-active': index === activeIndex }"
          role="button"
          tabindex="0"
          :aria-expanded="index === activeIndex"
          :aria-label="guest.name"
          @pointerenter="handlePanelEnter(index, $event)"
          @click="selectGuest(index)"
          @focus="selectGuest(index)"
          @keydown.enter.prevent="selectGuest(index)"
          @keydown.space.prevent="selectGuest(index)"
        >
          <div class="guest-bg" :style="{ backgroundPosition: guest.position }"></div>
          <div class="guest-shade"></div>
          <div class="guest-info">
            <h3 class="guest-name">{{ guest.name }}</h3>
            <div class="guest-desc-wrap">
              <div class="guest-desc">
                <p class="guest-desc-text">{{ guest.desc }}</p>
              </div>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.guests-section {
  padding: 28px 0 110px;
}

.guests-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.guests-panels {
  display: flex;
  gap: 14px;
  height: clamp(440px, 62vh, 580px);
}

.guest-panel {
  --collapsed-w: 84px;
  --info-x: 28px;
  --name-size: clamp(2rem, 2.6vw, 2.4rem);
  --name-shift: calc(var(--collapsed-w) / 2 - var(--info-x) + var(--name-size) * 1.05 / 2);
  position: relative;
  flex: 0 0 var(--collapsed-w);
  min-width: 0;
  border-radius: 18px;
  overflow: hidden;
  cursor: pointer;
  background: #16233f;
  transition:
    flex-grow 0.85s cubic-bezier(0.22, 1, 0.36, 1),
    flex-basis 0.85s cubic-bezier(0.22, 1, 0.36, 1);
  -webkit-tap-highlight-color: transparent;
}

.guest-panel.is-active {
  flex: 1 1 0%;
}

.guest-panel:focus-visible {
  outline: 2px solid #3498db;
  outline-offset: 3px;
}

.guest-bg {
  position: absolute;
  inset: 0;
  background-image: url('/img/hero-bg.jpg');
  background-size: cover;
  background-repeat: no-repeat;
  transform: scale(1.12);
  filter: brightness(0.82) saturate(0.92);
  transition:
    transform 1.1s cubic-bezier(0.22, 1, 0.36, 1),
    filter 0.8s ease;
  will-change: transform;
}

.guest-panel.is-active .guest-bg {
  transform: scale(1.02);
  filter: brightness(1) saturate(1);
}

.guest-shade {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(6, 12, 26, 0.86) 0%,
    rgba(6, 12, 26, 0.38) 44%,
    rgba(6, 12, 26, 0.14) 100%
  );
  opacity: 1;
  transition: opacity 0.7s ease;
}

.guest-panel:not(.is-active) .guest-shade {
  background: linear-gradient(
    to top,
    rgba(6, 12, 26, 0.82) 0%,
    rgba(6, 12, 26, 0.42) 55%,
    rgba(6, 12, 26, 0.24) 100%
  );
}

.guest-info {
  position: absolute;
  left: var(--info-x);
  right: var(--info-x);
  bottom: 28px;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  color: #fff;
  pointer-events: none;
}

.guest-name {
  font-size: var(--name-size);
  line-height: 1.05;
  font-weight: 700;
  letter-spacing: 0.01em;
  white-space: nowrap;
  color: #fff;
  text-shadow: 0 4px 18px rgba(0, 0, 0, 0.45);
  transform-origin: left bottom;
  transform: translateX(var(--name-shift)) rotate(-90deg);
  transition:
    transform 0.85s cubic-bezier(0.22, 1, 0.36, 1),
    font-size 0.85s cubic-bezier(0.22, 1, 0.36, 1);
  will-change: transform;
}

.guest-panel.is-active .guest-name {
  font-size: clamp(2.75rem, 4.2vw, 4rem);
  transform: translateX(0) rotate(0deg);
}

.guest-desc-wrap {
  display: grid;
  grid-template-rows: 0fr;
  width: 100%;
  opacity: 0;
  transition:
    grid-template-rows 0.6s cubic-bezier(0.22, 1, 0.36, 1),
    opacity 0.3s ease;
}

.guest-panel.is-active .guest-desc-wrap {
  grid-template-rows: 1fr;
  opacity: 1;
  transition:
    grid-template-rows 0.75s cubic-bezier(0.22, 1, 0.36, 1) 0.08s,
    opacity 0.45s ease 0.18s;
}

.guest-desc {
  min-height: 0;
  overflow: hidden;
}

.guest-desc-text {
  max-width: 460px;
  padding-top: 14px;
  font-size: 0.98rem;
  line-height: 1.75;
  color: rgba(255, 255, 255, 0.86);
  transform: translateY(10px);
  transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
}

.guest-panel.is-active .guest-desc-text {
  transform: translateY(0);
  transition-delay: 0.08s;
}

@media (prefers-reduced-motion: reduce) {
  .guest-panel,
  .guest-bg,
  .guest-name,
  .guest-desc-wrap,
  .guest-desc-text {
    transition-duration: 0.01ms !important;
    transition-delay: 0ms !important;
  }
}

@media (max-width: 768px) {
  .guests-section {
    padding: 12px 0 70px;
  }

  .guests-panels {
    gap: 8px;
    height: 450px;
  }

  .guest-panel {
    --collapsed-w: 56px;
    --info-x: 16px;
    --name-size: 1.35rem;
    border-radius: 14px;
  }

  .guest-info {
    bottom: 18px;
  }

  .guest-panel.is-active .guest-name {
    font-size: 2.2rem;
  }

  .guest-desc-text {
    max-width: 300px;
    padding-top: 10px;
    font-size: 0.85rem;
    line-height: 1.65;
  }
}
</style>
