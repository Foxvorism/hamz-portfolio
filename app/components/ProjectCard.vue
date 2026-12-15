<script setup lang="ts">
import type { Project } from '~/data/portfolio'

defineProps<{ project: Project }>()
</script>

<template>
  <NuxtLink class="group block focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-4" :to="`/projects/${project.slug}`">
    <div class="relative isolate flex h-[clamp(250px,35vw,420px)] items-center justify-center overflow-hidden border border-border bg-[linear-gradient(145deg,#211a32,#111018_60%,#211633)] text-text-subtle transition-colors group-hover:border-violet motion-reduce:transition-none max-[760px]:h-[min(72vw,390px)]">
      <span class="absolute left-4 top-4 z-10 text-[0.72rem] text-violet">{{ project.number }}</span>
      <span class="z-10 border border-border bg-[rgb(12_11_18/55%)] px-3 py-[0.45rem] text-[0.66rem]">Project image placeholder</span>
      <span class="absolute left-[29%] top-[29%] aspect-square w-[42%] rounded-full bg-[radial-gradient(circle,rgb(168_117_255/27%),rgb(109_58_226/9%)_45%,transparent_70%)] blur-[10px]" aria-hidden="true"></span>
      <span class="absolute bottom-4 right-4 text-[1.2rem] text-violet" aria-hidden="true">↗</span>
    </div>
    <div class="mt-4 flex justify-between text-[0.68rem] text-text-subtle"><span>{{ project.category }}</span><span>{{ project.number }}</span></div>
    <h3 class="mb-1 mt-[0.55rem] text-[1.45rem] tracking-[-0.04em]">{{ project.title }}</h3>
    <p class="m-0 max-w-120 text-[0.86rem] text-text-muted">{{ project.summary }}</p>
  </NuxtLink>
</template>
