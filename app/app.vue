<script setup lang="ts">
useHead({
  htmlAttrs: {
    class: "scroll-smooth motion-reduce:scroll-auto [scroll-padding-top:6rem] [scrollbar-color:#6d3ae2_transparent] [scrollbar-width:thin] [&::-webkit-scrollbar]:w-[10px] [&::-webkit-scrollbar-track]:bg-transparent [&::-webkit-scrollbar-thumb]:rounded-full [&::-webkit-scrollbar-thumb]:border-2 [&::-webkit-scrollbar-thumb]:border-transparent [&::-webkit-scrollbar-thumb]:bg-[#6d3ae2] [&::-webkit-scrollbar-thumb]:bg-clip-padding [&::-webkit-scrollbar-thumb:hover]:bg-[#a875ff]",
  },
})
</script>

<template>
  <div class="min-h-screen w-full overflow-x-clip bg-bg font-body text-base leading-relaxed text-text scheme-dark">
    <SiteHeader />
    <NuxtPage />
    <footer class="mx-auto flex min-h-25 w-[min(calc(100%-3rem),var(--container-content))] items-center justify-between border-t border-border text-[0.69rem] text-text-subtle max-[760px]:min-h-30 max-[760px]:flex-wrap max-[760px]:gap-2 max-[760px]:py-6 max-[760px]:[&>p]:order-3 max-[760px]:[&>p]:basis-full">
      <NuxtLink class="text-[1.3rem] font-extrabold tracking-[-0.08em] focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-[5px]" to="/" aria-label="Irham Maulana Johani, home">IMJ<span class="ps-0.5 text-violet">â€¢</span></NuxtLink>
      <p class="m-0">Portfolio foundation Â· <span class="text-text-muted">Content and media are being verified.</span></p>
      <a class="text-text-muted focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-[5px]" href="#top">Back to top â†‘</a>
    </footer>
  </div>
</template>
