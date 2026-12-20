<script setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t, te } = useI18n()

useHead({ title: computed(() => t('pageTitle.applications')) })

const applicationItems = computed(() => [
  'panel',
  'booth',
  'staff',
  'musician',
].map(key => {
  const desc = t(`applications.items.${key}.desc`)
  const highlightKey = `applications.items.${key}.highlight`
  const highlight = te(highlightKey) ? t(highlightKey) : ''
  const idx = highlight ? desc.indexOf(highlight) : -1
  return {
    title: t(`applications.items.${key}.title`),
    desc,
    highlight: idx === -1 ? '' : highlight,
    before: idx === -1 ? desc : desc.slice(0, idx),
    after: idx === -1 ? '' : desc.slice(idx + highlight.length),
  }
}))
</script>

<template>
  <div class="applications-page">
    <SubpageHero
      :title="$t('applications.hero')"
      :subtitle="$t('applications.heroSub')"
      icon="/img/page/applications.svg"
    />

    <section class="applications-section">
      <div class="applications-container">
        <div class="applications-intro">
          <h2>{{ $t('applications.title') }}</h2>
          <p>{{ $t('applications.intro') }}</p>
        </div>

        <div class="applications-list">
          <article
            v-for="(item, index) in applicationItems"
            :key="index"
            class="application-card"
          >
            <div class="application-info">
              <span class="application-index">{{ String(index + 1).padStart(2, '0') }}</span>
              <div class="application-text">
                <h2>{{ item.title }}</h2>
                <p v-if="item.highlight">{{ item.before }}<span class="rainbow-text" :data-text="item.highlight">{{ item.highlight }}</span>{{ item.after }}</p>
                <p v-else>{{ item.desc }}</p>
              </div>
            </div>
            <BaseButton href="#" variant="section" class="application-btn" disabled>
              {{ $t('applications.formBtn') }}
            </BaseButton>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.applications-page {
  min-height: 100vh;
}
.applications-section {
  padding: 60px 0 100px;
}
.applications-container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 20px;
}
.applications-intro {
  max-width: 760px;
  margin: 0 auto 48px;
  text-align: center;
  color: #555;
}
.applications-intro h2 {
  font-size: 1.5rem;
  color: #2c3e50;
  margin-bottom: 10px;
}
.applications-intro p {
  font-size: 1rem;
  line-height: 1.8;
}
.applications-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.application-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 28px;
  background: #fff;
  border-radius: 14px;
  padding: 28px 32px;
}
.application-info {
  display: flex;
  align-items: center;
  gap: 20px;
  min-width: 0;
}
.application-index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 52px;
  height: 52px;
  flex-shrink: 0;
  border-radius: 50%;
  background: #e2f1ff;
  color: #3498db;
  font-size: 1rem;
  font-weight: 700;
}
.application-text h2 {
  font-size: 1.25rem;
  color: #2c3e50;
  margin-bottom: 4px;
}
.application-text p {
  font-size: 0.92rem;
  line-height: 1.7;
  color: #7f8c8d;
}
.rainbow-text {
  position: relative;
  z-index: 0;
  display: inline-block;
  isolation: isolate;
  color: transparent;
  font-weight: 700;
  letter-spacing: 0.04em;
  background: linear-gradient(
    90deg,
    #ff5f6d,
    #ffc371,
    #fff06a,
    #72f1b8,
    #72c2ff,
    #a78bfa,
    #ff7ac6,
    #ff5f6d
  );
  background-size: 300% 100%;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 2px 6px rgba(0, 0, 0, 0.18));
  animation: applications-rainbow 4s linear infinite;
}
.rainbow-text::after {
  position: absolute;
  inset: 0;
  z-index: -1;
  content: attr(data-text);
  color: transparent;
  font: inherit;
  letter-spacing: inherit;
  line-height: inherit;
  background: linear-gradient(
    90deg,
    #ff5f6d,
    #ffc371,
    #fff06a,
    #72f1b8,
    #72c2ff,
    #a78bfa,
    #ff7ac6,
    #ff5f6d
  );
  background-size: 300% 100%;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: blur(8px);
  opacity: 0.9;
  pointer-events: none;
  animation: applications-rainbow 4s linear infinite;
  animation-delay: -1.5s;
}
@keyframes applications-rainbow {
  to {
    background-position: 300% 50%;
  }
}
.application-btn {
  flex-shrink: 0;
}
.application-btn :deep(.btn-section) {
  margin-top: 0;
}

@media (prefers-reduced-motion: reduce) {
  .rainbow-text,
  .rainbow-text::after {
    animation-play-state: paused;
  }
}

@media (max-width: 768px) {
  .applications-section {
    padding: 32px 0 70px;
  }
  .applications-intro {
    margin-bottom: 32px;
  }
  .applications-list {
    gap: 16px;
  }
  .application-card {
    flex-direction: column;
    align-items: stretch;
    gap: 18px;
    padding: 22px 20px;
  }
  .application-info {
    gap: 14px;
  }
  .application-index {
    width: 44px;
    height: 44px;
    font-size: 0.9rem;
  }
  .application-btn {
    align-self: flex-start;
    text-align: center;
  }
}
</style>
