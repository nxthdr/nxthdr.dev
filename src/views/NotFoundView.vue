<template>
  <div class="page-root">
    <AppHeader />
    <main class="main-content">
      <section class="not-found">
        <h1 class="page-title">Page not found</h1>
        <p class="page-subtitle">
          Nothing lives at <code>{{ route.fullPath }}</code>. The link may be outdated, or the page may have moved.
        </p>
        <div class="not-found-actions">
          <RouterLink to="/" class="btn btn-primary">Back to home</RouterLink>
          <a href="https://docs.nxthdr.dev/docs" target="_blank" rel="noopener" class="btn btn-secondary">Documentation ↗</a>
        </div>
      </section>
    </main>
    <AppFooter />
  </div>
</template>

<script setup lang="ts">
import { RouterLink, useRoute } from 'vue-router';
import AppHeader from '@/components/AppHeader.vue';
import AppFooter from '@/components/AppFooter.vue';

const route = useRoute();
</script>

<style scoped>
.not-found {
  width: 100%;
  max-width: calc(var(--container-width) - 48px);
  margin: 0 auto;
  padding: 7rem 0 8rem;
}

.page-subtitle code {
  overflow-wrap: anywhere;
}

.not-found-actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}
</style>
