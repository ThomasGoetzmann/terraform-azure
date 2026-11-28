<script setup lang="ts">
// Légende d'une animation pas à pas (bord ambre), commune à StateTriad, BobApply et SharedState.
defineProps<{ text: string }>()
</script>

<template>
  <div class="step-caption">{{ text }}</div>
</template>

<style scoped>
.step-caption {
  margin-top: 8px; padding: 6px 12px; border-left: 4px solid var(--c-amber);
  background: color-mix(in srgb, var(--c-amber) 7.8%, transparent); border-radius: 4px; font-size: .9rem;
}
</style>
