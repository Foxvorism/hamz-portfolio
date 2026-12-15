<script setup lang="ts">
import { profile } from "~/data/portfolio";
</script>
<template>
<section
  id="about"
  class="mx-[calc(50%-50vw)] w-screen max-w-none border-t border-border px-[max(1.5rem,calc((100vw-var(--container-content))/2))] py-30 max-[760px]:py-20"
>
  <p
    data-scroll-reveal
    class="mb-6 text-[0.7rem] font-[650] uppercase tracking-[0.14em] text-violet"
  >
    A little about me <span class="ps-1 text-text-subtle">— 03 / 04</span>
  </p>
  <div
    data-scroll-reveal
    class="grid grid-cols-[1fr_0.7fr] items-end gap-16 max-[760px]:grid-cols-1 max-[760px]:gap-6"
  >
    <h2
      class="m-0 text-[clamp(2.7rem,5vw,4.4rem)] font-medium leading-[1.03] tracking-[-0.065em]"
    >
      Curiosity, then<br /><span class="text-text-muted">craft.</span>
    </h2>
    <div class="max-w-105 text-text-muted">
      <p>{{ profile.bio }}</p>
      <p class="text-[0.75rem] text-text-subtle">
        Bio, confirmed skills, and location are placeholders until reviewed.
      </p>
    </div>
  </div>
  <div
    data-scroll-reveal
    class="relative isolate mt-12 flex h-72.5 items-end overflow-hidden border border-border bg-[linear-gradient(145deg,#211a32,#111018_60%,#211633)] p-4 text-[0.68rem] text-text-subtle max-[760px]:h-55"
  >
    <span>Workspace / portrait detail image · placeholder</span>
    <span
      class="absolute bottom-[-10%] right-[18%] aspect-square w-[30%] rounded-full bg-[radial-gradient(circle,rgb(168_117_255/27%),rgb(109_58_226/9%)_45%,transparent_70%)] blur-[10px]"
      aria-hidden="true"
    ></span>
  </div>
</section>
</template>
