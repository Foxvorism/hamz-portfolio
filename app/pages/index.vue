<script setup lang="ts">
import { onBeforeUnmount, onMounted } from "vue";

let revertEntranceAnimations: (() => void) | undefined;
let animationsDisposed = false;

onMounted(async () => {
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;

  const [{ gsap }, { ScrollTrigger }] = await Promise.all([
    import("gsap"),
    import("gsap/ScrollTrigger"),
  ]);

  if (animationsDisposed) return;

  gsap.registerPlugin(ScrollTrigger);
  const context = gsap.context(() => {
    const intro = gsap.timeline({ defaults: { ease: "power2.out" } });

    intro.from("[data-hero-copy]", {
      autoAlpha: 0,
      y: 18,
      duration: 0.7,
      stagger: 0.1,
    });
    intro.from(
      "[data-hero-portrait]",
      { autoAlpha: 0, y: 24, scale: 0.985, duration: 1 },
      0.1,
    );

    gsap.utils
      .toArray<HTMLElement>("[data-scroll-reveal]")
      .forEach((element) => {
        gsap.fromTo(
          element,
          { autoAlpha: 0, y: 24 },
          {
            autoAlpha: 1,
            y: 0,
            duration: 0.7,
            ease: "power2.out",
            scrollTrigger: {
              trigger: element,
              start: "top 88%",
              once: true,
            },
          },
        );
      });
  });

  revertEntranceAnimations = () => context.revert();
});

onBeforeUnmount(() => {
  animationsDisposed = true;
  revertEntranceAnimations?.();
});

useSeoMeta({
  title: "Irham Maulana Johani | Portfolio",
  description: "Selected projects and experience from Irham Maulana Johani.",
});
</script>
<template>
  <main id="top">
    <HeroSection />
    <ProfileSummary />
    <ExperienceTimeline />
    <WorkSection />
    <AboutSection />
    <ContactSection />
  </main>
</template>
