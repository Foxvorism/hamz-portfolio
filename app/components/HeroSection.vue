<script setup lang="ts">
import { nextTick, ref } from "vue";

const menuOpen = ref(false);
const menuTrigger = ref<HTMLButtonElement | null>(null);
const firstMenuLink = ref<HTMLAnchorElement | null>(null);
const heroLinks = [
  {
    label: "LinkedIn",
    username: "Irham Maulana Johani",
    href: "https://www.linkedin.com/in/irhammaulana-j/",
    icon: "linkedin",
  },
  {
    label: "Instagram",
    username: "@irhammaulana.j_",
    href: "https://www.instagram.com/irhammaulana.j_/",
    icon: "instagram",
  },
  {
    label: "GitHub",
    username: "@Foxvorism",
    href: "https://github.com/Foxvorism",
    icon: "github",
  },
  {
    label: "Email",
    username: "imjohani2005@gmail.com",
    href: "mailto:imjohani2005@gmail.com",
    icon: "email",
  },
];

async function toggleMenu() {
  menuOpen.value = !menuOpen.value;
  if (menuOpen.value) {
    await nextTick();
    firstMenuLink.value?.focus();
  }
}

function closeMenu() {
  menuOpen.value = false;
}

function handleEscape() {
  if (menuOpen.value) {
    menuOpen.value = false;
    menuTrigger.value?.focus();
  }
}
</script>
<template>
<div class="relative z-0 h-[200svh]">
  <section
    class="sticky top-0 isolate h-svh min-h-svh overflow-hidden bg-[radial-gradient(ellipse_at_50%_88%,rgb(64_27_111/42%),transparent_43%),radial-gradient(ellipse_at_7%_58%,rgb(31_13_54/72%),transparent_32%),var(--color-bg)]"
    aria-label="Introduction"
    @keydown.esc.stop.prevent="handleEscape"
  >
    <div
      class="pointer-events-none absolute inset-0 -z-10 bg-[radial-gradient(ellipse_at_87%_72%,rgb(109_58_226/18%),transparent_30%)]"
      aria-hidden="true"
    ></div>

    <header
      class="absolute inset-x-0 top-0 z-40 grid grid-cols-[1fr_auto_1fr] items-start p-[clamp(1.4rem,4vw,3.8rem)] max-[700px]:p-5"
    >
      <h1
        data-hero-copy
        class="m-0 font-hero-display text-[clamp(1.2rem,2.7vw,2.7rem)] font-[650] leading-[0.98] tracking-[-0.065em] max-[700px]:text-[clamp(1.2rem,5vw,1.7rem)]"
      >
        Irham Maulana<br /><span class="text-text-muted">Johani</span>
      </h1>
      <NuxtLink
        data-hero-copy
        class="justify-self-center pt-[0.15rem] font-hero-display text-[clamp(1.8rem,2.5vw,2.5rem)] font-extrabold tracking-[-0.08em] focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-4 max-[700px]:text-[1.8rem]"
        to="/"
        aria-label="IMJ, home"
        >IMJ<span class="ps-0.5 text-violet">•</span></NuxtLink
      >
      <button
        ref="menuTrigger"
        data-hero-copy
        class="grid size-14 justify-self-end place-items-center rounded-[0.2rem] border border-text/55 bg-bg/80 text-[1.5rem] text-text hover:border-violet focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-1 max-[700px]:size-11 max-[700px]:text-[1.2rem]"
        type="button"
        aria-controls="home-navigation"
        :aria-expanded="menuOpen"
        :aria-label="menuOpen ? 'Close navigation' : 'Open navigation'"
        @click="toggleMenu"
      >
        <span aria-hidden="true">{{ menuOpen ? "×" : "☰" }}</span>
      </button>
    </header>

    <nav
      v-if="menuOpen"
      id="home-navigation"
      class="absolute right-[clamp(1.4rem,4vw,3.8rem)] top-[6.2rem] z-50 grid w-[min(20rem,calc(100vw-2.8rem))] border border-border bg-surface p-[0.7rem]"
      aria-label="Main navigation"
    >
      <a
        ref="firstMenuLink"
        class="p-3 text-text-muted hover:text-violet focus-visible:outline-2 focus-visible:outline-violet"
        href="#work"
        @click="closeMenu()"
        >Selected work</a
      >
      <a
        class="p-3 text-text-muted hover:text-violet focus-visible:outline-2 focus-visible:outline-violet"
        href="#experience"
        @click="closeMenu()"
        >Experience</a
      >
      <a
        class="p-3 text-text-muted hover:text-violet focus-visible:outline-2 focus-visible:outline-violet"
        href="#about"
        @click="closeMenu()"
        >About</a
      >
      <a
        class="p-3 text-text-muted hover:text-violet focus-visible:outline-2 focus-visible:outline-violet"
        href="#contact"
        @click="closeMenu()"
        >Contact</a
      >
    </nav>

    <div
      class="pointer-events-none absolute inset-x-0 bottom-0 z-10 flex h-[88svh] justify-center max-[700px]:h-[70svh] max-[380px]:h-[66svh]"
    >
      <img
        data-hero-portrait
        class="block h-full w-auto max-w-[92vw] select-none object-contain object-bottom [-webkit-user-drag:none]"
        src="/assets/images/portrait_pic_cl.webp"
        alt="Temporary portrait placeholder"
        draggable="false"
        fetchpriority="high"
        decoding="async"
      />
    </div>

    <div
      data-hero-copy
      class="absolute inset-y-0 left-[clamp(1.5rem,5vw,5rem)] z-20 flex items-center max-[700px]:left-5"
    >
      <div
        class="grid gap-5 text-[0.78rem] leading-[1.45] max-[700px]:gap-3"
      >
        <p class="m-0">
          <span
            class="mb-2 block text-[0.64rem] uppercase tracking-[0.14em] text-violet"
            >Role</span
          >
          <strong
            class="text-[clamp(0.82rem,1.3vw,1.25rem)] font-medium max-[700px]:text-[0.75rem]"
            >Frontend Developer</strong
          >
        </p>
        <p class="m-0">
          <span
            class="mb-2 block text-[0.64rem] uppercase tracking-[0.14em] text-violet"
            >Focus</span
          >
          <strong
            class="text-[clamp(0.82rem,1.3vw,1.25rem)] font-medium max-[700px]:text-[0.75rem]"
            >Web experiences<br />Digital products</strong
          >
        </p>
      </div>
    </div>
    <ul
      data-hero-copy
      class="absolute inset-y-0 right-[clamp(1.5rem,5vw,5rem)] z-20 m-0 grid list-none content-center justify-items-end gap-3 p-0 text-right max-[700px]:right-5 max-[700px]:gap-2"
    >
      <li v-for="link in heroLinks" :key="link.label">
        <a
          class="flex size-9 items-center justify-center rounded-lg border border-border bg-surface-raised text-violet transition-colors hover:border-violet hover:bg-surface focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-4"
          :href="link.href"
          :target="link.icon === 'email' ? undefined : '_blank'"
          :rel="link.icon === 'email' ? undefined : 'noreferrer'"
          :aria-label="`${link.label}: ${link.username}`"
        >
          <svg
            v-if="link.icon === 'email'"
            class="size-5 shrink-0"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true"
          >
            <path
              d="M3 5.5A2.5 2.5 0 0 1 5.5 3h13A2.5 2.5 0 0 1 21 5.5v13a2.5 2.5 0 0 1-2.5 2.5h-13A2.5 2.5 0 0 1 3 18.5v-13Zm2 .3v.6l7 5.1 7-5.1v-.6a.5.5 0 0 0-.5-.5h-13a.5.5 0 0 0-.5.5Zm14 3-6.4 4.7a1 1 0 0 1-1.2 0L5 8.8v9.7a.5.5 0 0 0 .5.5h13a.5.5 0 0 0 .5-.5V8.8Z"
            />
          </svg>
          <svg
            v-else-if="link.icon === 'instagram'"
            class="size-5 shrink-0"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true"
          >
            <path
              d="M7.5 2h9A5.5 5.5 0 0 1 22 7.5v9a5.5 5.5 0 0 1-5.5 5.5h-9A5.5 5.5 0 0 1 2 16.5v-9A5.5 5.5 0 0 1 7.5 2Zm0 2A3.5 3.5 0 0 0 4 7.5v9A3.5 3.5 0 0 0 7.5 20h9a3.5 3.5 0 0 0 3.5-3.5v-9A3.5 3.5 0 0 0 16.5 4h-9Z"
            />
            <path
              d="M12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10Zm0 2a3 3 0 1 0 0 6 3 3 0 0 0 0-6Zm5.3-3.5a1.2 1.2 0 1 1 0 2.4 1.2 1.2 0 0 1 0-2.4Z"
            />
          </svg>
          <svg
            v-else-if="link.icon === 'linkedin'"
            class="size-5 shrink-0"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true"
          >
            <path
              d="M5.2 3.5a2.2 2.2 0 1 0 0 4.4 2.2 2.2 0 0 0 0-4.4ZM3.4 9.5H7v11H3.4v-11Zm5.8 0h3.5V11h.1c.5-.9 1.7-1.9 3.5-1.9 3.7 0 4.4 2.4 4.4 5.5v5.9h-3.7v-5.2c0-1.2 0-2.8-1.8-2.8s-2.1 1.3-2.1 2.7v5.3H9.2v-11Z"
            />
          </svg>
          <svg
            v-else
            class="size-5 shrink-0"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true"
          >
            <path
              d="M12 .9a11.2 11.2 0 0 0-3.5 21.8c.6.1.8-.3.8-.6v-2.1c-3.2.7-3.9-1.4-3.9-1.4-.5-1.3-1.3-1.6-1.3-1.6-1-.7.1-.7.1-.7 1.1.1 1.7 1.1 1.7 1.1 1 .1.8 2.5 3.7 1.8.1-.7.4-1.2.7-1.5-2.6-.3-5.3-1.3-5.3-5.6 0-1.2.4-2.2 1.1-3-.1-.3-.5-1.5.1-3.1 0 0 .9-.3 3.1 1.1a10.8 10.8 0 0 1 5.7 0c2.2-1.4 3.1-1.1 3.1-1.1.6 1.6.2 2.8.1 3.1.7.8 1.1 1.8 1.1 3 0 4.3-2.6 5.3-5.3 5.6.4.3.8 1 .8 2v3c0 .3.2.7.8.6A11.2 11.2 0 0 0 12 .9Z"
            />
          </svg>
        </a>
      </li>
    </ul>
    <a
      data-hero-copy
      class="absolute bottom-[clamp(1.5rem,4vh,3rem)] right-[clamp(1.5rem,4vw,4rem)] z-30 text-[0.78rem] text-text focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-4 max-[700px]:bottom-6 max-[700px]:right-5"
      href="#work"
      >Selected work
      <span class="ps-3 text-violet" aria-hidden="true">↓</span></a
    >
    <p
      data-hero-copy
      class="absolute bottom-[clamp(1.5rem,4vh,3rem)] left-[clamp(1.5rem,4vw,4rem)] z-30 m-0 text-[0.78rem] tracking-widest text-text-subtle max-[700px]:bottom-6 max-[700px]:left-5"
      aria-hidden="true"
    >
      IMJ — 2026
    </p>
  </section>
</div>
</template>
