<script setup lang="ts">
// Carte mise en avant au clic `at`, grisée sinon.
// `last` : la carte reste au premier plan pour tous les clics suivants.
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const props = defineProps<{ at: number; last?: boolean }>()
const { $clicks } = useSlideContext()

const on = computed(() => props.last ? $clicks.value >= props.at : $clicks.value === props.at)
</script>

<template>
  <div class="focus-card" :class="on ? 'is-focus' : 'is-dim'">
    <slot />
  </div>
</template>
