---
theme: .
layout: default
routerMode: hash
---

# Simple Slides Template

This is a Slidev theme inspired by the style of [Touying](https://touying-typ.github.io/).

Choose a template:

- <a :href="getUrl('simple')" class="text-primary">Simple</a>
- <a :href="getUrl('simple-serif')" class="text-primary">Simple Serif</a>

<script setup>
function getUrl(preset) {
  return `${import.meta.env.BASE_URL}${preset}/`
}
</script>
