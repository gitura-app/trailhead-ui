<script setup lang="ts">
defineProps<{ disabled?: boolean }>()
</script>

<template>
  <button class="btn" :disabled="disabled"><slot /></button>
</template>

<style scoped>
.btn {
  padding: 0.5rem 1rem;
  border-radius: var(--radius);
  background: var(--accent);
  color: white;
}
</style>
