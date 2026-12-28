<script setup lang="ts">
import { Analytics } from '@vercel/analytics/vue'

// Di sini, bukan di nuxt.config: fungsi titleTemplate tidak terbawa dari config,
// dan canonical/og:url harus mengikuti halaman yang sedang dibuka.
const route = useRoute()
const pageUrl = computed(() => `https://anandajein.my.id${route.path.replace(/\/+$/, '') || '/'}`)

useHead({
  titleTemplate: (title?: string) => {
    if (!title) return 'Jein Ananda'
    return title.includes('Jein Ananda') ? title : `${title} · Jein Ananda`
  },
  link: [{ rel: 'canonical', href: pageUrl }],
  meta: [{ property: 'og:url', content: pageUrl }]
})
</script>

<template>
  <div class="site-shell">
    <Navbar />
    <NuxtPage :key="$route.fullPath" />
    <Analytics />
  </div>
</template>