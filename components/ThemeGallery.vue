<script setup lang="ts">
/**
 * A card per built-in design preset, with a preview in light and dark mode.
 *
 * The preview images in public/theme-previews/ are copies of the demo's
 * preset previews, updated by hand when a preset's look changes.
 */
import { joinURL } from "ufo";

const THEMES = [
  {
    name: "almanac",
    label: "Almanac",
    summary:
      "A flat, dense page with square corners, underlined links, and one deep blue.",
  },
  {
    name: "beacon",
    label: "Beacon",
    summary:
      "Dark mode first, with compact type, dense rows, and one purple accent.",
  },
  {
    name: "buoy",
    label: "Buoy",
    summary:
      "Warm paper, rounded ink frames, flat offset shadows, and one honey-yellow accent.",
  },
  {
    name: "chart",
    label: "Chart",
    summary: "A technical sheet on a grid-paper ground.",
  },
  {
    name: "drydock",
    label: "Drydock",
    summary: "Each page set as a drawing sheet on a hatched ground.",
  },
  {
    name: "horizon",
    label: "Horizon",
    summary:
      "Near monochrome, with weight and space alone setting the hierarchy.",
  },
  {
    name: "logbook",
    label: "Logbook",
    summary:
      "Serif running text for long reading, sans-serif chrome, and emerald accents.",
  },
  {
    name: "pontoon",
    label: "Pontoon",
    summary:
      "Cards on a light gray canvas, with dark teal code blocks. The default.",
  },
  {
    name: "semaphore",
    label: "Semaphore",
    summary:
      "Modeled on a code editor, with JetBrains Mono, a violet accent, and warm stone tones.",
  },
  {
    name: "sextant",
    label: "Sextant",
    summary:
      "A dense three-column layout with section tabs and one indigo accent.",
  },
  {
    name: "skiff",
    label: "Skiff",
    summary: "Large type, large corner radii, and a centered reading column.",
  },
];

const baseURL = useRuntimeConfig().app.baseURL;
const cards = THEMES.map((t) => ({
  ...t,
  light: joinURL(baseURL, `theme-previews/${t.name}-light.png`),
  dark: joinURL(baseURL, `theme-previews/${t.name}-dark.png`),
}));
</script>

<template>
  <ul class="theme-grid not-prose">
    <li v-for="t in cards" :key="t.name">
      <div class="theme-card">
        <span class="theme-card-image">
          <img
            class="theme-light"
            :src="t.light"
            :alt="`${t.label} theme preview`"
            width="1280"
            height="720"
            loading="lazy"
            decoding="async"
          />
          <img
            class="theme-dark"
            :src="t.dark"
            :alt="`${t.label} theme preview`"
            width="1280"
            height="720"
            loading="lazy"
            decoding="async"
          />
        </span>
        <span class="theme-card-name">{{ t.label }}</span>
        <span class="theme-card-summary">{{ t.summary }}</span>
      </div>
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
  flex-direction: column;
  gap: 0.25rem;
  height: 100%;
  padding: 0.5rem 0.5rem 0.75rem;
  border: 1px solid #e5e5e5;
  border-radius: 0.75rem;
  background-color: #ffffff;
  color: #171717;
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
