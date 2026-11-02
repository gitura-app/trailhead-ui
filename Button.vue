<script setup lang="ts">
defineProps<{ disabled?: boolean; variant?: 'solid' | 'ghost' }>()
</script>

<template>
  <button class="btn" :data-variant="variant ?? 'solid'" :disabled="disabled"><slot /></button>
</template>

<style scoped>
.btn {
  padding: 0.5rem 1rem;
  border-radius: var(--radius);
  background: var(--accent);
  color: white;
}
.btn[data-variant='ghost'] {
  background: transparent;
  color: var(--accent);
}
</style>
