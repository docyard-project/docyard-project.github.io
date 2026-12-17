<script setup lang="ts">
/**
 * A card per built-in design preset, with a preview in light and dark mode,
 * linking to the preset's page.
 *
 * The presets are the pages of the themes section: each page's title and
 * description name and describe its preset, and its path ends in the
 * preset's name. The preview images in public/theme-previews/ are copies of
 * the demo's preset previews, updated by hand when a preset's look changes.
 */
import { joinURL } from "ufo";

const baseURL = useRuntimeConfig().app.baseURL;

const { data: presets } = await useAsyncData("theme-presets", () =>
  queryCollection("content")
    .where("path", "LIKE", "/themes/%")
    .select("path", "title", "description")
    .order("path", "ASC")
    .all(),
);

const cards = computed(() =>
  (presets.value ?? []).map((p) => {
    const name = p.path.split("/").pop()!;
    return {
      ...p,
      light: joinURL(baseURL, `theme-previews/${name}-light.png`),
      dark: joinURL(baseURL, `theme-previews/${name}-dark.png`),
    };
  }),
);
</script>

<template>
  <ul class="theme-grid not-prose">
    <li v-for="t in cards" :key="t.path">
      <NuxtLink :to="t.path" class="theme-card">
        <span class="theme-card-image">
          <img
            class="theme-light"
            :src="t.light"
            :alt="`${t.title} theme preview`"
            width="1280"
            height="720"
            loading="lazy"
            decoding="async"
          />
          <img
            class="theme-dark"
            :src="t.dark"
            :alt="`${t.title} theme preview`"
            width="1280"
            height="720"
            loading="lazy"
            decoding="async"
          />
        </span>
        <span class="theme-card-name">{{ t.title }}</span>
        <span class="theme-card-summary">{{ t.description }}</span>
      </NuxtLink>
    </li>
  </ul>
</template>

<style scoped>
.theme-grid {
  display: grid;
  grid-template-columns: repeat(1, minmax(0, 1fr));
  gap: 1.25rem;
  margin: 1.5rem 0;
  padding: 0;
  list-style: none;
}
@media (min-width: 640px) {
  .theme-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
@media (min-width: 1280px) {
  .theme-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
.theme-card {
  display: flex;
  text-decoration: none;
  transition: border-color 0.15s;
  flex-direction: column;
  gap: 0.25rem;
  height: 100%;
  padding: 0.5rem 0.5rem 0.75rem;
  border: 1px solid #e5e5e5;
  border-radius: 0.75rem;
  background-color: #ffffff;
  color: #171717;
}
.theme-card:hover,
.theme-card:focus-visible {
  border-color: #a3a3a3;
}
.theme-card-image {
  display: block;
  margin-bottom: 0.5rem;
  overflow: hidden;
  border: 1px solid #d4d4d4;
  border-radius: 0.5rem;
  aspect-ratio: 16 / 9;
}
.theme-card-image img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.theme-dark {
  display: none !important;
}
.dark .theme-light {
  display: none !important;
}
.dark .theme-dark {
  display: block !important;
}
.theme-card-name {
  padding: 0 0.25rem;
  font-weight: 600;
}
.theme-card-summary {
  padding: 0 0.25rem;
  font-size: 0.875rem;
  color: #525252;
}
/* Neutral grays in both modes, so the cards don't take on the site's preset colors. */
.dark .theme-card {
  border-color: #262626;
  background-color: #0a0a0a;
  color: #f5f5f5;
}
.dark .theme-card-image {
  border-color: #404040;
}
.dark .theme-card-summary {
  color: #a3a3a3;
}
</style>
