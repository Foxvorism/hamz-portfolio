<script setup lang="ts">
import { profile } from "~/data/portfolio";
</script>
<template>
<section
  id="contact"
  class="relative mx-[calc(50%-50vw)] min-h-122.5 w-screen max-w-none border-t border-border px-[max(1.5rem,calc((100vw-var(--container-content))/2))] py-20 max-[760px]:min-h-117.5"
>
  <p
    data-scroll-reveal
    class="mb-6 text-[0.7rem] font-[650] uppercase tracking-[0.14em] text-violet"
  >
    Contact <span class="ps-1 text-text-subtle">— 04 / 04</span>
  </p>
  <h2
    data-scroll-reveal
    class="m-0 text-[clamp(3.5rem,8vw,7rem)] font-medium leading-[1.03] tracking-[-0.065em]"
  >
    Have a good<br /><span class="text-text-muted">project in mind?</span>
  </h2>
  <p data-scroll-reveal class="mt-6 text-text-muted">
    Contact details will be added after verification.
  </p>
  <div
    data-scroll-reveal
    class="flex gap-8 text-[0.78rem] text-violet max-[760px]:flex-col max-[760px]:gap-2"
  >
    <span>{{ profile.email }}</span
    ><span>{{ profile.linkedin }}</span>
  </div>
  <span
    class="absolute bottom-20 right-0 text-[0.75rem] text-text-subtle max-[760px]:bottom-10 max-[760px]:left-0 max-[760px]:right-auto"
    >{{ profile.location }}</span
  >
</section>
</template>
