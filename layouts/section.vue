<script setup lang="ts">
// Slide de section : le layout new-section du thème, avec la classe sec-N
// tirée du frontmatter `section: N` (couleur définie dans style.css).
import NewSection from 'slidev-theme-penguin/layouts/new-section.vue'
</script>

<template>
  <NewSection :class="$frontmatter.section ? `sec-${$frontmatter.section}` : undefined">
    <slot />
  </NewSection>
</template>
