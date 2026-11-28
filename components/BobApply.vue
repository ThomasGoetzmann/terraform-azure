<script setup lang="ts">
// Bob lance apply avec un tfstate local vide, alors qu'Alice a déjà tout créé.
// clic 0 : Alice lance apply · 1 : succès (Azure + tfstate d'Alice remplis)
// clic 2 : situation · 3 : Bob lance apply · 4 : plan « 2 to add » · 5 : erreur · 6 : conclusion
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const s = computed(() => $clicks.value)
// Étape « Bob » (les anciennes étapes 0..4), négative pendant la phase Alice
const b = computed(() => s.value - 2)
const aliceDone = computed(() => s.value >= 1)

const caption = computed(() => [
  'Alice écrit le code et lance terraform apply depuis son poste.',
  'Succès : les ressources existent dans Azure, et Alice a noté ce qu’elle a créé dans SON terraform.tfstate.',
  'Alice a créé l’infra depuis son poste : son terraform.tfstate est sur SON disque.',
  'Bob clone le repo (même code !) et lance terraform apply. Son tfstate… n’existe pas.',
  'Sans tfstate, Terraform de Bob croit que rien n’existe : il veut TOUT créer.',
  'Azure refuse : ces ressources existent déjà, mais ne sont pas dans le tfstate de Bob.',
  'Et avec un nom généré (random, suffixe…) ? Pas d’erreur : un doublon silencieux. Ou pire.',
][Math.min(s.value, 6)])
</script>

<template>
  <div class="bob">
    <!-- Ligne 1 : Alice et Bob, chacun sur son poste -->
    <div class="people">
      <div class="card alice" :class="{ focus: s <= 1 }">
        <div class="who">👩 Alice <span>son poste</span></div>
        <div class="file">📄 main.tf</div>
        <div class="file state" :class="{ fresh: s === 1 }">🗂️ terraform.tfstate
          <div class="entries">
            <div v-if="!aliceDone" class="muted">(vide)</div>
            <div v-if="aliceDone" class="pop-in">azurerm_resource_group.rg</div>
            <div v-if="aliceDone" class="pop-in">azurerm_key_vault.kv</div>
          </div>
        </div>
      </div>

      <div class="card bobc" :class="{ focus: b >= 1 && b <= 2, dim: s <= 1 }">
        <div class="who">👨 Bob <span>son poste</span></div>
        <div class="file">📄 main.tf <i>(le même)</i></div>
        <div class="file state" :class="{ empty: b >= 1 }">🗂️ terraform.tfstate
          <div class="entries"><div class="none">❌ absent : Terraform ne connaît rien</div></div>
        </div>
      </div>
    </div>

    <!-- Ligne 2 : Azure, en dessous, entre les deux -->
    <div class="cloud-row">
      <div class="link left">
        <div class="arrow" :class="{ ok: aliceDone }">↘</div>
        <div class="lbl">{{ aliceDone ? (s === 1 ? 'créé par Alice ✓' : 'géré par Alice') : '' }}</div>
      </div>

      <div class="card azure" :class="{ hit: b >= 3, created: s === 1 }">
        <div class="who">☁️ Azure</div>
        <div class="res-row">
          <span v-if="!aliceDone" class="muted">(aucune ressource)</span>
          <span v-if="aliceDone" class="res pop-in">rg-formation-tf</span>
          <span v-if="aliceDone" class="res pop-in">kv-formation-tf-042</span>
        </div>
        <div v-if="b >= 3" class="stamp">409 · existe déjà</div>
      </div>

      <div class="link right">
        <div class="arrow" :class="{ on: b >= 3, bad: b >= 3 }">↙</div>
        <div class="lbl">{{ b >= 3 ? 'création refusée' : '' }}</div>
      </div>
    </div>

    <!-- Terminal d'Alice (phase 1) -->
    <div v-if="s <= 1" class="term term-box show alice-term" :class="{ success: aliceDone }">
      <div class="title">Terminal d'Alice</div>
      <div><span class="ps">PS C:\infra&gt;</span> <b>terraform apply</b></div>
      <div><span class="add">+</span> azurerm_resource_group.rg <i>will be created</i></div>
      <div><span class="add">+</span> azurerm_key_vault.kv <i>will be created</i></div>
      <div class="sum">Plan: 2 to add, 0 to change, 0 to destroy. · Enter a value: <b>yes</b></div>
      <div v-if="aliceDone" class="ok-line">Apply complete! Resources: 2 added, 0 changed, 0 destroyed.</div>
    </div>

    <!-- Terminal de Bob -->
    <div v-else class="term term-box" :class="{ show: b >= 1, err: b >= 3 }">
      <div class="title">Terminal de Bob</div>
      <div v-if="b >= 1"><span class="ps">PS C:\infra&gt;</span> <b>terraform apply</b></div>
      <template v-if="b >= 2">
        <div><span class="add">+</span> azurerm_resource_group.rg <i>will be created</i></div>
        <div><span class="add">+</span> azurerm_key_vault.kv <i>will be created</i></div>
        <div class="sum">Plan: 2 to add, 0 to change, 0 to destroy. · Enter a value: <b>yes</b></div>
      </template>
      <div v-if="b >= 3" class="error">
        <b>Error:</b> A resource with the ID "/subscriptions/…/resourceGroups/rg-formation-tf"
        already exists - to be managed via Terraform this resource needs to be imported into the State.
      </div>
    </div>

    <StepCaption :text="caption" />
  </div>
</template>

<style scoped>
.bob { font-size: 0.78rem; }
.people { display: grid; grid-template-columns: 1fr 1fr; gap: 28%; }
.cloud-row { display: grid; grid-template-columns: 1fr minmax(0, 1.3fr) 1fr; align-items: center; margin-top: 6px; }
.res-row { display: flex; gap: 8px; flex-wrap: wrap; }
.link.left { align-items: flex-end; padding-right: 14px; }
.link.right { align-items: flex-start; padding-left: 14px; }
.card {
  position: relative; border: 2px solid #8884; border-radius: 10px; padding: 6px 10px 8px;
  transition: all .35s ease; min-height: 96px;
}
.who { font-weight: 700; font-size: .95rem; margin-bottom: 4px; }
.who span { font-weight: 400; font-size: .7rem; opacity: .6; margin-left: 4px; }
.alice .who { color: var(--c-state); }
.azure .who { color: var(--c-azure); }
.bobc .who { color: var(--c-code); }
.file { font-family: monospace; font-size: .72rem; margin: 2px 0; }
.file i { font-family: system-ui, sans-serif; opacity: .6; }
.state { border-radius: 6px; padding: 2px 6px; background: #8881; transition: all .3s; }
.entries { padding-left: 14px; opacity: .75; }
.none { color: var(--c-bad); font-family: system-ui, sans-serif; font-weight: 600; opacity: 0; transition: opacity .3s; }
.state.empty { background: color-mix(in srgb, var(--c-bad) 9.4%, transparent); outline: 2px solid var(--c-bad); }
.state.empty .none { opacity: 1; }
.res { font-family: monospace; font-size: .72rem; padding: 1px 6px; margin: 3px 0; border-radius: 4px; background: color-mix(in srgb, var(--c-azure) 7.8%, transparent); }
.card.focus { border-color: #a78bfa; box-shadow: 0 0 0 4px color-mix(in srgb, var(--c-code) 20%, transparent); transform: translateY(-3px); }
.card.azure { min-height: 0; }
.card.hit { border-color: var(--c-bad); box-shadow: 0 0 0 4px color-mix(in srgb, var(--c-bad) 20%, transparent); animation: tf-shake .45s ease; }
.stamp {
  position: absolute; right: 8px; bottom: 6px; transform: rotate(-8deg);
  border: 2px solid var(--c-bad); color: var(--c-bad); font-weight: 800; padding: 0 6px; border-radius: 4px; font-size: .72rem;
}
.link { display: flex; flex-direction: column; align-items: center; justify-content: center; }
.arrow { font-size: 1.7rem; line-height: 1; opacity: 0; transition: opacity .3s; }
.arrow.ok { opacity: 1; color: var(--c-ok); }
.arrow.on { opacity: 1; }
.arrow.bad { color: var(--c-bad); }
.lbl { font-size: .62rem; font-weight: 600; text-align: center; min-height: 1em; }

.term {
  margin-top: 8px; font-size: .68rem; padding: 5px 12px; min-height: 86px;
  border: 2px solid transparent;
  opacity: .25; transition: all .35s;
}
.term.show { opacity: 1; border-color: #a78bfa; }
.term.err { border-color: var(--c-bad); }
.term .title { font-family: system-ui, sans-serif; font-size: .62rem; text-transform: uppercase; letter-spacing: .05em; opacity: .5; }
.term .add { color: #4ade80; font-weight: 700; }
.term .error { margin-top: 4px; color: #fca5a5; animation: tf-pop .35s ease-out; }
.term .error b { color: #f87171; }
.card.azure .stamp { top: 8px; bottom: auto; }
.muted { opacity: .5; font-style: italic; font-family: system-ui, sans-serif; font-size: .7rem; }
.pop-in { animation: tf-pop .4s ease-out; }
.card.alice.focus { border-color: var(--c-state); box-shadow: 0 0 0 4px color-mix(in srgb, var(--c-state) 20%, transparent); transform: translateY(-3px); }
.card.dim { opacity: .35; }
.state.fresh { background: color-mix(in srgb, var(--c-ok) 9.4%, transparent); outline: 2px solid var(--c-ok); }
.card.created { border-color: var(--c-ok); box-shadow: 0 0 0 4px color-mix(in srgb, var(--c-ok) 20%, transparent); }
.term.alice-term { border-color: var(--c-state); }
.term.success { border-color: var(--c-ok); }
.term .ok-line { margin-top: 4px; color: #4ade80; font-weight: 700; animation: tf-pop .35s ease-out; }
</style>
