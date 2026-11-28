---
theme: penguin
title: Terraform sur Azure
info: |
  ## Terraform sur Azure
  Tutoriel d'introduction à l'Infrastructure as Code avec Terraform et Azure.
author: Formation IaC
lang: fr
routerMode: hash
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
layout: intro
---

# Terraform sur Azure

De la console Azure à l'Infrastructure as Code

<div class="pt-10 opacity-80">
  Appuyez sur <kbd>Espace</kbd> ou <kbd>→</kbd> pour avancer
</div>

<!--
Bienvenue. Objectif de la session : à la fin, chacun sait écrire, planifier et appliquer
du Terraform sur Azure, avec un tfstate partagé et un module réutilisable.
-->

---
layout: default
---

# Au programme

<ol class="toc">
  <li>L'Infrastructure as Code</li>
  <li>C'est quoi Terraform ?</li>
  <li>Installation</li>
  <li>Les commandes de base</li>
  <li>Premier exemple : un Key Vault</li>
  <li>Les variables</li>
  <li>Comment Terraform raisonne</li>
  <li>Un tfstate partagé</li>
  <li>Les types de blocs</li>
  <li>Découper son infrastructure</li>
  <li>Versionner avec Git</li>
  <li>Créer et consommer un module</li>
  <li class="bonus">Bonus : outils (GitHub Copilot, Atlantis)</li>
</ol>

---
layout: section
section: 1
---

# 1. L'Infrastructure as Code

Pourquoi du code plutôt que des clics ?

---

# Le problème : l'infra « cliquée »

<div class="grid grid-cols-[1fr_1.05fr] gap-6 items-center">
<div class="text-sm one-line">

### Dans le portail Azure, aujourd'hui

- Je crée un groupe de ressources, un Key Vault…
- Je coche des cases, je choisis un SKU
- Ça marche ! 🎉

### … six mois plus tard

<v-clicks>

- « Qui a créé ce Key Vault ? Pourquoi *Premium* ? »
- « Le même en **prod** ? » → on reclique tout
- « La prod ≠ la recette… » → un paramètre a changé
- Personne n'ose plus rien supprimer

</v-clicks>

</div>
<div>

<PortalDemo />

</div>
</div>

---

# Les symptômes

<div class="max-w-3xl mx-auto mt-4">

| Symptôme | Conséquence |
|---|---|
| Pas d'historique | Impossible de savoir *qui/quand/pourquoi* |
| Pas reproductible | Environnements différents |
| Pas relu | Erreurs en prod |
| Savoir dans la tête de quelqu'un | Bus factor = 1 |
| Lent | Chaque env. = des heures de clics |

</div>

---

# Le parallèle : l'arrivée d'un nouveau collègue

Préparer un poste Windows pour un nouvel arrivant…

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

### 🖱️ À la main

1. Télécharger Git, VS Code, Teams, 7-Zip…
2. Cliquer « Suivant, Suivant, Terminer »
3. Configurer les variables d'environnement
4. Oublier un outil, en installer une autre version
5. **Recommencer pour le suivant** 😩

<div class="warn">Chaque poste est un peu différent.</div>

</div>
<div v-click>

### 📜 Avec un script PowerShell

```powershell
# setup-poste.ps1 — versionné dans Git
$apps = @(
  "Git.Git",
  "Microsoft.VisualStudioCode",
  "Hashicorp.Terraform",
  "Microsoft.AzureCLI"
)
foreach ($app in $apps) {
  winget install --id $app -e --silent
}
[Environment]::SetEnvironmentVariable(
  "ARM_SUBSCRIPTION_ID", "xxxx-...", "User")
```

<div class="tip">Même résultat pour tout le monde, en 5 minutes, et on sait exactement ce qui est installé.</div>

</div>
</div>

---

# L'IaC, c'est la même idée… pour le cloud

<div class="grid grid-cols-3 gap-4 mt-6 text-center">
<div v-click class="p-4 rounded-lg border-2 border-purple-500/50">

### 📚 Versionné
Le code est dans **Git** : historique, auteur, raison du changement (commit), retour arrière.

</div>
<div v-click class="p-4 rounded-lg border-2 border-purple-500/50">

### 🔁 Reproductible
Le **même code** crée dev, recette et prod. Fini les « ça marche chez moi ».

</div>
<div v-click class="p-4 rounded-lg border-2 border-purple-500/50">

### 👀 Relu
Une **Pull Request** avant chaque changement d'infra, comme pour du code applicatif.

</div>
<div v-click class="p-4 rounded-lg border-2 border-purple-500/50">

### 📖 Documenté
Le code **est** la documentation à jour de l'infra.

</div>
<div v-click class="p-4 rounded-lg border-2 border-purple-500/50">

### ⚡ Rapide
Créer / détruire un environnement complet = **une commande**.

</div>
<div v-click class="p-4 rounded-lg border-2 border-purple-500/50">

### 🤖 Automatisable
Exécuté par une **CI/CD** (GitHub Actions, Azure DevOps).

</div>
</div>

---
class: code-sm
---

# Impératif vs Déclaratif

<div class="grid grid-cols-2 gap-8">
<div>

### Impératif — le *comment*
Script PowerShell / az cli : une suite d'**ordres**.

```powershell
az group create -n rg-demo -l francecentral
az keyvault create -n kv-demo -g rg-demo
# Et si je relance ? 💥 "already exists"
# Et si je veux changer le SKU ? → un autre script
```

<div class="warn">C'est à moi de gérer l'existant, l'ordre, les erreurs.</div>

</div>
<div v-click>

### Déclaratif — le *quoi*
Terraform : je décris l'**état final souhaité**.

```hcl
resource "azurerm_key_vault" "kv" {
  name     = "kv-demo"
  sku_name = "standard"
  # ...
}
```

<div class="tip">Terraform calcule lui-même la différence entre ce qui existe et ce que je veux. Relancer 10 fois = même résultat (<b>idempotence</b>).</div>

</div>
</div>

---
layout: section
section: 2
---

# 2. C'est quoi Terraform ?

---

# Terraform en une slide

<div class="grid grid-cols-2 gap-8">
<div>

- Outil open source créé par **HashiCorp** (2014)
- Un seul binaire : `terraform.exe`
- Langage : **HCL** (*HashiCorp Configuration Language*)
- **Multicloud** : Azure, AWS, GCP… mais aussi GitHub, Datadog, Kubernetes, Entra ID…
- **Déclaratif** et **idempotent**
- Garde la trace de ce qu'il gère dans un fichier : le **`tfstate`**

<div class="info">💡 <b>OpenTofu</b> est un fork 100 % open source de Terraform, compatible avec la même syntaxe.</div>

</div>
<div>

<div class="tf-arch">
  <div class="node">👩‍💻 Vous · fichiers <code>.tf</code></div>
  <div class="arrow">▼</div>
  <div class="node core"><logos-terraform-icon class="text-xl" /> <b>Terraform Core</b><br/><span class="sub">même syntaxe HCL partout</span></div>
  <div class="fan" />
  <div class="providers">
    <div class="prov"><logos-microsoft-azure class="logo" /><code>azurerm</code><span>API Azure (ARM)</span></div>
    <div class="prov"><logos-aws class="logo" /><code>aws</code><span>API AWS</span></div>
    <div class="prov"><logos-google-cloud class="logo" /><code>google</code><span>API GCP</span></div>
    <div class="prov"><logos-github-icon class="logo" /><code>github</code><span>API GitHub</span></div>
  </div>
</div>

</div>
</div>

---

# Les providers : les traducteurs

<div class="grid grid-cols-[1.6fr_1fr] gap-8 items-start">
<div>

| Provider | Pour piloter |
|---|---|
| `hashicorp/azurerm` | Ressources Azure (ARM) |
| `hashicorp/azuread` | Entra ID (utilisateurs, groupes, app registrations) |
| `Azure/azapi` | Toute API Azure, même en preview |
| `hashicorp/aws` | AWS |
| `hashicorp/random` | Génération de valeurs aléatoires |
| `hashicorp/local` | Fichiers locaux |

Catalogue : [registry.terraform.io](https://registry.terraform.io)

</div>
<div class="text-xs opacity-80 side-notes">

**Terraform Core** ne connaît *rien* à Azure. Il sait :
- lire le HCL,
- construire un **graphe de dépendances**,
- comparer souhaité / existant,
- gérer l'état.

Le **provider** est un plugin qui **traduit** un bloc HCL en **appels d'API** du fournisseur.

<div class="tip">On apprend <b>une seule syntaxe</b>. Changer de cloud = changer de provider, pas de langage.</div>

</div>
</div>

---

# Le Terraform le plus simple possible

Pas besoin de cloud pour comprendre la syntaxe : créons… un fichier.

<div class="grid grid-cols-[0.8fr_1.2fr] gap-6">
<div>

```hcl {all|2-8|10-13|10|10|11-12|all}{at:1}
# main.tf
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
    }
  }
}

resource "local_file" "bonjour" {
  filename = "bonjour.txt"
  content  = "Bonjour Terraform !"
}
```

</div>
<div class="text-sm one-line">

<ul>
  <li v-click="1">Le bloc <b><code>terraform</code></b> déclare les providers nécessaires.</li>
  <li v-click="2">Un bloc <b><code>resource</code></b> = un objet que Terraform <b>crée et gère</b>.</li>
  <li v-click="3"><code>"local_file"</code> = le <b>type</b> de ressource (<code>&lt;provider&gt;_&lt;type&gt;</code>).</li>
  <li v-click="4"><code>"bonjour"</code> = le <b>nom local</b> → <code>local_file.bonjour</code></li>
  <li v-click="5"><code>filename</code>, <code>content</code> = les <b>arguments</b> (<code>clé = valeur</code>).</li>
</ul>

<div v-click="6" class="info">

```bash
terraform init && terraform apply
# → crée bonjour.txt. Supprimez le bloc, relancez apply :
#   le fichier est supprimé !
```

</div>

</div>
</div>

---

# Anatomie d'un bloc HCL

```hcl
<TYPE_DE_BLOC> "<LABEL_1>" "<LABEL_2>" {
  argument = valeur               # string, number, bool
  liste    = ["a", "b"]
  objet    = { cle = "valeur" }

  bloc_imbrique {                 # sous-bloc
    autre_argument = true
  }

  reference = autre_type.autre_nom.attribut   # dépendance implicite !
}
```

<div class="grid grid-cols-3 gap-4 mt-4 text-sm">
<div class="info">Les fichiers <code>.tf</code> d'un même dossier sont <b>fusionnés</b> : l'ordre et le découpage en fichiers n'ont pas d'importance.</div>
<div class="info">Une <b>référence</b> entre ressources crée une dépendance : Terraform crée les choses dans le bon ordre, tout seul.</div>
<div class="info">Commentaires : <code>#</code>, <code>//</code> ou <code>/* … */</code>.<br/>Interpolation : <code>"kv-${var.env}"</code></div>
</div>

---
layout: section
section: 3
---

# 3. Installation

Windows + PowerShell

---
clicks: 1
---

# Installer les outils

<div class="grid grid-cols-2 gap-6">
<FocusCard :at="0">

### ① Terraform + Azure CLI

#### Avec winget (recommandé)

```powershell
# Dans un PowerShell
winget install --id Hashicorp.Terraform -e
winget install --id Microsoft.AzureCLI -e

# Fermer / rouvrir le terminal (PATH), puis :
terraform -version
az version
```

#### Alternatives

```powershell
choco install terraform azure-cli   # Chocolatey
scoop install terraform azure-cli   # Scoop
```

<div class="text-xs opacity-80">Ou le zip de <i>developer.hashicorp.com/terraform/install</i>, ajouté au <code>PATH</code>.</div>

</FocusCard>
<FocusCard :at="1" last>

### ② L'éditeur

**VS Code** + extensions :
- *HashiCorp Terraform* (coloration, autocomplétion, `fmt` à la sauvegarde)
- *Azure Account* / *Azure Resources* (optionnel)

```powershell
winget install --id Microsoft.VisualStudioCode -e
code --install-extension hashicorp.terraform
```

</FocusCard>
</div>

---

# Se connecter à Azure

Terraform (provider `azurerm`) réutilise la session de l'**Azure CLI**.

<div class="steps mt-4">
<div v-click class="step"><span class="n">1</span><div><b>Se connecter</b> — ouvre le navigateur

```powershell
az login
```
</div></div>
<div v-click class="step"><span class="n">2</span><div><b>Lister mes abonnements</b>

```powershell
az account list --output table
```
</div></div>
<div v-click class="step"><span class="n">3</span><div><b>Choisir le bon</b> — c'est là qu'on se trompe !

```powershell
az account set --subscription "<ID ou nom>"
```
</div></div>
<div v-click class="step"><span class="n">4</span><div><b>Vérifier</b>

```powershell
az account show --output table
```
</div></div>
</div>

---
class: code-xs
---

# Avant le premier `apply`

<div class="grid grid-cols-2 gap-6 mt-6">
<div v-click class="warn">

### ⚠️ Le bon abonnement

Toujours vérifier l'abonnement actif **avant** un `apply`.

Depuis azurerm v4, il faut aussi indiquer l'abonnement au provider :

```powershell
$env:ARM_SUBSCRIPTION_ID = (az account show --query id -o tsv)
```

</div>
<div v-click class="info">

### 🤖 En CI/CD

Pas de `az login` interactif, mais un **Service Principal** ou une **Managed Identity**.

Variables `ARM_CLIENT_ID`, `ARM_TENANT_ID`, authentification **OIDC**…

</div>
</div>

---
layout: section
section: 4
---

# 4. Les commandes de base

---

# Le cycle de vie Terraform

<div class="lifecycle mt-6">
  <div class="lc">✍️ écrire<small>*.tf</small></div><span class="lc-arrow">→</span>
  <div class="lc"><code>fmt</code><small>formate, vérifie la syntaxe</small></div><span class="lc-arrow">→</span>
  <div class="lc"><code>init</code><small>providers, modules, backend</small></div><span class="lc-arrow">→</span>
  <div class="lc"><code>validate</code><small>cohérence du code</small></div><span class="lc-arrow">→</span>
  <div class="lc plan"><code>plan</code><small>que va-t-il se passer ?</small></div><span class="lc-arrow">→</span>
  <div class="lc apply"><code>apply</code><small>on applique</small></div>
</div>
<div class="lifecycle-bottom">
  <div class="loop">↺ on modifie le code et on recommence</div>
  <div class="lc destroy"><code>destroy</code><small>tout supprimer</small></div>
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-4">
<div class="info"><b>init</b> : une fois au début, puis à chaque ajout de provider / module / changement de backend.</div>
<div class="info"><b>plan</b> : aussi souvent que vous voulez. C'est <b>sans risque</b>.</div>
<div class="warn"><b>apply / destroy</b> : modifient le monde réel. Lisez le plan !</div>
</div>

---
clicks: 2
class: cmd-small
---

# fmt, init & validate

<ClickTabs :tabs="['fmt', 'init', 'validate']">
<template #fmt>
<div>

### terraform fmt

Remet le code au **format standard** (indentation, alignement des `=`).

Il échoue si la **syntaxe HCL est invalide**.

</div>
<div>

```powershell
terraform fmt              # formate le dossier courant
terraform fmt -recursive   # et les sous-dossiers
terraform fmt -check       # en CI : échoue si non formaté
```

</div>
</template>
<template #init>
<div>

### terraform init

- Télécharge les **providers** → dossier `.terraform/`
- Télécharge les **modules**
- Se connecte au **backend** (où est stocké le `tfstate`)
- Crée / lit le fichier `.terraform.lock.hcl`

</div>
<div>

```text
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/azurerm versions matching "~> 4.0"...
- Installing hashicorp/azurerm v4.x.x...

Terraform has been successfully initialized!
```

</div>
</template>
<template #validate>
<div>

### terraform validate

Va plus loin que `fmt` : arguments inconnus, types, références cassées.

<div class="info text-sm">Nécessite un <code>init</code> : il a besoin du schéma des providers.</div>

</div>
<div>

```text
> terraform validate
Error: Unsupported argument
  on main.tf line 12:
  12:   sku = "standard"
An argument named "sku" is not expected here.

> terraform validate
Success! The configuration is valid.
```

</div>
</template>
</ClickTabs>

---
clicks: 2
class: cmd-small
---

# plan, apply & destroy

<ClickTabs :tabs="['plan', 'apply', 'destroy']">
<template #plan>
<div>

### terraform plan

Compare le code à la réalité et affiche les actions **sans rien toucher**.

| Symbole | Signification |
|:-:|---|
| <span class="text-green-500 font-bold">+</span> | création |
| <span class="text-amber-500 font-bold">~</span> | modification sur place |
| <span class="text-red-500 font-bold">-</span> | suppression |
| <span class="text-red-500 font-bold">-/+</span> | **remplacement** (détruit puis recrée !) |

</div>
<div>

```text
  # azurerm_key_vault.kv will be created
  + resource "azurerm_key_vault" "kv" {
      + name     = "kv-formation-tf"
      + sku_name = "standard"
      ...
    }

Plan: 2 to add, 0 to change, 0 to destroy.
```

</div>
</template>
<template #apply>
<div>

### terraform apply

Refait un plan, demande confirmation (`yes`), puis exécute.

<div class="info text-sm">Bonne pratique : enregistrer le plan relu avec <code>-out</code>, puis appliquer <b>exactement</b> ce plan.</div>

</div>
<div>

```powershell
terraform apply

# Bonne pratique : appliquer exactement le plan relu
terraform plan -out tfplan
terraform apply tfplan
```

</div>
</template>
<template #destroy>
<div>

### terraform destroy

Supprime **toutes** les ressources gérées par ce tfstate.

<div class="warn text-sm">⚠️ <code>-/+</code> sur une base de données ou un Key Vault = perte de données. Lisez <b>toujours</b> le plan.</div>

</div>
<div>

```powershell
terraform destroy
```

</div>
</template>
</ClickTabs>

---
layout: section
section: 5
---

# 5. Premier exemple

Un fichier local, puis un Key Vault Azure

---
clicks: 6
---

# L'arborescence

<div class="grid grid-cols-[0.85fr_1.15fr] gap-6 code-sm">
<div>

<div class="panel-label">📁 Le dossier</div>

````md magic-move {at:1, lines: false}
```text
01-bonjour/
├── providers.tf    # terraform {} + provider {}
└── main.tf         # les ressources
```
```text {2}
01-bonjour/
├── providers.tf    # terraform {} + provider {}
└── main.tf         # les ressources
```
```text {3}
01-bonjour/
├── providers.tf    # terraform {} + provider {}
└── main.tf         # les ressources
```
```text
01-bonjour/
├── providers.tf    # terraform {} + provider {}
└── main.tf         # les ressources
```
```text {2,3}
01-bonjour/
├── .terraform/            # providers téléchargés
├── .terraform.lock.hcl    # versions exactes
├── providers.tf
└── main.tf
```
```text
01-bonjour/
├── .terraform/            # providers téléchargés
├── .terraform.lock.hcl    # versions exactes
├── providers.tf
└── main.tf
```
```text {6,7}
01-bonjour/
├── .terraform/            # providers téléchargés
├── .terraform.lock.hcl    # versions exactes
├── providers.tf
├── main.tf
├── bonjour.txt            # la ressource créée !
└── terraform.tfstate      # le tfstate, en LOCAL
```
````

</div>
<div class="cmd-panel">
<Transition name="fade" mode="out-in">
<div v-if="$clicks === 0" key="intro" class="text-sm opacity-70 pt-8">

Un dossier, **deux fichiers** à créer… →

</div>
<div v-else-if="$clicks === 1" key="providers">

<div class="panel-label">① providers.tf</div>

```hcl
terraform {
  required_version = ">= 1.9"
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

provider "local" {}
```

</div>
<div v-else-if="$clicks === 2" key="main">

<div class="panel-label">② main.tf</div>

```hcl
resource "local_file" "bonjour" {
  filename = "${path.module}/bonjour.txt"
  content  = "Bonjour Terraform !"
}
```

<div class="text-xs opacity-80 mt-2">Pas besoin de compte cloud : le provider <code>local</code> crée simplement un fichier sur le disque.</div>

</div>
<div v-else-if="$clicks <= 4" key="init">

<div class="panel-label">③ On initialise</div>

```powershell
terraform init
```

```text
Initializing provider plugins...
- Installing hashicorp/local v2.5.x...

Terraform has been successfully initialized!
```

<div v-click="4" class="text-xs opacity-80 mt-2">→ télécharge le provider dans <code>.terraform/</code> et fige sa version dans <code>.terraform.lock.hcl</code></div>

</div>
<div v-else key="apply">

<div class="panel-label">④ On applique</div>

```powershell
terraform apply
```

```text
local_file.bonjour: Creating...
local_file.bonjour: Creation complete after 0s

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

<div v-click="6" class="text-xs opacity-80 mt-2">→ <code>bonjour.txt</code> est créé, et Terraform note ce qu'il a créé dans <code>terraform.tfstate</code></div>

</div>
</Transition>
</div>
</div>

<div v-click="6" class="local-state-note">
⚠️ Ici le <code>terraform.tfstate</code> est <b>sur mon disque</b> : parfait pour apprendre, mais mes collègues ne le voient pas, si je le perds Terraform « oublie » ce qu'il a créé, et il peut contenir des <b>secrets en clair</b>. On verra en partie 8 comment le partager.
</div>

---

# providers.tf

```hcl {1-9|11-14|all}
terraform {
  required_version = ">= 1.9"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"        # 4.x, mais pas 5.0
    }
  }
}

provider "azurerm" {
  features {}                   # bloc obligatoire (même vide)
  # subscription_id lu depuis $env:ARM_SUBSCRIPTION_ID
}
```

<div class="info mt-4">

`~> 4.0` = « contrainte pessimiste » : on accepte les versions mineures (4.1, 4.27…) mais pas une majeure qui pourrait casser le code.

</div>

---

# main.tf

<div class="grid grid-cols-[1.75fr_1fr] gap-5">
<div class="code-sm">

```hcl {1|3-6|8-18|10-11|12|all}{at:1}
data "azurerm_client_config" "current" {}

resource "azurerm_resource_group" "rg" {
  name     = "rg-formation-tf"
  location = "francecentral"
}

resource "azurerm_key_vault" "kv" {
  name                       = "kv-formation-tf-042"
  location                   = azurerm_resource_group.rg.location
  resource_group_name        = azurerm_resource_group.rg.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  soft_delete_retention_days = 7
  purge_protection_enabled   = false

  tags = { env = "dev" }
}
```

</div>
<div class="notes text-xs">
  <div class="note" :class="{ cur: $clicks === 0 }"><b>data</b> : lit l'identité connectée (tenant, object id…). Rien n'est créé.</div>
  <div v-click="1" class="note" :class="{ cur: $clicks === 1 }"><b>Groupe de ressources</b> : le conteneur du Key Vault.</div>
  <div v-click="2" class="note" :class="{ cur: $clicks === 2 }"><b>Key Vault</b> : nom <b>unique au monde</b> (3-24 car.). <code>purge_protection = false</code> pour pouvoir le supprimer en formation.</div>
  <div v-click="3" class="note tip" :class="{ cur: $clicks === 3 }">Ces <b>références</b> créent une <b>dépendance</b> : le groupe de ressources est créé <b>avant</b> le Key Vault.</div>
  <div v-click="4" class="note" :class="{ cur: $clicks === 4 }"><code>tenant_id</code> vient du <b>data source</b> : pas de valeur en dur.</div>
</div>
</div>

---
class: code-sm
---

# On lance !

```powershell {1|2|3|4|5|all}
terraform fmt
terraform init
terraform validate
terraform plan
terraform apply      # répondre "yes"
```

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

```text
azurerm_resource_group.rg: Creating...
azurerm_resource_group.rg: Creation complete after 2s
azurerm_key_vault.kv: Creating...
azurerm_key_vault.kv: Still creating... [10s elapsed]
azurerm_key_vault.kv: Creation complete after 3m2s

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

</div>
<div>

### Exercices
<v-clicks>

1. Vérifiez dans le portail Azure 👀
2. Relancez `terraform plan` → **No changes**
3. Changez le tag `env` en `"test"` → `plan` → `~`
4. Changez `location` → `plan` → `-/+` 😱
5. `terraform destroy`

</v-clicks>

</div>
</div>

---
layout: section
section: 6
---

# 6. Les variables

Rendre le code réutilisable

---
clicks: 8
---

# Des valeurs en dur aux variables

<div class="text-sm opacity-80 -mt-2 mb-3">
  <span v-click.hide="1">Notre <code>main.tf</code> du premier exemple : tout est écrit en dur.</span>
</div>

<div class="scroll-viewport code-sm">
<div class="scroll-track" :class="{ shifted: $clicks >= 5 }">
<div>

````md magic-move {at:1, lines: false}
```hcl
# main.tf
resource "azurerm_resource_group" "rg" {
  name     = "rg-formation-dev"
  location = "francecentral"
}

resource "azurerm_key_vault" "kv" {
  name     = "kv-formation-dev-042"
  location = azurerm_resource_group.rg.location
  # ...
  tags = { env = "dev" }
}
```
```hcl {3,8,11}
# main.tf
resource "azurerm_resource_group" "rg" {
  name     = "rg-formation-dev"
  location = "francecentral"
}

resource "azurerm_key_vault" "kv" {
  name     = "kv-formation-dev-042"
  location = azurerm_resource_group.rg.location
  # ...
  tags = { env = "dev" }
}
```
```hcl {3,8,11}
# main.tf
resource "azurerm_resource_group" "rg" {
  name     = "rg-formation-${var.env}"
  location = "francecentral"
}

resource "azurerm_key_vault" "kv" {
  name     = "kv-formation-${var.env}-042"
  location = azurerm_resource_group.rg.location
  # ...
  tags = { env = var.env }
}
```
```hcl {4}
# main.tf
resource "azurerm_resource_group" "rg" {
  name     = "rg-formation-${var.env}"
  location = var.location
}

resource "azurerm_key_vault" "kv" {
  name     = "kv-formation-${var.env}-042"
  location = azurerm_resource_group.rg.location
  # ...
  tags = { env = var.env }
}
```
```hcl {8}
# main.tf
resource "azurerm_resource_group" "rg" {
  name     = "rg-formation-${var.env}"
  location = var.location
}

resource "azurerm_key_vault" "kv" {
  name     = "kv-formation-${var.env}-${var.suffix}"
  location = azurerm_resource_group.rg.location
  # ...
  tags = { env = var.env }
}
```
````

</div>
<div v-click="1">

````md magic-move {at:1, lines: false}
```hcl
# variables.tf
```
```hcl
# variables.tf
```
```hcl {2-5}
# variables.tf
variable "env" {
  type    = string
  default = "dev"
}
```
```hcl {7-10}
# variables.tf
variable "env" {
  type    = string
  default = "dev"
}

variable "location" {
  type    = string
  default = "francecentral"
}
```
```hcl {12-14}
# variables.tf
variable "env" {
  type    = string
  default = "dev"
}

variable "location" {
  type    = string
  default = "francecentral"
}

variable "suffix" {
  type = string    # pas de défaut : obligatoire
}
```
```hcl {2-5}
# variables.tf
variable "env" {
  type    = string
  default = "dev"
}

variable "location" {
  type    = string
  default = "francecentral"
}

variable "suffix" {
  type = string    # pas de défaut : obligatoire
}
```
```hcl {12-14}
# variables.tf
variable "env" {
  type    = string
  default = "dev"
}

variable "location" {
  type    = string
  default = "francecentral"
}

variable "suffix" {
  type = string    # pas de défaut : obligatoire
}
```
```hcl {7-10}
# variables.tf
variable "env" {
  type    = string
  default = "dev"
}

variable "location" {
  type    = string
  default = "francecentral"
}

variable "suffix" {
  type = string    # pas de défaut : obligatoire
}
```
```hcl
# variables.tf
variable "env" {
  type    = string
  default = "dev"
}

variable "location" {
  type    = string
  default = "francecentral"
}

variable "suffix" {
  type = string    # pas de défaut : obligatoire
}
```
````

</div>
<div>

<div class="tfvars-box dev">
<div class="panel-label">🧪 dev</div>

````md magic-move {at:5, lines: false}
```hcl
# dev.tfvars
```
```hcl {2}
# dev.tfvars
env    = "dev"
```
```hcl {3}
# dev.tfvars
env    = "dev"
suffix = "042"
```
```hcl {4}
# dev.tfvars
env    = "dev"
suffix = "042"
# location absente → default
```
```hcl
# dev.tfvars
env    = "dev"
suffix = "042"
# location absente → default
```
````

</div>

<div class="tfvars-box prod">
<div class="panel-label">🏭 prod</div>

````md magic-move {at:5, lines: false}
```hcl
# prod.tfvars
```
```hcl {2}
# prod.tfvars
env      = "prod"
```
```hcl {3}
# prod.tfvars
env      = "prod"
suffix   = "042"
```
```hcl {4}
# prod.tfvars
env      = "prod"
suffix   = "042"
location = "westeurope"
```
```hcl
# prod.tfvars
env      = "prod"
suffix   = "042"
location = "westeurope"
```
````

</div>

</div>
</div>
</div>

<div v-click="8" class="run-box">
<div class="run-label">▶ À exécuter</div>

```powershell
terraform plan -var-file="dev.tfvars"     # environnement de dev
terraform plan -var-file="prod.tfvars"    # environnement de prod
```

</div>

<div class="text-sm mt-3 relative h-8">
  <div v-click="[1,2]" class="absolute inset-0">🔍 Repérons la valeur qui change selon l'environnement : <code>"dev"</code>.</div>
  <div v-click="[2,3]" class="absolute inset-0">➡️ Elle part dans <code>variables.tf</code>, et <code>main.tf</code> y fait référence avec <code>var.env</code>.</div>
  <div v-click="[3,4]" class="absolute inset-0">➡️ Même chose pour la région : <code>var.location</code>.</div>
  <div v-click="[4,5]" class="absolute inset-0">➡️ Le suffixe n'a <b>pas de défaut</b> : il faudra le fournir (<code>.tfvars</code>, <code>-var</code>…).</div>
  <div v-click="[5,6]" class="absolute inset-0">📄 Un fichier <code>.tfvars</code> par <b>environnement</b>. On commence par <code>env</code>, dans les deux.</div>
  <div v-click="[6,7]" class="absolute inset-0">➡️ <code>suffix</code> n'a pas de défaut : il est <b>obligatoire</b> dans chaque fichier.</div>
  <div v-click="[7,8]" class="absolute inset-0">➡️ <code>location</code> : dev garde le <code>default</code>, prod le <b>remplace</b>.</div>
  <div v-click="8" class="absolute inset-0">✅ Même code, deux environnements : on choisit le fichier au <code>plan</code> / <code>apply</code>.</div>
</div>

---
class: code-sm
---

# Les variables : aller plus loin

<div class="grid grid-cols-2 gap-6">
<div>

```hcl
# variables.tf
variable "env" {
  description = "Nom de l'environnement"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "rec", "prod"], var.env)
    error_message = "env doit valoir dev, rec ou prod."
  }
}

variable "suffix" {
  description = "Suffixe pour un nom de Key Vault unique"
  type        = string
}
```

</div>
<div>

- **`description`** : affichée dans les erreurs et la doc
- **`validation`** : refuse une valeur invalide **avant** tout appel à Azure
- **`sensitive = true`** : masque la valeur dans le plan et les logs

</div>
</div>

---
class: code-sm
---

# Les sorties

<div class="grid grid-cols-2 gap-6">
<div>

Une `output` **expose une valeur** calculée par Terraform : un ID, une URI, une IP… souvent connue seulement **après** l'apply.

```hcl
# outputs.tf
output "key_vault_uri" {
  description = "URI du Key Vault"
  value       = azurerm_key_vault.kv.vault_uri
}
```

</div>
<div>

Affichée à la fin de l'apply, et relisible à tout moment :

```powershell
terraform output
terraform output key_vault_uri
terraform output -raw key_vault_uri   # pour un script
```

<div class="info text-sm">Les outputs servent aussi de <b>sorties d'un module</b> (<code>module.kv.vault_uri</code>), comme le retour d'une fonction. On le verra en partie 12.</div>

</div>
</div>

---
layout: section
section: 7
---

# 7. Comment Terraform raisonne

Code · tfstate · Réalité

---
clicks: 0
---

# Les trois sources de vérité

<StateTriad mode="static" />

<div class="grid grid-cols-3 gap-4 mt-4 text-sm">
<div class="info tri-code"><b>Code</b> : la cible. Ce que vous avez écrit dans vos <code>.tf</code>.</div>
<div class="info tri-state"><b>tfstate</b> : le lien entre <code>azurerm_key_vault.kv</code> et l'ID Azure réel <code>/subscriptions/…/vaults/kv-…</code>. Plus les attributs connus au dernier apply.</div>
<div class="info tri-azure"><b>Réalité</b> : ce qui tourne vraiment. Quelqu'un a pu le modifier dans le portail (<b>dérive</b>, <i>drift</i>).</div>
</div>

<!--
Le tfstate est la "mémoire" de Terraform. Sans lui, Terraform ne sait pas que le Key Vault
dans Azure est "le sien". Ressource absente du tfstate = Terraform veut la créer.
-->

---
clicks: 4
---

# Que fait `terraform plan` ?

<StateTriad mode="plan" />

<!--
Clic 1 : refresh. Clic 2 : diff. Clic 3 : plan affiché. Clic 4 : rien n'est écrit.
Insister : la modif faite à la main dans le portail sera ANNULÉE au prochain apply.
-->

---
clicks: 4
---

# Que fait `terraform apply` ?

<StateTriad mode="apply" />

<!--
Si l'apply plante au milieu, le tfstate contient ce qui a réussi. On corrige et on relance :
idempotence.
-->

---

# À retenir sur le tfstate

<div class="grid grid-cols-2 gap-8">
<div>

<div class="rule-grid">
  <div class="rule-head"><span class="chip c-code">Code</span><span class="chip c-state">tfstate</span><span></span><span>Terraform veut…</span></div>
  <div v-click class="rule-row r-add">
    <span class="yes">✓</span><span class="no">✗</span><span class="arrow">→</span>
    <span class="verdict"><b>+ créer</b></span>
  </div>
  <div v-click class="rule-row r-del">
    <span class="no">✗</span><span class="yes">✓</span><span class="arrow">→</span>
    <span class="verdict"><b>− détruire</b></span>
  </div>
  <div v-click class="rule-row r-drift">
    <span class="drift-cell">portail ≠ code</span><span class="arrow">→</span>
    <span class="verdict"><b>~ écraser</b> la modif</span>
  </div>
</div>

<div v-click class="grid grid-cols-2 gap-3 mt-5">
  <div class="warn text-sm"><div class="text-xl">✋</div><b>JSON</b> : ne jamais l'éditer à la main</div>
  <div class="warn text-sm"><div class="text-xl">🔑</div><b>Secrets en clair</b> : à protéger comme un coffre</div>
</div>

</div>
<div v-click>

### Les commandes pour l'inspecter

```powershell
terraform state list
terraform state show azurerm_key_vault.kv
terraform show                # tout le tfstate, lisible
terraform plan -refresh-only  # voir uniquement la dérive
```

### Reprendre de l'existant

```hcl
import {
  to = azurerm_resource_group.rg
  id = "/subscriptions/<id>/resourceGroups/rg-old"
}
```

</div>
</div>

---
layout: section
section: 8
---

# 8. Un tfstate partagé

Du tfstate local à un Blob Storage Azure

---
clicks: 6
---

# Pourquoi partager le tfstate ?

<BobApply />

---
clicks: 4
---

# La solution : un tfstate distant 👥

<div class="grid grid-cols-2 gap-8 items-center">
<div>

<SharedState />

</div>
<div>

- **Un seul tfstate**, lu et écrit par tout le monde
- Bob voit les ressources d'Alice → `No changes`
- **Sauvegardé** (versioning du blob)
- **Accès contrôlé** (RBAC)
- **Verrouillé** pendant un apply (on y vient)

</div>
</div>

---

# Créer le stockage du tfstate (une seule fois)

<div class="code-wide">

```powershell
$RG      = "rg-tfstate"
$SA      = "sttfstateformation042"   # unique, minuscules + chiffres
$LOC     = "francecentral"

az group create -n $RG -l $LOC
az storage account create -n $SA -g $RG -l $LOC `
  --sku Standard_LRS --min-tls-version TLS1_2 --allow-blob-public-access false
az storage account blob-service-properties update -n $SA -g $RG --enable-versioning true
az storage container create -n tfstate --account-name $SA --auth-mode login

# Me donner le droit de lire/écrire les blobs (auth Entra ID, sans clé)
$me = az ad signed-in-user show --query id -o tsv
$id = az storage account show -n $SA -g $RG --query id -o tsv
az role assignment create --assignee $me --role "Storage Blob Data Contributor" --scope $id
```

</div>

---

# Déclarer le backend

<div class="grid grid-cols-2 gap-6 code-wide">
<div>

```hcl {4-10}
# providers.tf
terraform {
  required_providers { ... }
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstateformation042"
    container_name       = "tfstate"
    key                  = "formation/keyvault.tfstate"
    use_azuread_auth     = true
  }
}
```

<div class="info">

`key` = le chemin du blob. **Une clé différente par projet / environnement**.

</div>

</div>
<div v-click>

### Migrer le tfstate local existant

```powershell
terraform init -migrate-state
```

```text
Do you want to copy existing state to the new backend?
  Enter a value: yes

Successfully configured the backend "azurerm"!
```

Ensuite le `terraform.tfstate` local peut être supprimé (gardez une copie le temps de vérifier).

<div class="warn">

Le bloc `backend` n'accepte **pas de variables**. Pour plusieurs envs : `terraform init -backend-config="key=dev.tfstate"`

</div>

</div>
</div>

---
clicks: 1
---

# Les deux « locks » à ne pas confondre

<div class="grid grid-cols-2 gap-4 focus-compact">
<FocusCard :at="0">

### 🔒 Verrou du tfstate (*state lock*)

Empêche **deux `apply` simultanés** sur le même tfstate.

Avec le backend `azurerm`, Terraform pose un **bail (*lease*)** sur le blob pendant `plan`/`apply`.

```text
Error: Error acquiring the state lock
Lock Info:
  ID:        6f1c2e0a-...
  Who:       bob@LAPTOP-42
  Operation: OperationTypeApply
```

Un apply a planté et le verrou est resté ?

```powershell
terraform force-unlock 6f1c2e0a-...
```
<div class="warn text-xs">Seulement si vous êtes sûr que personne d'autre ne travaille !</div>

</FocusCard>
<FocusCard :at="1" last>

### 📌 `.terraform.lock.hcl`

Fige les **versions exactes des providers** (et leurs hash) choisies au `init`.

```hcl
provider "registry.terraform.io/hashicorp/azurerm" {
  version     = "4.27.0"
  constraints = "~> 4.0"
  hashes = [ "h1:abc...", ]
}
```

- ✅ **À commiter** dans Git : toute l'équipe et la CI utilisent la même version.
- Monter de version volontairement :

```powershell
terraform init -upgrade
```

</FocusCard>
</div>

---
layout: section
section: 9
---

# 9. Les types de blocs

---
class: table-compact
---

# Tour d'horizon

| Bloc | Rôle | Référence |
|---|---|---|
| `terraform` | Version de Terraform, providers requis, backend | — |
| `provider` | Configure un provider (abonnement, région, alias…) | — |
| `resource` | Un objet **créé et géré** par Terraform | `azurerm_key_vault.kv` |
| `data` | **Lit** un objet existant, **non géré** par ce projet | `data.azurerm_subnet.app` |
| `variable` | Paramètre d'entrée | `var.env` |
| `locals` | Valeurs calculées, internes au projet | `local.prefix` |
| `output` | Valeur exposée (affichée, ou lue par un autre projet/module) | `module.kv.id` |
| `module` | Appel d'un ensemble de `.tf` réutilisable | `module.kv.<output>` |
| `import` / `moved` / `removed` | Adopter, renommer, ou abandonner une ressource dans le tfstate | — |

<div class="tip mt-4">

La différence clé : **`resource`** = « c'est à moi, je le crée / modifie / supprime » vs **`data`** = « ça existe, je veux juste le lire ».

</div>

---
clicks: 3
---

# resource vs data, locals, provider

<div class="grid grid-cols-2 gap-4 focus-compact">
<div>

<FocusCard :at="0">

#### `data` : je LIS l'existant

```hcl
# Le VNet appartient à l'équipe réseau : je le LIS
data "azurerm_subnet" "app" {
  name                 = "snet-app"
  virtual_network_name = "vnet-hub"
  resource_group_name  = "rg-network"
}
```

</FocusCard>

<FocusCard :at="1">

#### `resource` : je GÈRE

```hcl
# Mon Key Vault : je le GÈRE
resource "azurerm_key_vault" "kv" {
  # ...
  network_acls {
    default_action             = "Deny"
    bypass                     = "AzureServices"
    virtual_network_subnet_ids = [data.azurerm_subnet.app.id]
  }
}
```

</FocusCard>

</div>
<div>

<FocusCard :at="2">

#### `locals` : valeurs calculées

```hcl
locals {
  prefix = "formation-${var.env}"
  tags = {
    env        = var.env
    managed_by = "terraform"
    projet     = "formation"
  }
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-${local.prefix}"
  location = var.location
  tags     = local.tags
}
```

</FocusCard>

<FocusCard :at="3">

#### `provider` : alias pour un 2ᵉ abonnement

```hcl
provider "azurerm" {
  alias           = "hub"
  features {}
  subscription_id = var.hub_subscription_id
}
data "azurerm_virtual_network" "hub" {
  provider = azurerm.hub
  # ...
}
```

</FocusCard>

</div>
</div>

---
clicks: 2
---

# Quelques outils du langage

<div class="grid grid-cols-2 gap-4 focus-compact">
<FocusCard :at="0">

### Créer N ressources : `for_each`

```hcl
variable "secrets" {
  type = set(string)
  default = ["db-password", "api-key"]
}

resource "azurerm_key_vault_secret" "s" {
  for_each     = var.secrets
  name         = each.key
  value        = "a-changer"
  key_vault_id = azurerm_key_vault.kv.id
}
# → azurerm_key_vault_secret.s["api-key"]
```

</FocusCard>
<div>

<FocusCard :at="1">

### Conditions et fonctions

```hcl
locals {
  sku = var.env == "prod" ? "premium" : "standard"
  nom = lower(replace("KV Formation", " ", "-"))
}

# Ressource optionnelle
resource "azurerm_monitor_diagnostic_setting" "d" {
  count = var.env == "prod" ? 1 : 0
  # ...
}
```

</FocusCard>

<FocusCard :at="2">

### Tester des expressions en direct

```powershell
terraform console
> upper("bonjour")
"BONJOUR"
```

</FocusCard>

</div>
</div>

---
layout: section
section: 10
---

# 10. Découper son infrastructure

Qui est responsable de quoi ?

---
clicks: 2
---

# Un seul gros projet ? Non.

<div class="grid grid-cols-2 gap-6 split">
<FocusCard :at="0">

### ❌ Le monolithe

<div class="mono-box">
  <div class="mono-title">main.tf <span>· 1 seul tfstate · Infra + Platform + Dev</span></div>
  <div class="chips">
    <span class="chip-r net">Resource Group</span><span class="chip-r net">Réseau privé</span>
    <span class="chip-r shr">Log Analytics</span><span class="chip-r shr">Managed Grafana</span>
    <span class="chip-r app">App Insights</span><span class="chip-r app">Key Vault</span>
  </div>
</div>

<div class="pains">
  <div><span>⏱️</span>Un <code>plan</code> de 15 min</div>
  <div><span>💥</span>Un tag d'app peut casser le réseau</div>
  <div><span>🔑</span>Droits sur tout pour tout le monde</div>
  <div><span>🔒</span>Conflits de verrou permanents</div>
</div>

</FocusCard>
<FocusCard v-click :at="1" last>

### ✅ Découper par responsabilité et cycle de vie

<div class="proj-grid">
  <div class="proj p-net">
    <div class="p-name">🌐 Socle<small>Resource Group, réseau privé</small></div>
    <div class="p-freq">changé <b>rarement</b></div>
    <div class="p-state">🗂️ tfstate</div>
  </div>
  <div class="proj p-shr">
    <div class="p-name">📊 Observabilité<small>Log Analytics, Managed Grafana</small></div>
    <div class="p-freq">changé <b>parfois</b></div>
    <div class="p-state">🗂️ tfstate</div>
  </div>
  <div class="proj p-app">
    <div class="p-name">🚀 App<small>App Insights, Key Vault</small></div>
    <div class="p-freq">changé <b>tous les jours</b></div>
    <div class="p-state">🗂️ tfstate</div>
  </div>
</div>

<div class="questions">
  <span>👤 <b>Qui</b> modifie ?</span>
  <span>🔁 <b>Quelle fréquence</b> ?</span>
  <span>💥 <b>Quel impact</b> si ça casse ?</span>
</div>

</FocusCard>
</div>

<div v-click class="equation">
  <span>1 projet</span><i>=</i><span>1 dossier / repo</span><i>=</i><span>1 tfstate</span><i>=</i><span>1 équipe propriétaire</span>
</div>

---
clicks: 3
---

# Exemple de découpage en couches

<div class="layers">

<div class="layer l-infra">
  <div class="l-head">🌐 Équipe Infra<small>projet « socle » · 1 tfstate</small></div>
  <div class="res">
    <b>Resource Group</b>
  </div>
  <div class="res">
    <b>Réseau privé</b>
    <small>VNet + subnets</small>
  </div>
</div>

<div v-click class="l-arrow"><span>data</span>➜</div>

<div v-after class="layer l-platform">
  <div class="l-head">📊 Équipe Platform<small>projet « observabilité » · 1 tfstate</small></div>
  <div class="res">
    <b>Log Analytics workspace</b>
    <small>lit : <i>Resource Group</i></small>
  </div>
  <div class="res">
    <b>Managed Grafana</b>
    <small>lit : <i>Log Analytics workspace</i></small>
  </div>
</div>

<div v-click class="l-arrow"><span>data</span>➜</div>

<div v-after class="layer l-dev">
  <div class="l-head">🚀 Équipe Dev<small>projet « app » · 1 tfstate</small></div>
  <div class="res">
    <b>Application Insights</b>
    <small>lit : <i>workspace_id</i> du Log Analytics workspace</small>
  </div>
  <div class="res">
    <b>Key Vault</b>
    <small>lit : <i>Resource Group</i>, <i>subnet</i> du réseau privé</small>
  </div>
</div>

</div>

<div v-click class="text-sm text-center opacity-80 mt-3">Chaque équipe a son projet et son tfstate. Les couches de droite <b>lisent</b> celles de gauche (<code>data</code> / <code>remote_state</code>), jamais l'inverse.<br><span class="opacity-70">🔐 Qui a le droit de faire quoi, selon les équipes : voir la slide <Link to="workflow">« Le workflow en équipe »</Link>.</span></div>

---

# Se brancher sur l'existant sans le posséder

<div class="max-w-2xl mx-auto">

### La `data` source

L'équipe projet **lit** le subnet du réseau par son nom :

```hcl
data "azurerm_subnet" "app" {
  name                 = "snet-app-a"
  virtual_network_name = "vnet-hub-frc"
  resource_group_name  = "rg-network-prod"
}

data "azurerm_log_analytics_workspace" "log" {
  name                = "log-platform-prod"
  resource_group_name = "rg-monitoring-prod"
}
```

<div class="tip text-sm">Couplage faible : il suffit de connaître le <b>nom</b> et d'avoir le droit de <b>lecture</b>.</div>

</div>

---
layout: section
section: 11
---

# 11. Versionner avec Git

---
clicks: 1
---

# Git : le minimum vital

<div class="grid grid-cols-2 gap-6">
<FocusCard :at="0">

### Le minimum à connaître

<div class="git-steps">
  <div class="g-step"><span class="g-n">1</span><div><b>Cloner</b><small>récupérer le dépôt en local</small></div><code>git clone</code></div>
  <div class="g-step"><span class="g-n">2</span><div><b>Créer une branche</b><small>jamais de travail direct sur <i>main</i></small></div><code>git switch -c</code></div>
  <div class="g-step"><span class="g-n">3</span><div><b>Vérifier son code</b><small>formater puis vérifier avant de commiter</small></div><code>fmt + plan</code></div>
  <div class="g-step"><span class="g-n">4</span><div><b>Commiter</b><small>un message clair, ex. <i>feat: ajout du Key Vault</i></small></div><code>git add + commit</code></div>
  <div class="g-step"><span class="g-n">5</span><div><b>Pousser</b><small>envoyer la branche sur le serveur</small></div><code>git push</code></div>
  <div class="g-step g-pr"><span class="g-n">6</span><div><b>Ouvrir une Pull Request</b><small>relue par l'équipe avant le merge</small></div><span class="g-ico">🔀</span></div>
</div>

</FocusCard>
<FocusCard :at="1" last>

### `.gitignore` Terraform

<div class="code-xs">

```bash
# Providers / modules téléchargés
.terraform/

# tfstate : JAMAIS dans Git (secrets !)
*.tfstate
*.tfstate.*

# Plans enregistrés
*.tfplan
tfplan

# Variables locales / secrètes
*.auto.tfvars
secrets.tfvars
crash.log
```

</div>

<div class="tip commit-note">À commiter : les <code>.tf</code>, <code>.terraform.lock.hcl</code>, les <code>.tfvars</code> <b>sans secrets</b>.</div>

</FocusCard>
</div>

---
clicks: 5
routeAlias: workflow
---

# Le workflow en équipe

<div class="flow2">
  <div class="rule compact">
    <div class="r-can"><div class="team">🧑‍💻</div><span class="r-mark">✅</span><div class="r-txt"><code>terraform plan</code><small>Dev peut le lancer et le relire</small></div></div>
    <div class="r-cant"><div class="team">🧑‍💻</div><span class="r-mark">❌</span><div class="r-txt"><code>terraform apply</code><small>impossible depuis un poste : seule la CI l'exécute</small></div></div>
  </div>

  <div class="f-steps">
    <div v-click class="f-step f-dev"><div class="team">🧑‍💻👩‍💻🧑‍💻</div><span>🌿 Équipe Dev</span><b>ouvre une Pull Request</b><small>depuis une branche <code>feature/x</code></small></div>
    <i v-after>➜</i>
    <div v-click class="f-step f-ci"><div class="team">🤖</div><span>⚙️ CI</span><b>fmt · validate · plan</b><small>le plan est publié en commentaire de la PR</small></div>
    <i v-after>➜</i>
    <div v-click class="f-step f-infra"><div class="team">🧑‍🔧</div><span>🌐 Équipe Infra</span><b>relit le code ET le plan</b><small>puis merge sur <code>main</code></small></div>
    <i v-after>➜</i>
    <div v-click class="f-step f-ci"><div class="team">🤖</div><span>🚀 CI</span><b>lance <code>terraform apply</code></b><small>automatique après le merge</small></div>
  </div>

  <div v-click class="wf-notes">
    <div class="info">Le relecteur voit l'<b>impact réel</b> du changement, pas seulement le diff.</div>
    <div class="info">Un retour arrière = un <code>git revert</code> + apply.</div>
    <div class="tip wf-atlantis">🛠️ <b>Atlantis</b> : outil open source qui fait ce flux <b>dans la PR</b> (<code>atlantis plan</code> / <code>atlantis apply</code> en commentaire). Variante : apply <i>avant</i> le merge.</div>
  </div>
</div>

---
layout: section
section: 12
---

# 12. Créer un module

Et le consommer depuis son repo Git

---
clicks: 3
---

# Pourquoi un module ?

<div class="grid grid-cols-2 gap-6">
<div class="ba-side" :class="{ 'ba-dim': $clicks >= 1 }">

Un module = **un dossier de `.tf`** avec des entrées (`variable`) et des sorties (`output`). C'est une **fonction** pour l'infra.

- 🧩 **Réutiliser** : 20 projets ont besoin d'un Key Vault
- 🛡️ **Standardiser** : RBAC, soft delete, tags… *par défaut*
- 🙈 **Simplifier** : 3 variables au lieu de 30

<div class="warn text-sm">Un module ne déclare <b>pas</b> de bloc <code>provider</code> ni de <code>backend</code> : c'est l'appelant qui décide.</div>

</div>
<div class="ba-side" :class="{ 'ba-dim': $clicks === 0 }">

<div class="ba">
  <div class="ba-head">
    <span v-if="$clicks < 2">❌ AVANT : le Key Vault est copié-collé partout</span>
    <span v-else>✅ APRÈS : un module, appelé par chaque projet</span>
  </div>
  <Transition name="ba-fade">
  <div v-if="$clicks >= 2" class="ba-mod">
    <div class="ba-dir">📦 terraform-azurerm-keyvault/ <small>repo Git dédié</small></div>
    <div class="ba-file">main.tf <small>azurerm_key_vault, écrit 1 seule fois</small><span class="ba-chip c-new">🔗 mis en commun</span></div>
    <Transition name="ba-fade">
    <div v-if="$clicks >= 3">
      <div class="ba-file">variables.tf <small>les entrées</small></div>
      <div class="ba-file">outputs.tf <small>les sorties</small></div>
      <div class="ba-file">versions.tf <small>required_providers (sans provider{} !)</small></div>
      <div class="ba-file">README.md <small>comment l'utiliser</small></div>
      <div class="ba-file">examples/simple/main.tf</div>
    </div>
    </Transition>
  </div>
  </Transition>
  <div v-for="a in ['app-a', 'app-b', 'app-c']" :key="a">
    <div class="ba-dir">📁 {{ a }}/</div>
    <div v-if="$clicks < 2" class="ba-file">main.tf <small><b>data</b> + <b>azurerm_key_vault</b> (12 lignes) copié-collé</small><span class="ba-chip c-old">⚠ dupliqué</span></div>
    <div v-else class="ba-file">main.tf <small><b>module "kv" {…}</b> (7 lignes)</small><span class="ba-chip c-mod">↑ réutilise</span></div>
  </div>
</div>

<div class="ba-note">
  <span v-if="$clicks < 2">⚠ Même bloc ×3 : une correction = 3 modifications, et les copies divergent.</span>
  <span v-else>✨ Les 12 lignes sont <b>mises en commun</b> dans le module. Chaque projet ne garde que <b>7 lignes</b> : la <code>source</code> et ce qui lui est propre (nom, RG, location, tags).</span>
</div>

</div>
</div>

---
clicks: 6
---

# Anatomie du module

<div class="grid grid-cols-[0.75fr_1.7fr] gap-6">
<div class="ba">
  <div class="ba-dir mt-f" :class="{ on: $clicks === 6 }">📦 terraform-azurerm-keyvault/</div>
  <div class="ba-file mt-f" :class="{ on: $clicks === 0 }">versions.tf</div>
  <div class="ba-file mt-f" :class="{ on: $clicks >= 1 && $clicks <= 3 }">main.tf</div>
  <div class="ba-file mt-f" :class="{ on: $clicks === 4 }">variables.tf</div>
  <div class="ba-file mt-f" :class="{ on: $clicks === 5 }">outputs.tf</div>
  <div class="ba-file mt-f">README.md</div>
  <div class="ba-file mt-f">examples/simple/main.tf</div>
</div>
<div class="code-sm">

<div v-if="$clicks === 0">

```hcl
# versions.tf  (pas de bloc provider{} !)
terraform {
  required_version = ">= 1.9"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

<div class="mt-notes">Le module dit <b>de quoi il a besoin</b> ; c'est l'appelant qui configure le provider.</div>

</div>
<div v-else-if="$clicks <= 3">

```hcl {all|12-16|5-10}{at:2}
# main.tf
data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "this" {
  # 🎛️ variabilisé : fourni par le consommateur
  name                = var.name
  location            = var.location
  resource_group_name = var.resource_group_name
  sku_name            = var.sku_name
  tags                = merge(var.tags, { managed_by = "terraform" })

  # 🔒 figé : imposé par le module
  tenant_id                     = data.azurerm_client_config.current.tenant_id
  soft_delete_retention_days    = 90
  purge_protection_enabled      = true
  public_network_access_enabled = false
}
```

<div class="mt-notes">
  <span v-if="$clicks === 1">Le <code>azurerm_key_vault</code>, écrit <b>une seule fois</b>.</span>
  <span v-else-if="$clicks === 2">🔒 <b>Figé</b> : les bonnes pratiques de sécurité, que personne ne peut oublier.</span>
  <span v-else>🎛️ <b>Variabilisé</b> : ce qui change d'un projet à l'autre.</span>
</div>

</div>
<div v-else-if="$clicks === 4">

```hcl
# variables.tf
variable "name"                { type = string }
variable "resource_group_name" { type = string }
variable "location"            { type = string }

variable "sku_name" {
  type    = string
  default = "standard"
}
variable "tags" {
  type    = map(string)
  default = {}
}
```

</div>
<div v-else-if="$clicks === 5">

```hcl
# outputs.tf
output "id"        { value = azurerm_key_vault.this.id }
output "vault_uri" { value = azurerm_key_vault.this.vault_uri }
```

</div>
<div v-else>

```powershell
git add . ; git commit -m "feat: module key vault"
git tag v1.0.0
git push origin main --tags
```

<div class="mt-notes">On publie le module avec un <b>tag</b> : c'est sa version.</div>

</div>
</div>
</div>

---
clicks: 3
---

# Consommer le module

<div class="code-sm">

```hcl {2|3-6|12|all}
module "kv" {
  source = "git::ssh://git@github.com/mon-org/terraform-azurerm-keyvault.git?ref=v1.0.0"
  name                = "kv-app-a-${var.env}"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  tags                = local.tags
}

resource "azurerm_key_vault_secret" "db_password" {
  name         = "db-password"
  value        = var.db_password
  key_vault_id = module.kv.id
}
```

</div>

<div class="mt-notes text-base">
  <div v-if="$clicks === 0">
    <div>📌 <code>?ref=v1.0.0</code> : <b>toujours</b> épingler un tag, sinon chaque <code>init</code> prend la dernière version de <code>main</code>.</div>
    <div>🔑 URL <b>SSH</b> : Terraform utilise la clé SSH du poste (ou de la CI) pour cloner le repo privé.</div>
  </div>
  <div v-else-if="$clicks === 1">🎛️ Les <b>variables</b> du module : <code>name</code>, <code>resource_group_name</code> et <code>location</code> sont obligatoires, <code>tags</code> est optionnel.</div>
  <div v-else-if="$clicks === 2">🔌 <code>module.kv.id</code> : la <b>sortie</b> <code>id</code> du module, branchée ici sur la ressource suivante.</div>
  <div v-else>
    <div>⬇️ <code>terraform init</code> télécharge le module dans <code>.terraform/modules/</code>.</div>
    <div>🔄 Après un changement de <code>ref</code> : <code>terraform init -upgrade</code>.</div>
  </div>
</div>

---
clicks: 1
---

# Faire évoluer un module

<div class="grid grid-cols-2 gap-8">
<FocusCard :at="0">

### Versionnement sémantique

| Changement | Version |
|---|---|
| Correction de bug | `v1.0.0` → `v1.0.1` |
| Nouvelle variable **optionnelle** | `v1.0.1` → `v1.1.0` |
| Variable renommée / supprimée, ressource recréée | `v1.1.0` → `v2.0.0` |

</FocusCard>
<FocusCard :at="1" last>

### Renommer sans détruire

Si vous déplacez une ressource dans un module, l'adresse change : Terraform voudrait détruire / recréer. Le bloc `moved` évite ça :

```hcl
moved {
  from = azurerm_key_vault.kv
  to   = module.kv.azurerm_key_vault.this
}
```

<div class="tip text-sm">Avant d'écrire le vôtre, regardez les modules officiels Microsoft : <b>Azure Verified Modules</b> (<i>aka.ms/avm</i>).</div>

</FocusCard>
</div>

---
layout: section
section: 13
---

# Bonus : outils

GitHub Copilot et Atlantis

---
class: copilot-small
---

# Copilot : un bon assistant… à surveiller

<div class="cp-grid">

<div class="cp-col cp-good">

### 👍 Ce qu'il fait bien

- 🧱 Générer le squelette d'une ressource
- 📄 Écrire `variables.tf` / `outputs.tf`
- 📝 Ajouter descriptions et validations
- 🔍 **Expliquer un plan** ou une erreur
- 🔁 Convertir `az cli` en Terraform

<div class="cp-prompt">« Explique-moi pourquoi ce plan veut remplacer <code>(-/+)</code> mon Key Vault »</div>

</div>

<div class="cp-col cp-bad">

### ⚠️ Les pièges

- 🎭 Il **invente** des arguments ou des syntaxes obsolètes
- 🙈 Il ne connaît pas **votre** tfstate ni vos conventions
- 🔓 Il propose parfois des configs **peu sûres**

### 🏅 Règles d'or

- ✅ `terraform validate` + `plan` **à chaque fois**
- 📚 Vérifier dans la doc du *registry*
- 🔐 Aucun secret ni tfstate dans le chat
- 🧑‍⚖️ Vous restez **responsable** de l'apply

</div>

</div>

<div class="info text-sm mt-3">Astuce : donnez du contexte dans <code>.github/copilot-instructions.md</code>.</div>

---
class: copilot-small
---

# Atlantis : plan et apply depuis la PR

<div class="cp-grid">

<div class="cp-col cp-good">

### 🔄 Le déroulé

- 🌿 On ouvre une **Pull Request** avec du Terraform
- 📋 Atlantis lance `terraform plan` et le **poste en commentaire**
- 👀 L'équipe relit le code **et** le plan, puis approuve
- 🚀 On commente `atlantis apply` : Atlantis applique et **répond dans la PR**
- 🔀 On merge

```text
atlantis plan
atlantis apply
```

</div>

<div class="cp-col cp-bad">

### 🎯 Pourquoi l'utiliser

- 👁️ **Visibilité** : tout l'historique est dans la PR
- 🔑 Les devs proposent du Terraform **sans avoir les credentials**
- 🔒 **Verrou** par dossier tant que la PR n'est pas mergée
- 🏠 **Auto-hébergé** : vos secrets restent chez vous
- 🔌 GitHub, GitLab, Bitbucket, **Azure DevOps**

</div>

</div>

---
class: atlantis-slide
---

# Atlantis en action

<div class="atlantis-fig">
  <AtlantisGif src="/atlantis/intro1.gif" alt="Atlantis : plan et apply en commentaire de la Pull Request" />
  <div class="atlantis-src">Source : <a href="https://www.runatlantis.io/blog/2017/introducing-atlantis.html" target="_blank">runatlantis.io/blog/2017/introducing-atlantis.html</a></div>
</div>

---
layout: center
class: text-center
---

# Récapitulatif

<div class="text-left inline-block">

✅ **IaC** : versionné, reproductible, relu<br/>
✅ **Terraform** : une syntaxe, des providers<br/>
✅ `fmt` → `init` → `plan` → `apply` (→ `destroy`)<br/>
✅ **Variables** pour paramétrer, **outputs** pour exposer<br/>
✅ **Code / tfstate / Réalité** : plan lit, apply écrit<br/>
✅ **tfstate distant** dans un Blob, avec verrou<br/>
✅ `resource` je gère, `data` je lis<br/>
✅ Un projet = un tfstate = une équipe<br/>
✅ **Git** + PR + CI<br/>
✅ **Modules** versionnés par tag Git

</div>

---
layout: end
---

# Merci ! Des questions ?

<div class="mt-4">Contact : <a href="https://github.com/ThomasGoetzmann">github.com/ThomasGoetzmann</a></div>
