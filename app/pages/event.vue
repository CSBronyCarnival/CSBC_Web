<script setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

useHead({ title: computed(() => t('pageTitle.event')) })
</script>

<template>
  <div class="event-page">
    <SubpageHero :title="$t('event.hero')" :subtitle="$t('event.heroSub')" icon="/img/page/event.svg" />

    <EventGuests />
  </div>
</template>

<style scoped>
.event-page {
  min-height: 100vh;
}
</style>
