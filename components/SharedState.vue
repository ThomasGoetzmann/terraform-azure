<script setup lang="ts">
// Alice, Bob et la CI partagent UN SEUL tfstate stocké dans un Blob Azure.
// Exemple pilotable au clic : la CI pose le verrou, Bob tombe sur « state locked ».
// clic 0 : situation · 1 : CI demande le verrou · 2 : verrou posé, CI écrit
//      3 : Bob tente apply → bloqué · 4 : CI libère, serial +1 pour tout le monde
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const s = computed(() => Math.min($clicks.value, 4))

type Actor = { id: string; name: string; icon: string; color: string }
const actors: Actor[] = [
  { id: 'alice', name: 'Alice', icon: '👩', color: 'var(--c-state)' },
  { id: 'bob', name: 'Bob', icon: '👨', color: 'var(--c-code)' },
  { id: 'ci', name: 'CI/CD', icon: '🤖', color: 'var(--c-warn)' },
]
const ci = actors[2]

const locked = computed(() => s.value === 2 || s.value === 3)
const serial = computed(() => (s.value >= 4 ? 13 : 12))

function state(a: Actor) {
  if (a.id === 'ci') return ['idle', 'ask', 'write', 'write', 'done'][s.value]
  if (a.id === 'bob' && s.value === 3) return 'blocked'
  return 'idle'
}
const label: Record<string, string> = {
  ask: 'terraform apply…',
  write: '✍️ écrit le tfstate',
  done: '✅ terminé',
  blocked: '⛔ state locked',
  idle: '',
}
const caption = computed(() => [
  'Un seul tfstate, dans Azure : tout le monde lit le même (serial 12).',
  'La CI lance apply : Terraform demande un bail (lease) sur le blob.',
  '🔒 Verrou posé par la CI. Elle lit le tfstate, applique, puis le réécrit.',
  'Bob lance apply au même moment → « Error acquiring the state lock ». Il doit attendre.',
  '🔓 La CI libère le verrou. Tout le monde voit le nouveau tfstate (serial 13) ; Bob peut relancer.',
][s.value])
</script>

<template>
  <div class="shared">
    <div class="actors">
      <div
        v-for="a in actors" :key="a.id" class="actor" :class="state(a)"
        :style="{ '--c': a.color }"
      >
        <div class="who">{{ a.icon }} {{ a.name }}</div>
        <div class="copy">📄 serial <b :key="serial" :class="{ bump: s >= 4 }">{{ serial }}</b></div>
        <div class="status">{{ label[state(a)] }}</div>
        <div class="wire" />
      </div>
    </div>

    <div class="blob" :class="{ locked }" :style="{ '--c': ci.color }">
      <div class="head">
        <span>🗄️ Blob Storage · <code>keyvault.tfstate</code></span>
        <span class="lock">{{ locked ? '🔒' : '🔓' }}</span>
      </div>
      <div class="meta">
        <span>serial <b :key="serial" :class="{ bump: s >= 4 }">{{ serial }}</b></span>
        <span v-if="locked" class="lease">lease : CI/CD</span>
        <span v-else class="free">disponible</span>
      </div>
    </div>

    <div class="azure">☁️ Azure : les ressources réelles</div>

    <StepCaption class="caption-sm" :text="caption" />
  </div>
</template>

<style scoped>
.shared { font-size: .78rem; }
.actors { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
.actor {
  position: relative; border: 2px solid #8884; border-radius: 10px; padding: 5px 8px 6px;
  transition: all .35s ease; text-align: center;
}
.who { font-weight: 700; color: var(--c); }
.copy { font-family: monospace; font-size: .66rem; opacity: .65; }
.status { font-size: .66rem; font-weight: 700; min-height: 1.2em; margin-top: 2px; }
.wire {
  position: absolute; left: 50%; top: 100%; width: 3px; height: 26px; margin-left: -1.5px;
  background: #8884; transition: all .35s;
}
.actor.ask { border-color: var(--c); }
.actor.ask .wire { background: var(--c); animation: pulse .6s ease infinite alternate; }
.actor.write { border-color: var(--c); box-shadow: 0 0 0 4px color-mix(in srgb, var(--c) 25%, transparent); transform: translateY(-3px); }
.actor.write .wire { background: var(--c); width: 5px; margin-left: -2.5px; }
.actor.write .status { color: var(--c); }
.actor.done .status { color: var(--c-ok); }
.actor.blocked { border-color: var(--c-bad); animation: tf-shake .45s ease; }
.actor.blocked .status { color: var(--c-bad); }
.actor.blocked .wire { background: repeating-linear-gradient(var(--c-bad) 0 4px, transparent 4px 8px); }

.blob {
  margin-top: 28px; border: 2px solid var(--c-azure); border-radius: 10px; padding: 6px 10px;
  background: color-mix(in srgb, var(--c-azure) 5.9%, transparent); transition: all .35s;
}
.blob.locked { border-color: var(--c); box-shadow: 0 0 0 4px color-mix(in srgb, var(--c) 25%, transparent); }
.head { display: flex; justify-content: space-between; align-items: center; font-weight: 700; color: var(--c-azure); }
.head code { font-size: .7rem; }
.lock { font-size: 1.2rem; transition: transform .3s; }
.blob.locked .lock { transform: scale(1.25); }
.meta { display: flex; justify-content: space-between; font-family: monospace; font-size: .68rem; margin-top: 2px; }
.lease { color: var(--c); font-weight: 700; }
.free { opacity: .6; }
.bump { display: inline-block; animation: bump .5s ease; }

.azure {
  margin: 10px auto 0; width: 70%; text-align: center; border: 2px dashed color-mix(in srgb, var(--c-azure) 53.3%, transparent);
  border-radius: 10px; padding: 3px; font-size: .7rem; opacity: .8;
}
.shared .caption-sm { padding: 5px 10px; font-size: .78rem; min-height: 2.6em; }
@keyframes pulse { from { opacity: .35 } to { opacity: 1 } }
@keyframes bump { 0% { transform: scale(1.8); color: var(--c-ok) } 100% { transform: none } }
</style>
