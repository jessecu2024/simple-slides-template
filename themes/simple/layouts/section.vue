<script setup lang="ts">
import { useNav } from '@slidev/client'
import { computed } from 'vue'
import { useNavigationCurrent } from '../../../composables/useNavigationTransition'
import { useSlideStructure } from '../../../composables/useSlideStructure'

const { slides } = useNav()
const { sections } = useSlideStructure()
const page = useNavigationCurrent()

const chapters = computed(() => sections.value.map((section, index) => {
  const sectionSlide = slides.value?.find(slide => slide.no === section.no)

  return {
    no: section.no,
    label: sectionSlide?.meta.slide.title || `Chapter ${index + 1}`,
    active: section.no === page.value,
  }
}))
</script>

<template>
  <div class="slidev-layout section">
    <h1>Contents</h1>

    <div class="spl-overview">
      <ol class="spl-overview-list">
        <li
          v-for="(chapter, index) in chapters"
          :key="chapter.no"
          class="spl-overview-item"
          :class="{ 'is-active': chapter.active }"
          :aria-current="chapter.active ? 'step' : undefined"
        >
          <span class="spl-overview-number">{{ index + 1 }}</span>
          <span class="spl-overview-label">{{ chapter.label }}</span>
        </li>
      </ol>
    </div>
  </div>
</template>

<style>
:is(.tou-preset-simple, .tou-preset-simple-serif) .slidev-layout.section {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  box-sizing: border-box;
  padding: 36px 84px 68px !important;
  background: #ffffff !important;

  .spl-overview {
    flex: 1 1 auto;
    display: flex;
    align-items: center;
    width: 100%;
    max-width: 560px;
    margin: 0 auto;
  }

  .spl-overview-list {
    width: 100%;
  }

  .spl-overview-list {
    display: grid;
    gap: 10px;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .spl-overview-item {
    display: grid;
    grid-template-columns: 56px minmax(0, 1fr) auto;
    align-items: center;
    min-height: 54px;
    box-sizing: border-box;
    padding: 0 22px 0 0;
    overflow: hidden;
    background: #edf1f4;
    border-left: 6px solid var(--slidev-theme-primary);
    color: var(--slidev-theme-primary);
  }

  .spl-overview-item.is-active {
    background: var(--slidev-theme-primary);
    border-left-color: var(--slidev-theme-primary);
    color: #ffffff;
  }

  .spl-overview-number {
    text-align: center;
    font-family: var(--slidev-theme-font-sans, ui-sans-serif, system-ui, sans-serif);
    font-size: 0.55em;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
    opacity: 0.72;
  }

  .spl-overview-label {
    font-size: 0.78em;
    font-weight: 600;
  }

  .spl-overview-current {
    font-family: var(--slidev-theme-font-sans, ui-sans-serif, system-ui, sans-serif);
    font-size: 0.45em;
    font-weight: 700;
    letter-spacing: 0;
    opacity: 0.82;
  }
}
</style>
