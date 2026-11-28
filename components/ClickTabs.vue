<script setup lang="ts">
// « Une commande à la fois » : un stepper ① → ② → ③ et un panneau par clic.
// Chaque entrée de `tabs` est à la fois le libellé et le nom du slot du panneau
// (contenu sur 2 colonnes). Le frontmatter de la slide garde `clicks: tabs.length - 1`.
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const props = defineProps<{ tabs: string[] }>()
const { $clicks } = useSlideContext()

const cur = computed(() => Math.min($clicks.value, props.tabs.length - 1))
const nums = '①②③④⑤⑥⑦⑧⑨'
</script>

<template>
  <div class="cmd-stepper">
    <template v-for="(t, i) in tabs" :key="t">
      <span v-if="i" class="sep">→</span>
      <span :class="{ on: i === cur }">{{ nums[i] }} <code>{{ t }}</code></span>
    </template>
  </div>

  <div class="cmd-panel">
    <Transition name="fade" mode="out-in">
      <div :key="tabs[cur]" class="grid grid-cols-2 gap-6">
        <slot :name="tabs[cur]" />
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.cmd-stepper { display: flex; gap: 0.6rem; align-items: center; margin: 0.2rem 0 1rem; font-size: 0.9em; }
.cmd-stepper span { opacity: 0.35; transition: opacity .3s; }
.cmd-stepper span.on { opacity: 1; font-weight: 700; }
.cmd-stepper span.on code { background: var(--c-code); color: #fff; }
.cmd-stepper .sep { opacity: 0.35; font-weight: 400; }
</style>
