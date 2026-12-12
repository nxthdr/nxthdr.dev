<template>
  <nav class="docs-nav" aria-label="Documentation">
    <div class="docs-nav-pages">
      <RouterLink to="/docs/measurements" class="docs-nav-page">Measurements</RouterLink>
      <RouterLink to="/docs/datasets" class="docs-nav-page">Datasets</RouterLink>
    </div>
    <ul v-if="sections.length" class="docs-nav-toc" aria-label="On this page">
      <li v-for="section in sections" :key="section.id">
        <a :href="`#${section.id}`">{{ section.label }}</a>
      </li>
    </ul>
  </nav>
</template>

<script setup lang="ts">
import { RouterLink } from 'vue-router';

withDefaults(defineProps<{ sections?: { id: string; label: string }[] }>(), {
  sections: () => [],
});
</script>

<style scoped>
.docs-nav {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin: 0 0 3rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--color-border);
}

.docs-nav-pages {
  display: inline-flex;
  align-self: flex-start;
  padding: 4px;
  gap: 4px;
  border: 1px solid var(--color-border);
  border-radius: 999px;
  background: var(--color-surface);
}

.docs-nav-page {
  display: inline-flex;
  align-items: center;
  min-height: 36px;
  padding: 0 1rem;
  border-radius: 999px;
  color: var(--color-text-secondary);
  font-size: 0.9375rem;
  font-weight: 500;
  text-decoration: none;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.docs-nav-page:hover {
  color: var(--color-heading);
}

.docs-nav-page.router-link-exact-active {
  background: var(--color-heading);
  color: var(--color-bg);
}

.docs-nav-toc {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem 1.5rem;
  font-size: 0.9375rem;
}

.docs-nav-toc a {
  display: inline-flex;
  align-items: center;
  min-height: 32px;
  color: var(--color-text-secondary);
  font-weight: 400;
  text-decoration: none;
}

.docs-nav-toc a:hover {
  color: var(--color-accent-ink);
}
</style>
