<script setup lang="ts">
import { projects } from "~/data/portfolio";
</script>
<template>
<section
  id="work"
  class="relative z-1 mx-[calc(50%-50vw)] w-screen max-w-none border-t border-border bg-bg px-[max(1.5rem,calc((100vw-var(--container-content))/2))] py-30 max-[760px]:py-20"
>
  <div
    data-scroll-reveal
    class="mb-12 flex items-end justify-between gap-8 max-[760px]:flex-col max-[760px]:items-start max-[760px]:gap-4"
  >
    <div>
      <p
        class="mb-6 text-[0.7rem] font-[650] uppercase tracking-[0.14em] text-violet"
      >
        Selected work <span class="ps-1 text-text-subtle">— 01 / 02</span>
      </p>
      <h2
        class="m-0 text-[clamp(2.7rem,5vw,4.4rem)] font-medium leading-[1.03] tracking-[-0.065em]"
      >
        Built to solve<br /><span class="text-text-muted"
          >real problems.</span
        >
      </h2>
    </div>
    <p class="mb-[0.3rem] text-[0.78rem] text-text-subtle">
      Two projects to start with.<br />Case study details will be verified
      before publication.
    </p>
  </div>
  <div
    class="grid grid-cols-2 gap-6 max-[760px]:grid-cols-1 max-[760px]:gap-10"
  >
    <ProjectCard
      v-for="project in projects"
      :key="project.slug"
      :project="project"
      data-scroll-reveal
    />
  </div>
</section>
</template>
