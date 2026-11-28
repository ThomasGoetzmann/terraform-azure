<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const props = defineProps<{ mode: 'static' | 'plan' | 'apply' }>()

const { $clicks } = useSlideContext()
const s = computed(() => $clicks.value)
const isPlan = computed(() => props.mode === 'plan')
const isApply = computed(() => props.mode === 'apply')

// --- Ce que chaque colonne contient, selon l'étape ---------------------------
type Line = { text: string; kind?: 'add' | 'change' | 'drift' | 'del' | 'muted' }

const code = computed<Line[]>(() => {
  const diff = (isPlan.value && s.value >= 2) || (isApply.value && s.value >= 1)
  return [
    { text: 'resource_group "rg"' },
    { text: '  name = "rg-formation-tf"', kind: 'muted' },
    { text: 'key_vault "kv"' },
    { text: '  tags.env   = "dev"', kind: 'muted' },
    { text: '  tags.owner = "team-a"', kind: diff ? 'add' : 'muted' },
    { text: 'key_vault_secret "db"', kind: diff ? 'add' : undefined },
  ]
})

const state = computed<Line[]>(() => {
  const written = isApply.value && s.value >= 3
  const refreshed = (isPlan.value && s.value >= 1) || (isApply.value && s.value >= 1 && s.value < 3)
  const lines: Line[] = [
    { text: 'resource_group "rg"' },
    { text: '  id = /subscriptions/…/rg-…', kind: 'muted' },
    { text: 'key_vault "kv"' },
    { text: '  tags.env   = "dev"', kind: 'muted' },
  ]
  if (refreshed) lines.push({ text: '  tags.manuel = "oui"  (mémoire)', kind: (isPlan.value ? s.value >= 4 : s.value >= 2) ? 'del' : 'drift' })
  if (written) {
    lines.push({ text: '  tags.owner = "team-a"', kind: 'add' })
    lines.push({ text: 'key_vault_secret "db"', kind: 'add' })
  }
  lines.push({ text: written ? 'serial: 5' : 'serial: 4', kind: written ? 'change' : 'muted' })
  return lines
})

const azure = computed<Line[]>(() => {
  const applied = isApply.value && s.value >= 2
  const driftVisible = props.mode !== 'static'
  const lines: Line[] = [
    { text: 'rg-formation-tf' },
    { text: '  location = francecentral', kind: 'muted' },
    { text: 'kv-formation-tf' },
    { text: '  tags.env   = "dev"', kind: 'muted' },
  ]
  if (driftVisible && !applied) lines.push({ text: '  tags.manuel = "oui" (portail !)', kind: 'drift' })
  if (applied) {
    lines.push({ text: '  tags.manuel = "oui"', kind: 'del' })
    lines.push({ text: '  tags.owner = "team-a"', kind: 'add' })
    lines.push({ text: 'secret db-password', kind: 'add' })
  }
  return lines
})

// --- Mises en évidence -----------------------------------------------------
const hl = computed(() => ({
  code: (isPlan.value && s.value === 2) || (isApply.value && s.value === 1),
  state: (isPlan.value && (s.value === 1 || s.value === 2)) || (isApply.value && s.value === 3),
  azure: (isPlan.value && s.value === 1) || (isApply.value && s.value === 2),
}))

const leftArrow = computed(() => {
  if ((isPlan.value && s.value === 2) || (isApply.value && s.value === 1))
    return { label: 'diff', glyph: '⇄', on: true }
  if (isApply.value && s.value >= 4) return { label: 'identiques', glyph: '=', on: true, ok: true }
  return { label: '', glyph: '', on: false }
})

const rightArrow = computed(() => {
  if ((isPlan.value || isApply.value) && s.value === 1) return { label: 'refresh (lecture)', glyph: '◄', on: true }
  if (isApply.value && s.value === 2) return { label: 'appels API', glyph: '►', on: true }
  if (isApply.value && s.value === 3) return { label: 'écrit le résultat', glyph: '◄', on: true }
  if (isApply.value && s.value >= 4) return { label: 'identiques', glyph: '=', on: true, ok: true }
  return { label: '', glyph: '', on: false }
})

const caption = computed(() => {
  if (isPlan.value) {
    return [
      'Trois sources de vérité… qui ne sont pas forcément d’accord.',
      '① Refresh : Terraform interroge Azure et met à jour une copie du tfstate EN MÉMOIRE.',
      '② Diff : il compare le code (le souhaité) avec ce tfstate rafraîchi (le constaté).',
      '③ Il affiche le plan : ce qu’il ferait pour que la réalité ressemble au code.',
      '④ Rien n’a été écrit : ni le tfstate sur disque, ni Azure. plan = lecture seule.',
    ][Math.min(s.value, 4)]
  }
  if (isApply.value) {
    return [
      'apply commence toujours par… un plan.',
      '① Plan (refresh en mémoire inclus) + confirmation (« yes ») : la liste des actions est figée.',
      '② Le provider azurerm traduit chaque action en appels à l’API Azure (ARM).',
      '③ Après chaque ressource, Terraform écrit le résultat dans le tfstate (serial +1).',
      '④ Code = tfstate = Réalité. Un nouveau plan affichera « No changes ».',
    ][Math.min(s.value, 4)]
  }
  return ''
})

// --- Le terminal : quand la commande est-elle lancée ? ----------------------
const cmdState = computed(() => s.value === 0 ? 'idle' : s.value >= 4 ? 'done' : 'running')
const phases = computed(() => isPlan.value
  ? ['refresh', 'diff', 'plan affiché', 'terminé']
  : ['plan + yes', 'API Azure', 'écrit tfstate', 'terminé'])
const badge = computed(() => {
  if (s.value === 0) return '⏎ pas encore lancé'
  if (isPlan.value) return s.value >= 4 ? '✓ terminé · rien n’a été écrit' : '▶ en cours · lecture seule'
  if (s.value === 1) return '▶ lancé · attend votre « yes »'
  if (s.value >= 4) return '✓ Apply complete!'
  return '▶ en cours · modifie Azure'
})

const showPlanBox = computed(() => (isPlan.value && s.value >= 3) || (isApply.value && s.value === 1))
const showNoWrite = computed(() => isPlan.value && s.value >= 4)
const showDone = computed(() => isApply.value && s.value >= 4)
</script>

<template>
  <div class="triad">
    <div v-if="mode !== 'static'" class="cmd term-box" :class="[cmdState, mode]">
      <span class="ps">PS C:\infra&gt;</span>
      <span class="typed">terraform {{ mode }}</span><span v-if="cmdState === 'idle'" class="caret">▍</span>
      <span v-if="cmdState === 'running'" class="spinner" />
      <span class="badge">{{ badge }}</span>
      <span class="phases">
        <span v-for="(p, i) in phases" :key="p" :class="{ on: s === i + 1, past: s > i + 1 }">{{ p }}</span>
      </span>
    </div>
    <div class="cols">
      <div class="card code" :class="{ hl: hl.code }">
        <div class="head code-h">📄 Code <span>*.tf</span></div>
        <div class="sub">ce que je VEUX</div>
        <pre><span v-for="(l, i) in code" :key="'c' + i" :class="l.kind">{{ l.text }}
</span></pre>
      </div>

      <div class="gutter">
        <div class="arrow" :class="{ on: leftArrow.on, ok: leftArrow.ok }">
          <div class="glyph">{{ leftArrow.glyph }}</div>
          <div class="lbl">{{ leftArrow.label }}</div>
        </div>
      </div>

      <div class="card state" :class="{ hl: hl.state }">
        <div class="head state-h">🗂️ tfstate <span>mémoire de Terraform</span></div>
        <div class="sub">ce que Terraform CROIT gérer</div>
        <pre><span v-for="(l, i) in state" :key="'s' + i" :class="l.kind">{{ l.text }}
</span></pre>
        <div v-if="showNoWrite" class="stamp">✗ non modifié</div>
      </div>

      <div class="gutter">
        <div class="arrow" :class="{ on: rightArrow.on, ok: rightArrow.ok }">
          <div class="glyph">{{ rightArrow.glyph }}</div>
          <div class="lbl">{{ rightArrow.label }}</div>
        </div>
      </div>

      <div class="card azure" :class="{ hl: hl.azure }">
        <div class="head azure-h">☁️ Réalité <span>Azure</span></div>
        <div class="sub">ce qui EXISTE vraiment</div>
        <pre><span v-for="(l, i) in azure" :key="'a' + i" :class="l.kind">{{ l.text }}
</span></pre>
        <div v-if="showNoWrite" class="stamp">✗ non modifié</div>
      </div>
    </div>

    <StepCaption v-if="caption" class="caption-lg" :text="caption" />

    <div v-if="showPlanBox" class="planbox term-box">
      <div><span class="add">+</span> azurerm_key_vault_secret.db <i>will be created</i></div>
      <div><span class="change">~</span> azurerm_key_vault.kv <i>will be updated in-place</i>
        &nbsp;tags: <span class="add">+ owner</span> <span class="del">- manuel</span></div>
      <div class="sum">Plan: 1 to add, 1 to change, 0 to destroy.</div>
      <div v-if="isApply" class="sum">Do you want to perform these actions? <b>yes</b></div>
    </div>

    <div v-if="showDone" class="done">✓ $ terraform plan → No changes. Your infrastructure matches the configuration.</div>
  </div>
</template>

<style scoped>
.triad { font-size: 0.78rem; }
.cols { display: grid; grid-template-columns: minmax(0,1fr) 60px minmax(0,1fr) 60px minmax(0,1fr); align-items: stretch; }
.card {
  position: relative;
  border: 2px solid var(--tri-border, #8884);
  border-radius: 10px;
  padding: 6px 10px 8px;
  background: var(--tri-bg, #ffffffe6);
  transition: all .35s ease;
  min-height: 190px;
}
.card.code  { --c: var(--c-code); }
.card.state { --c: var(--c-state); }
.card.azure { --c: var(--c-azure); }
.card.code, .card.state, .card.azure {
  border-color: color-mix(in srgb, var(--c) 55%, transparent);
  border-top: 6px solid var(--c);
  background: linear-gradient(180deg, color-mix(in srgb, var(--c) 16%, #fff) 0, color-mix(in srgb, var(--c) 5%, #fff) 60%);
}
.dark .card.code, .dark .card.state, .dark .card.azure {
  background: linear-gradient(180deg, color-mix(in srgb, var(--c) 28%, var(--c-term)) 0, color-mix(in srgb, var(--c) 10%, var(--c-term)) 60%);
}
.card.hl {
  border-color: var(--c, var(--c-amber));
  box-shadow: 0 0 0 4px color-mix(in srgb, var(--c, var(--c-amber)) 30%, transparent), 0 10px 24px color-mix(in srgb, var(--c, var(--c-amber)) 30%, transparent);
  transform: translateY(-3px);
}
.head { font-weight: 700; font-size: 0.95rem; }
.head span { font-weight: 400; opacity: .7; font-size: .75rem; margin-left: 4px; font-family: monospace; }
.code-h { color: var(--c-code); }
.state-h { color: var(--c-state); }
.azure-h { color: var(--c-azure); }
.sub { font-size: .7rem; opacity: .6; text-transform: uppercase; letter-spacing: .04em; margin-bottom: 4px; }
pre { margin: 0; font-size: .62rem !important; overflow: hidden; line-height: 1.45; white-space: pre; background: transparent !important; padding: 0 !important; }
pre span { display: inline; transition: all .3s; }
.muted { opacity: .65; }
.add { color: var(--c-ok); font-weight: 700; }
.change { color: var(--c-warn); font-weight: 700; }
.drift { color: var(--c-bad); font-weight: 700; }
.del { color: var(--c-bad); text-decoration: line-through; opacity: .8; }
.gutter { display: flex; align-items: center; justify-content: center; }
.arrow { text-align: center; opacity: 0; transition: opacity .3s; }
.arrow.on { opacity: 1; }
.arrow .glyph { font-size: 1.8rem; color: var(--c-amber); line-height: 1; }
.arrow.ok .glyph { color: var(--c-ok); }
.arrow .lbl { font-size: .65rem; font-weight: 600; }
.triad .caption-lg { margin-top: 10px; }
.planbox {
  margin-top: 8px; font-size: .72rem; padding: 6px 12px;
}
.stamp {
  position: absolute; right: 8px; bottom: 6px; transform: rotate(-8deg);
  border: 2px solid var(--c-bad); color: var(--c-bad); font-weight: 800; padding: 0 6px; border-radius: 4px; font-size: .75rem;
}
.done {
  margin-top: 8px; font-family: monospace; font-size: .75rem; padding: 6px 12px;
  background: color-mix(in srgb, var(--c-ok) 13.3%, transparent); border: 1px solid var(--c-ok); border-radius: 6px; color: var(--c-ok); font-weight: 700;
}

/* --- Terminal mis en avant --- */
.cmd {
  display: flex; align-items: center; gap: 10px; margin-bottom: 10px;
  padding: 7px 12px; border: 2px solid #8886;
  transition: border-color .3s, box-shadow .3s;
}
.cmd .typed { font-size: 1.15rem; font-weight: 800; color: #fff; }
.cmd .caret { color: #c4b5fd; animation: tf-blink .9s steps(1) infinite; margin-left: -6px; }
.cmd .badge {
  font-family: system-ui, sans-serif; font-size: .72rem; font-weight: 700;
  padding: 2px 10px; border-radius: 999px; background: #ffffff1a; color: #d1d5db; white-space: nowrap;
}
.cmd.running { border-color: #a78bfa; box-shadow: 0 0 0 4px color-mix(in srgb, var(--c-code) 33.3%, transparent); animation: launch .7s ease-out; }
.cmd.running .badge { background: var(--c-code); color: #fff; }
.cmd.apply.running { border-color: var(--c-amber); box-shadow: 0 0 0 4px color-mix(in srgb, var(--c-amber) 26.7%, transparent); }
.cmd.apply.running .badge { background: var(--c-warn); }
.cmd.done { border-color: var(--c-ok); }
.cmd.done .badge { background: var(--c-ok); color: #fff; }
@keyframes launch {
  0% { transform: scale(1); box-shadow: 0 0 0 0 #a78bfaaa; }
  35% { transform: scale(1.03); box-shadow: 0 0 0 14px #a78bfa00; }
  100% { transform: scale(1); }
}
.spinner {
  width: 13px; height: 13px; border-radius: 50%;
  border: 2px solid #ffffff33; border-top-color: #fff; animation: tf-spin .8s linear infinite;
}
.phases { margin-left: auto; display: flex; gap: 4px; font-family: system-ui, sans-serif; font-size: .65rem; }
.phases span { padding: 1px 7px; border-radius: 4px; opacity: .35; border: 1px solid #ffffff33; }
.phases span.past { opacity: .7; }
.phases span.on { opacity: 1; background: #ffffff26; border-color: #fff; font-weight: 700; }
.dark .card { --tri-bg: color-mix(in srgb, var(--c-term) 90.2%, transparent); }
.cmd .ps, .cmd .typed, .cmd .phases span { white-space: nowrap; }
</style>
