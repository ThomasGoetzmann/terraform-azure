<script setup lang="ts">
import { watchEffect } from 'vue'
import { useNav } from '@slidev/client'

// Pose sur <html> la classe sec-N de la dernière slide de section rencontrée
// (frontmatter `section: N`), pour que les slides suivantes reprennent sa couleur.
const { currentSlideNo, slides } = useNav()

watchEffect(() => {
  let sec = ''
  for (const route of slides.value) {
    if (route.no > currentSlideNo.value) break
    const n = route.meta?.slide?.frontmatter?.section
    if (n) sec = `sec-${n}`
  }
  const cl = document.documentElement.classList
  cl.forEach(c => { if (/^sec-\d+$/.test(c) && c !== sec) cl.remove(c) })
  if (sec) cl.add(sec)
})
</script>

<template><div /></template>
