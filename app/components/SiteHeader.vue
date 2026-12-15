<script setup lang="ts">
const links = [
  { label: 'Work', href: '/#work' },
  { label: 'Experience', href: '/#experience' },
  { label: 'About', href: '/#about' },
  { label: 'Contact', href: '/#contact' }
]

const route = useRoute()
</script>

<template>
  <header v-if="route.path !== '/'" class="mx-auto flex min-h-18 w-[min(calc(100%-2rem),var(--container-content))] items-center justify-between border-b border-border md:min-h-22 md:w-[min(calc(100%-3rem),var(--container-content))]">
    <NuxtLink class="text-[1.3rem] font-extrabold tracking-[-0.08em] focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-[5px]" to="/" aria-label="Irham Maulana Johani, home">IMJ<span class="ps-0.5 text-violet">•</span></NuxtLink>
    <nav class="flex gap-4 md:gap-[clamp(1rem,3vw,2.75rem)]" aria-label="Main navigation">
      <NuxtLink v-for="link in links" :key="link.label" class="text-[0.7rem] text-text-muted hover:text-violet focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-[5px] md:text-[0.78rem]" :to="link.href">{{ link.label }}</NuxtLink>
    </nav>
    <span class="hidden text-[0.78rem] uppercase tracking-[0.12em] text-text-muted md:block">Portfolio · 2026</span>
  </header>
</template>
