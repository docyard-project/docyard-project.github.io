<script setup lang="ts">
/**
 * The page of one design preset: its sample site in a frame, the line that
 * selects it, and links to the other presets.
 *
 * The preset is the last segment of the page's path, and the presets are the
 * pages of the themes section, which ThemeGallery lists the same way. The
 * sample is a static site of its own, built per preset into
 * themes/<name>/specimen/ by the Pages workflow, so it is loaded as a plain
 * document, never through the site's router.
 */
import { joinURL } from "ufo";

const route = useRoute();
const colorMode = useColorMode();
const baseURL = useRuntimeConfig().app.baseURL;

const name = computed(() => route.path.replace(/\/$/, "").split("/").pop()!);

const { data: presets } = await useAsyncData("theme-presets", () =>
  queryCollection("content")
    .where("path", "LIKE", "/themes/%")
    .select("path", "title", "description")
    .order("path", "ASC")
    .all(),
);

const index = computed(
  () => presets.value?.findIndex((p) => p.path === route.path) ?? -1,
);
const previous = computed(() =>
  index.value > 0 ? presets.value![index.value - 1] : undefined,
);
const next = computed(() =>
  presets.value && index.value >= 0 && index.value < presets.value.length - 1
    ? presets.value[index.value + 1]
    : undefined,
);

// The sample opens on the page that holds every element.
const sample = computed(() =>
  joinURL(baseURL, "themes", name.value, "specimen", "guide", "elements"),
);
const selection = computed(() => `design = "${name.value}"`);
const command = computed(() => `docyard design preview ${name.value}`);

// The sample shares the site's origin and so its stored color mode, which it
// reads when it loads; a change made here afterwards is passed on.
const frame = ref<HTMLIFrameElement>();
function matchColorMode() {
  const root = frame.value?.contentDocument?.documentElement;
  if (!root) return;
  const dark = colorMode.value === "dark";
  root.classList.toggle("dark", dark);
  root.classList.toggle("light", !dark);
  root.style.colorScheme = dark ? "dark" : "light";
}
watch(() => colorMode.value, matchColorMode);
</script>

<template>
  <div class="theme-preset not-prose">
    <div class="theme-preset-bar">
      <code class="theme-preset-code">{{ selection }}</code>
      <span class="theme-preset-actions">
        <UButton
          :to="sample"
          external
          target="_blank"
          size="sm"
          color="neutral"
          variant="outline"
          trailing-icon="i-lucide-external-link"
          label="Open the sample"
        />
      </span>
    </div>

    <nav class="theme-preset-switcher" aria-label="Design presets">
      <UButton
        v-for="p in presets"
        :key="p.path"
        :to="p.path"
        size="xs"
        :color="p.path === route.path ? 'primary' : 'neutral'"
        :variant="p.path === route.path ? 'soft' : 'ghost'"
        :aria-current="p.path === route.path ? 'page' : undefined"
        :label="p.title"
      />
    </nav>

    <iframe
      ref="frame"
      class="theme-preset-frame"
      :src="sample"
      :title="`A sample site in the ${name} preset`"
      @load="matchColorMode"
    />

    <p class="theme-preset-local">
      Every page type, on your own machine:
      <code class="theme-preset-code">{{ command }}</code>
    </p>

    <nav class="theme-preset-surround" aria-label="Neighboring presets">
      <UButton
        v-if="previous"
        :to="previous.path"
        color="neutral"
        variant="ghost"
        icon="i-lucide-arrow-left"
        :label="previous.title"
      />
      <span v-else />
      <UButton
        v-if="next"
        :to="next.path"
        color="neutral"
        variant="ghost"
        trailing-icon="i-lucide-arrow-right"
        :label="next.title"
      />
    </nav>
  </div>
</template>

<style scoped>
.theme-preset {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin: 1.5rem 0;
}
.theme-preset-bar,
.theme-preset-surround {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
}
.theme-preset-switcher {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem;
}
.theme-preset-code {
  padding: 0.25rem 0.5rem;
  border: 1px solid var(--ui-border);
  border-radius: 0.375rem;
  background-color: var(--ui-bg-muted);
  font-family: var(--font-mono, ui-monospace, monospace);
  font-size: 0.875rem;
}
.theme-preset-frame {
  display: block;
  width: 100%;
  height: max(36rem, calc(100vh - var(--ui-header-height, 4rem) - 6rem));
  border: 1px solid var(--ui-border-accented);
  border-radius: 0.5rem;
  background-color: var(--ui-bg);
}
.theme-preset-local {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  margin: 0;
  color: var(--ui-text-muted);
  font-size: 0.875rem;
}
</style>

