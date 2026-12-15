<script setup lang="ts"></script>
<template>
  <section
    id="profile"
    class="relative z-10 mx-[calc(50%-50vw)] mt-[-100svh] grid w-screen max-w-none grid-cols-[0.85fr_1fr] items-center gap-16 border-t border-border bg-bg px-[max(1.5rem,calc((100vw-var(--container-content))/2))] py-16 max-[760px]:grid-cols-1 max-[760px]:gap-6 max-[760px]:py-14"
  >
    <div data-scroll-reveal>
      <p
        class="mb-5 flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.16em] text-violet"
      >
        <span class="h-px w-8 bg-violet" aria-hidden="true"></span>
        Profile <span class="text-text-subtle">/ 01</span>
      </p>
      <h2
        class="m-0 max-w-xl text-balance text-[clamp(2.5rem,4.5vw,4rem)] font-medium leading-[1.03] tracking-[-0.065em]"
      >
        Get to know me<br /><span class="text-text-muted"
          >and let's connect.</span
        >
      </h2>
    </div>
    <p
      data-scroll-reveal
      class="m-0 max-w-2xl border-l border-violet/40 pl-6 text-pretty text-[clamp(0.95rem,1.2vw,1.08rem)] leading-[1.8] text-text-muted max-[760px]:pl-4"
    >
      I'm an Applied Software Engineering Technology student at IPB University.
      I've worked on web and mobile apps, API integrations, database management,
      and functional testing. I build responsive applications with Next.js and
      Nuxt.js, and have contributed to enterprise software by turning business
      requirements into practical solutions. I'm always eager to learn new
      technologies and help create reliable, user-focused products.
    </p>
  </section>
</template>
