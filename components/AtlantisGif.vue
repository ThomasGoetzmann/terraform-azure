<script setup lang="ts">
import { ref, computed } from 'vue'

// Un GIF ne se met pas en pause : « Arrêter » copie l'image affichée dans un
// <canvas> ; « Redémarrer » recharge le GIF (paramètre ?r=) pour repartir de zéro.
const props = defineProps<{ src: string; alt?: string }>()

const img = ref<HTMLImageElement | null>(null)
const canvas = ref<HTMLCanvasElement | null>(null)
const playing = ref(true)
const run = ref(0)

const url = computed(() => `${props.src}?r=${run.value}`)

function stop() {
  const el = img.value
  const cv = canvas.value
  if (!el || !cv) return
  cv.width = el.naturalWidth
  cv.height = el.naturalHeight
  cv.getContext('2d')?.drawImage(el, 0, 0)
  playing.value = false
}

function restart() {
  run.value++
  playing.value = true
}
</script>

<template>
  <div class="agif">
    <div class="agif-stage">
      <img v-show="playing" :key="run" ref="img" class="atlantis-gif" :src="url" :alt="alt" />
      <canvas v-show="!playing" ref="canvas" class="atlantis-gif" role="img" :aria-label="alt" />
    </div>
    <div class="agif-btns">
      <button type="button" :disabled="!playing" @click="stop">⏹ Arrêter</button>
      <button type="button" @click="restart">↻ Redémarrer</button>
    </div>
  </div>
</template>

<style scoped>
.agif { display: flex; flex-direction: column; align-items: center; gap: 0.5rem; }
.agif-stage { display: flex; justify-content: center; }
.agif-btns { display: flex; gap: 0.6rem; }
.agif-btns button {
  font-size: 0.75rem; line-height: 1; padding: 0.4rem 0.9rem; border-radius: 999px;
  border: 1.5px solid var(--c-code); background: color-mix(in srgb, var(--c-code) 7.8%, transparent); color: inherit; cursor: pointer;
  transition: background .2s, opacity .2s;
}
.agif-btns button:hover:not(:disabled) { background: color-mix(in srgb, var(--c-code) 20%, transparent); }
.agif-btns button:disabled { opacity: 0.4; cursor: default; }
</style>
