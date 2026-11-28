<script setup lang="ts">
// Maquette animée du portail Azure : un curseur remplit le formulaire
// « Créer un coffre de clés », valide, déploie… puis recommence en boucle.
import { reactive, ref, onMounted, onUnmounted, nextTick } from 'vue'

const root = ref<HTMLElement>()
const els: Record<string, HTMLElement> = {}
const setEl = (name: string) => (el: any) => { if (el) els[name] = el as HTMLElement }

const cursor = reactive({ x: 330, y: 250, click: false })
const f = reactive({
  sub: '', rg: '', name: '', region: '', sku: 'Standard',
  open: '' as '' | 'sub' | 'rg' | 'region',
  phase: 'form' as 'form' | 'review' | 'deploying' | 'done',
  focus: '',
})

let alive = true
const wait = (ms: number) => new Promise<void>((r) => setTimeout(r, ms))

function moveTo(name: string) {
  const el = els[name]
  const box = root.value
  if (!el || !box) return
  const rb = box.getBoundingClientRect()
  const scale = rb.width / box.offsetWidth || 1 // Slidev met la slide à l'échelle
  const eb = el.getBoundingClientRect()
  cursor.x = (eb.left - rb.left + eb.width * 0.55) / scale
  cursor.y = (eb.top - rb.top + eb.height * 0.55) / scale
}

async function click(name: string) {
  moveTo(name)
  await wait(750)
  cursor.click = true
  await wait(180)
  cursor.click = false
  await wait(120)
}

async function type(field: 'name', text: string) {
  for (const ch of text) {
    if (!alive) return
    f[field] += ch
    await wait(55)
  }
}

async function pick(field: 'sub' | 'rg' | 'region', option: string) {
  await click(field)
  f.open = field
  await nextTick()
  await wait(250)
  await click(`${field}-opt`)
  f[field] = option
  f.open = ''
  await wait(250)
}

async function run() {
  while (alive) {
    Object.assign(f, { sub: '', rg: '', name: '', region: '', sku: 'Standard', open: '', phase: 'form', focus: '' })
    await nextTick()
    await wait(900)
    await pick('sub', 'Abonnement Formation')
    await pick('rg', 'rg-formation-tf')
    await click('name'); f.focus = 'name'
    await type('name', 'kv-formation-tf-042'); f.focus = ''
    await pick('region', 'France Central')
    await click('premium'); f.sku = 'Premium'
    await wait(400)
    await click('review'); f.phase = 'review'
    await nextTick(); await wait(900)
    await click('create'); f.phase = 'deploying'
    moveTo('parking')
    await wait(2200)
    f.phase = 'done'
    await wait(2800)
  }
}

onMounted(() => { run() })
onUnmounted(() => { alive = false })

const options = {
  sub: 'Abonnement Formation',
  rg: 'rg-formation-tf',
  region: 'France Central',
}
</script>

<template>
  <div ref="root" class="portal">
    <!-- barre du navigateur -->
    <div class="chrome">
      <span class="dot" style="background:#ff5f57" />
      <span class="dot" style="background:#febc2e" />
      <span class="dot" style="background:#28c840" />
      <span class="url">portal.azure.com</span>
    </div>
    <!-- en-tête du portail -->
    <div class="topbar">
      <span class="burger">☰</span>
      <b>Microsoft Azure</b>
      <span class="search">Rechercher des ressources…</span>
    </div>

    <div class="body">
      <div class="crumb">Accueil › Coffres de clés ›</div>
      <div class="title">Créer un coffre de clés</div>

      <template v-if="f.phase === 'form' || f.phase === 'review'">
        <div class="tabs">
          <span :class="{ on: f.phase === 'form' }">Informations de base</span>
          <span>Configuration d'accès</span>
          <span>Réseau</span>
          <span :class="{ on: f.phase === 'review' }">Vérifier + créer</span>
        </div>

        <div v-if="f.phase === 'review'" class="ok-banner">✓ Validation réussie</div>

        <div class="grid">
          <label>Abonnement *</label>
          <div :ref="setEl('sub')" class="select" :class="{ active: f.open === 'sub' }">
            {{ f.sub || 'Sélectionner…' }}<span class="chev">⌄</span>
            <div v-if="f.open === 'sub'" class="menu">
              <div>Visual Studio Enterprise</div>
              <div :ref="setEl('sub-opt')" class="hl">{{ options.sub }}</div>
            </div>
          </div>

          <label>Groupe de ressources *</label>
          <div :ref="setEl('rg')" class="select" :class="{ active: f.open === 'rg' }">
            {{ f.rg || 'Sélectionner…' }}<span class="chev">⌄</span>
            <div v-if="f.open === 'rg'" class="menu">
              <div>rg-demo-old</div>
              <div :ref="setEl('rg-opt')" class="hl">{{ options.rg }}</div>
            </div>
          </div>

          <label>Nom du coffre *</label>
          <div :ref="setEl('name')" class="input" :class="{ active: f.focus === 'name' }">
            {{ f.name }}<span v-if="f.focus === 'name'" class="caret">|</span>
          </div>

          <label>Région *</label>
          <div :ref="setEl('region')" class="select" :class="{ active: f.open === 'region' }">
            {{ f.region || 'Sélectionner…' }}<span class="chev">⌄</span>
            <div v-if="f.open === 'region'" class="menu">
              <div>West Europe</div>
              <div :ref="setEl('region-opt')" class="hl">{{ options.region }}</div>
            </div>
          </div>

          <label>Niveau tarifaire *</label>
          <div class="radios">
            <span><i :class="{ on: f.sku === 'Standard' }" />Standard</span>
            <span :ref="setEl('premium')"><i :class="{ on: f.sku === 'Premium' }" />Premium</span>
          </div>
        </div>

        <div class="footer">
          <span v-if="f.phase === 'form'" :ref="setEl('review')" class="btn primary">Vérifier + créer</span>
          <span v-else :ref="setEl('create')" class="btn primary">Créer</span>
          <span class="btn">&lt; Précédent</span>
          <span class="btn">Suivant &gt;</span>
        </div>
      </template>

      <div v-else class="deploy">
        <div v-if="f.phase === 'deploying'" class="spin" />
        <div v-else class="check">✓</div>
        <div class="deploy-title">
          {{ f.phase === 'deploying' ? 'Le déploiement est en cours…' : 'Votre déploiement est terminé' }}
        </div>
        <div class="deploy-sub">kv-formation-tf-042 · Premium · France Central</div>
      </div>
      <div :ref="setEl('parking')" class="parking" />
    </div>

    <!-- curseur -->
    <div class="cursor" :style="{ transform: `translate(${cursor.x}px, ${cursor.y}px)` }">
      <span v-if="cursor.click" class="ripple" />
      <svg width="18" height="22" viewBox="0 0 18 22">
        <path d="M1 1 L1 17 L5.5 13 L8.5 20 L11 19 L8 12 L14 12 Z" fill="#111" stroke="#fff" stroke-width="1.4" stroke-linejoin="round" />
      </svg>
    </div>
  </div>
</template>

<style scoped>
.portal {
  position: relative;
  width: 100%;
  height: 340px;
  border-radius: 8px;
  overflow: hidden;
  background: #fff;
  color: #323130;
  font-family: 'Segoe UI', system-ui, sans-serif;
  font-size: 11px;
  box-shadow: 0 8px 30px #0003;
  border: 1px solid #0002;
  user-select: none;
}
.chrome { display: flex; align-items: center; gap: 5px; padding: 5px 8px; background: #e9e9ea; }
.dot { width: 8px; height: 8px; border-radius: 50%; }
.url { margin-left: 10px; background: #fff; border-radius: 4px; padding: 1px 10px; color: #555; font-size: 10px; flex: 1; }
.topbar { display: flex; align-items: center; gap: 10px; background: #0f6cbd; color: #fff; padding: 5px 10px; }
.burger { opacity: .9 }
.search { margin-left: auto; background: #ffffff26; border-radius: 3px; padding: 1px 30px 1px 8px; font-size: 10px; opacity: .85; }
.body { position: relative; padding: 8px 14px; }
.crumb { color: #0f6cbd; font-size: 10px; }
.title { font-size: 15px; font-weight: 600; margin: 2px 0 6px; }
.tabs { display: flex; gap: 14px; border-bottom: 1px solid #e1dfdd; margin-bottom: 8px; font-size: 10.5px; }
.tabs span { padding-bottom: 4px; color: #605e5c; }
.tabs span.on { color: #323130; font-weight: 600; border-bottom: 2px solid #0f6cbd; }
.ok-banner { background: #dff6dd; color: #107c10; padding: 3px 8px; border-radius: 2px; margin-bottom: 6px; font-weight: 600; }
.grid { display: grid; grid-template-columns: 140px 1fr; gap: 7px 10px; align-items: center; }
label { color: #323130; }
.select, .input {
  position: relative; height: 22px; line-height: 20px; border: 1px solid #8a8886; border-radius: 2px;
  padding: 0 8px; color: #323130; background: #fff;
}
.select { color: #605e5c; }
.active { border-color: #0f6cbd; box-shadow: 0 0 0 1px #0f6cbd; }
.chev { position: absolute; right: 7px; top: -2px; }
.caret { animation: tf-blink .8s steps(1) infinite; color: #0f6cbd; }
.menu { position: absolute; z-index: 5; left: -1px; right: -1px; top: 21px; background: #fff; border: 1px solid #c8c6c4; box-shadow: 0 4px 10px #0002; }
.menu div { padding: 0 8px; }
.menu .hl { background: #f3f2f1; }
.radios { display: flex; gap: 18px; }
.radios span { display: inline-flex; align-items: center; gap: 5px; }
.radios i { width: 11px; height: 11px; border: 1px solid #605e5c; border-radius: 50%; display: inline-block; position: relative; }
.radios i.on::after { content: ''; position: absolute; inset: 2px; border-radius: 50%; background: #0f6cbd; }
.footer { display: flex; gap: 6px; margin-top: 14px; padding-top: 8px; border-top: 1px solid #e1dfdd; }
.btn { border: 1px solid #8a8886; border-radius: 2px; padding: 2px 10px; }
.btn.primary { background: #0f6cbd; border-color: #0f6cbd; color: #fff; font-weight: 600; }
.deploy { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 200px; gap: 8px; }
.deploy-title { font-size: 14px; font-weight: 600; }
.deploy-sub { color: #605e5c; }
.spin { width: 30px; height: 30px; border: 3px solid #c7e0f4; border-top-color: #0f6cbd; border-radius: 50%; animation: tf-spin 0.9s linear infinite; }
.check { width: 32px; height: 32px; border-radius: 50%; background: #107c10; color: #fff; font-size: 18px; display: grid; place-items: center; }
.parking { position: absolute; right: 30px; bottom: -40px; width: 10px; height: 10px; }
.cursor {
  position: absolute; left: 0; top: 0; z-index: 20; pointer-events: none;
  transition: transform .7s cubic-bezier(.45, .05, .25, 1);
}
.ripple {
  position: absolute; left: -9px; top: -9px; width: 20px; height: 20px; border-radius: 50%;
  background: #0f6cbd55; animation: ripple .3s ease-out;
}
@keyframes ripple { from { transform: scale(.3); opacity: 1 } to { transform: scale(1.4); opacity: 0 } }
</style>
