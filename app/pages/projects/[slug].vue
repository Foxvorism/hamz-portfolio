<script setup lang="ts">
import { projects } from '~/data/portfolio'

const route = useRoute()
const project = computed(() => projects.find((item) => item.slug === route.params.slug))

if (!project.value) {
  throw createError({ statusCode: 404, statusMessage: 'Project not found' })
}

useSeoMeta({
  title: () => `${project.value?.title ?? 'Project'} — Irham Maulana Johani`,
  description: () => project.value?.summary ?? 'Project details.'
})
</script>

<template>
  <main v-if="project" id="top" class="mx-auto w-[min(calc(100%_-_3rem),var(--container-content))] pb-24 pt-8 max-[760px]:w-[min(calc(100%_-_2rem),var(--container-content))] max-[760px]:pt-6">
    <NuxtLink class="mb-16 inline-block text-[0.78rem] text-text-muted hover:text-violet focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-4 max-[760px]:mb-12" to="/#work">← Back to selected work</NuxtLink>
    <p class="mb-6 text-[0.7rem] font-[650] uppercase tracking-[0.14em] text-violet">Case study <span class="ps-1 text-text-subtle">— {{ project.number }}</span></p>
    <div class="mb-8 flex items-end justify-between gap-12 max-[760px]:flex-col max-[760px]:items-start max-[760px]:gap-6">
      <div>
        <p class="text-[0.78rem] text-text-muted">{{ project.category }}</p>
        <h1 class="m-0 text-[clamp(3.5rem,8vw,7rem)] font-medium leading-[0.98] tracking-[-0.07em]">{{ project.title }}</h1>
      </div>
      <p class="mb-[0.4rem] max-w-[350px] text-text-muted">{{ project.summary }}</p>
    </div>
    <div class="relative isolate grid min-h-[430px] place-items-center overflow-hidden border border-border bg-[linear-gradient(145deg,#211a32,#111018_60%,#211633)] text-[0.8rem] text-text-subtle max-[760px]:min-h-[300px]">
      <span>Project image placeholder</span>
      <span class="absolute left-[35%] top-[35%] aspect-square w-[30%] rounded-full bg-[radial-gradient(circle,rgb(168_117_255_/_27%),rgb(109_58_226_/_9%)_45%,transparent_70%)] blur-[10px]" aria-hidden="true"></span>
      <small class="absolute bottom-4 left-4 z-10 max-w-[70%]">{{ project.mediaNote }}</small>
    </div>
    <div class="grid grid-cols-2 gap-x-[8vw] gap-y-12 py-20 max-[760px]:grid-cols-1 max-[760px]:gap-6 max-[760px]:py-12">
      <section class="border-t border-border pt-5">
        <p class="mb-2 text-[0.62rem] font-[650] uppercase tracking-[0.14em] text-violet">Overview</p>
        <h2 class="mb-2 text-[1.35rem] font-[550]">Context</h2>
        <p class="text-[0.85rem] text-text-muted">{{ project.context }}</p>
      </section>
      <section class="border-t border-border pt-5">
        <p class="mb-2 text-[0.62rem] font-[650] uppercase tracking-[0.14em] text-violet">Contribution</p>
        <h2 class="mb-2 text-[1.35rem] font-[550]">Role</h2>
        <p class="text-[0.85rem] text-text-muted">{{ project.role }}</p>
      </section>
      <section class="border-t border-border pt-5">
        <p class="mb-2 text-[0.62rem] font-[650] uppercase tracking-[0.14em] text-violet">Tools</p>
        <h2 class="mb-2 text-[1.35rem] font-[550]">Stack</h2>
        <p v-if="project.stack.length" class="flex flex-wrap gap-2">
          <span v-for="tool in project.stack" :key="tool" class="border border-border px-[0.6rem] py-[0.35rem] text-[0.74rem]">{{ tool }}</span>
        </p>
        <p v-else class="text-[0.85rem] text-text-muted">Stack to confirm.</p>
      </section>
      <section class="border-t border-border pt-5">
        <p class="mb-2 text-[0.62rem] font-[650] uppercase tracking-[0.14em] text-violet">Open items</p>
        <h2 class="mb-2 text-[1.35rem] font-[550]">{{ project.status }}</h2>
        <p class="text-[0.85rem] text-text-muted">Problem details, process, decisions, measurable outcomes, and approved media will be added when confirmed.</p>
      </section>
    </div>
    <NuxtLink class="flex justify-between border-t border-border py-6 text-violet focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-4" :to="`/projects/${projects[(projects.findIndex((item) => item.slug === project.slug) + 1) % projects.length]!.slug}`">Next project <span>↗</span></NuxtLink>
  </main>
</template>
