<script setup lang="ts">
import {
  computed,
  nextTick,
  onBeforeUnmount,
  onMounted,
  ref,
  watch,
} from "vue";

type TimelineItem = {
  id?: string;
  kind: "work" | "education";
  role: string;
  organization: string;
  period: string;
  description?: string | null;
  location?: string | null;
  imageUrl?: string | null;
};

const supabase = useSupabase();
const { data: experienceData, error: experienceLoadError } = await useAsyncData(
  "portfolio-experiences",
  async () => {
    const { data, error } = await supabase
      .from("experiences")
      .select(
        "id, type, title, organization, description, location, start_date, end_date, image_path",
      )
      .eq("is_published", true)
      .order("start_date", { ascending: true });

    if (error) throw error;

    const formatMonthYear = (date: string) => {
      const [year, month] = date.split("-");
      return `${month}-${year}`;
    };

    const getImageUrl = (imagePath: string | null) => {
      if (!imagePath) return null;
      if (/^https?:\/\//i.test(imagePath)) return imagePath;

      const path = imagePath.replace(/^\/+/, "");
      const storagePath = path.startsWith("images/") ? path : `images/${path}`;
      return supabase.storage.from("buckets").getPublicUrl(storagePath).data
        .publicUrl;
    };

    return data.map((item) => ({
      id: item.id,
      kind: item.type as "work" | "education",
      role: item.title,
      organization: item.organization,
      description: item.description,
      location: item.location,
      period: item.end_date
        ? `${formatMonthYear(item.start_date)} — ${formatMonthYear(item.end_date)}`
        : `${formatMonthYear(item.start_date)} — Present`,
      imageUrl: getImageUrl(item.image_path),
    }));
  },
  { default: () => [] },
);
const items = computed<TimelineItem[]>(() => experienceData.value ?? []);
const loadError = computed(() => Boolean(experienceLoadError.value));

const section = ref<HTMLElement | null>(null);
const track = ref<HTMLElement | null>(null);
const list = ref<HTMLOListElement | null>(null);
const scrollSceneActive = ref(false);
let gsapApi: typeof import("gsap").gsap | undefined;
let scrollTriggerApi:
  | typeof import("gsap/ScrollTrigger").ScrollTrigger
  | undefined;
let scrollScene: ReturnType<typeof import("gsap").gsap.matchMedia> | undefined;
let disposed = false;

async function setupScrollScene() {
  if (!gsapApi || !scrollTriggerApi || disposed) return;
  await nextTick();
  scrollScene?.revert();
  scrollSceneActive.value = false;
  if (!section.value || !track.value || !list.value || items.value.length === 0)
    return;

  scrollScene = gsapApi.matchMedia();
  scrollScene.add("(min-width: 761px)", () => {
    if (!section.value || !track.value || !list.value) return;

    const distance = () =>
      Math.max(0, list.value!.scrollWidth - track.value!.clientWidth);
    if (distance() <= 0) return;
    scrollSceneActive.value = true;

    gsapApi!.to(list.value, {
      x: () => -distance(),
      ease: "none",
      scrollTrigger: {
        trigger: section.value,
        start: "top top",
        end: () => `+=${distance()}`,
        pin: true,
        scrub: 0.8,
        anticipatePin: 1,
        invalidateOnRefresh: true,
      },
    });

    requestAnimationFrame(() => {
      if (!disposed) scrollTriggerApi!.refresh();
    });
    return () => {
      scrollSceneActive.value = false;
    };
  });
}

onMounted(async () => {
  const [{ gsap }, { ScrollTrigger }] = await Promise.all([
    import("gsap"),
    import("gsap/ScrollTrigger"),
  ]);
  if (disposed) return;
  gsapApi = gsap;
  scrollTriggerApi = ScrollTrigger;
  gsap.registerPlugin(ScrollTrigger);
  await setupScrollScene();
  document.fonts?.ready.then(setupScrollScene);
});

watch(() => items.value.length, setupScrollScene);

onBeforeUnmount(() => {
  disposed = true;
  scrollScene?.revert();
});
</script>

<template>
  <section
    id="experience"
    ref="section"
    aria-labelledby="experience-title"
    class="relative z-20 isolate mx-[calc(50%-50vw)] flex h-svh min-h-svh w-screen max-w-none flex-col justify-center overflow-hidden bg-bg py-[clamp(3rem,6vh,5rem)] max-[760px]:h-auto max-[760px]:min-h-0 max-[760px]:overflow-visible"
  >
    <div
      data-scroll-reveal
      class="mx-auto mb-28 flex w-[min(calc(100%-3rem),var(--container-content))] items-end justify-between gap-8 max-[760px]:flex-col max-[760px]:items-start max-[760px]:gap-4"
    >
      <div>
        <p
          class="mb-1 text-[0.7rem] font-semibold uppercase tracking-[0.14em] text-violet"
        >
          Experience <span class="ps-1 text-text-subtle">/ 02</span>
        </p>
        <h2
          id="experience-title"
          class="m-0 text-[clamp(2.7rem,5vw,4.4rem)] font-medium leading-[1.03] tracking-[-0.065em]"
        >
          Learning, work<br /><span class="text-text-muted">and growth.</span>
        </h2>
      </div>
      <p class="mb-[0.3rem] text-[0.78rem] text-text-subtle">
        Scroll down to move across the timeline, or swipe on mobile.<br />Dates
        and education details need confirmation.
      </p>
    </div>

    <p
      v-if="loadError"
      class="mx-auto w-[min(calc(100%-3rem),var(--container-content))] text-[0.85rem] text-text-subtle"
      role="status"
    >
      Data experience belum dapat dimuat. Periksa koneksi Supabase dan kebijakan
      akses tabel.
    </p>
    <p
      v-else-if="items.length === 0"
      class="mx-auto w-[min(calc(100%-3rem),var(--container-content))] text-[0.85rem] text-text-subtle"
      role="status"
    >
      Belum ada data experience yang dipublikasikan.
    </p>
    <div
      v-else
      ref="track"
      data-scroll-reveal
      class="experience-track relative h-[min(52svh,440px)] min-h-90 w-full overflow-x-auto overscroll-x-contain snap-x snap-proximity focus-visible:outline-2 focus-visible:outline-violet focus-visible:outline-offset-2 max-[760px]:h-97.5 max-[760px]:min-h-97.5"
      :class="{ 'is-pinned': scrollSceneActive }"
      tabindex="0"
      aria-label="Work experience and education timeline"
    >
      <div
        class="pointer-events-none absolute inset-x-0 top-1/2 z-0 h-px -translate-y-1/2 bg-linear-to-r from-violet via-violet/55 to-violet"
        aria-hidden="true"
      ></div>
      <ol
        ref="list"
        class="relative m-0 flex h-full w-max list-none gap-0 p-[0_5vw_0_max(5vw,calc((100vw-var(--container-content))/2))] max-[760px]:px-6"
      >
        <li
          v-for="(item, index) in items"
          :key="item.id ?? `${item.kind}-${item.organization}`"
          class="relative z-1 h-full shrink-0 basis-[clamp(420px,31vw,560px)] snap-start max-[760px]:h-95 max-[760px]:basis-[86vw]"
        >
          <span
            class="absolute left-38.5 top-1/2 z-1 size-2.75 -translate-y-1/2 rounded-full border-2 border-violet bg-bg max-[760px]:left-29"
            aria-hidden="true"
          ></span>
          <span
            class="absolute left-39.75 h-7 w-px bg-violet/45 max-[760px]:left-30.25"
            :class="index % 2 === 0 ? 'top-[calc(50%-28px)]' : 'top-1/2'"
            aria-hidden="true"
          ></span>
          <article
            class="absolute left-0 grid w-[min(100%,520px)] grid-cols-[140px_minmax(0,1fr)] items-start gap-4 max-[760px]:w-[min(86vw,440px)] max-[760px]:grid-cols-[108px_minmax(0,1fr)] max-[760px]:gap-[0.85rem]"
            :class="index % 2 === 0 ? 'top-0' : 'bottom-0'"
          >
            <div
              class="grid aspect-square place-items-center overflow-hidden rounded-md border border-violet/20 bg-[radial-gradient(ellipse_at_50%_55%,rgb(109_58_226/18%),transparent_68%),rgb(255_255_255/2%)] text-center text-[0.68rem] text-text-subtle"
            >
              <img
                v-if="item.imageUrl"
                class="h-full w-full object-cover"
                :src="item.imageUrl"
                :alt="`${item.role} at ${item.organization}`"
                loading="lazy"
              />
              <span v-else class="p-2">Image placeholder</span>
            </div>
            <div class="min-w-0">
              <p
                class="mb-[1.1rem] flex justify-between text-[0.7rem] uppercase tracking-widest text-violet"
              >
                {{ item.kind === "work" ? "Work experience" : "Education" }}
                <span class="text-text-subtle">{{
                  String(index + 1).padStart(2, "0")
                }}</span>
              </p>
              <h3
                class="mb-2 max-w-[12em] text-[clamp(1.35rem,2vw,1.8rem)] font-[550] leading-[1.05] tracking-[-0.055em] max-[760px]:text-[clamp(1.25rem,5vw,1.65rem)]"
              >
                {{ item.role }}
              </h3>
              <p class="mb-[0.7rem] text-text-muted">{{ item.organization }}</p>
              <p
                v-if="item.location"
                class="mb-[0.6rem] text-[0.78rem] text-text-subtle"
              >
                {{ item.location }}
              </p>
              <p
                v-if="item.description"
                class="mb-[0.6rem] text-[0.78rem] text-text-subtle"
              >
                {{ item.description }}
              </p>
              <p class="text-[0.7rem] text-text-subtle">{{ item.period }}</p>
            </div>
          </article>
        </li>
      </ol>
    </div>
  </section>
</template>
