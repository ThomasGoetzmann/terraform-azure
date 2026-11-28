# Terraform sur Azure — slides (Slidev)

**➡️ [Ouvrir la présentation](https://thomasgoetzmann.github.io/terraform-azure/) ⬅️**

```bash
npm install
npm run dev      # présentation en local
npm run build    # génère dist/index.html (site statique)
npx serve dist   # servir le build (les modules JS ne se chargent pas en file://)
npm run export   # export PDF (Playwright Chromium)
```

- `slides.md` : le contenu
- `components/StateTriad.vue` : schéma animé code / tfstate / Azure (slides plan & apply)
- `layouts/section.vue` : slide de section (`layout: section` + `section: N` dans le frontmatter)
- `global-top.vue` : reporte la couleur de la section courante sur les slides de contenu
- `style.css` : styles globaux (palette des sections : classes `.sec-1` … `.sec-13`)
