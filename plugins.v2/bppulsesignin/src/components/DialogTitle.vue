<script setup>
defineProps({ disabled: Boolean })
const emit = defineEmits(['close'])
</script>

<template>
  <VCardTitle class="bp-dialog-title">
    <span><slot /></span>
    <VBtn icon="mdi-close" variant="text" size="small" aria-label="关闭" title="关闭"
      :disabled="disabled" @click="emit('close')" />
  </VCardTitle>
</template>

<style scoped>
.bp-dialog-title { display: flex; align-items: center; justify-content: space-between; gap: 8px; flex-shrink: 0; }
.bp-dialog-title span { min-width: 0; overflow: hidden; text-overflow: ellipsis; }
</style>
