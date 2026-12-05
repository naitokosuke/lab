<script setup lang="ts" generic="T extends string">
const model = defineModel<T>({ required: true });

const { options, label } = defineProps<{
  options: ReadonlyArray<{ value: T; label: string; disabled?: boolean }>;
  label?: string;
}>();
</script>

<template>
  <label class="nkl-select">
    <span v-if="label !== undefined" class="label">{{ label }}</span>
    <select v-model="model">
      <option v-for="opt in options" :key="opt.value" :value="opt.value" :disabled="opt.disabled">
        {{ opt.label }}
      </option>
    </select>
  </label>
</template>

<style scoped>
.nkl-select {
  display: inline-flex;
  flex-direction: column;
  gap: var(--space-1);
  font-family: var(--mono);
  font-size: var(--text-s);
  min-inline-size: 0;

  .label {
    font-size: var(--text-xs);
    color: var(--text-muted);
  }

  select {
    appearance: none;
    font: inherit;
    color: var(--accent);
    background: var(--accent-bg);
    border: var(--border-width) solid var(--border);
    border-radius: var(--radius-m);
    padding: var(--space-2) var(--space-7) var(--space-2) var(--space-3);
    cursor: pointer;
    background-image:
      linear-gradient(45deg, transparent 50%, currentColor 50%),
      linear-gradient(135deg, currentColor 50%, transparent 50%);
    background-position:
      calc(100% - var(--space-4)) center,
      calc(100% - var(--space-3)) center;
    background-size:
      var(--chevron-size) var(--chevron-size),
      var(--chevron-size) var(--chevron-size);
    background-repeat: no-repeat;
    transition: border-color var(--duration-s);

    &:hover {
      border-color: var(--accent-border);
    }

    &:focus-visible {
      outline: var(--focus-ring-width) solid var(--accent);
      outline-offset: var(--focus-ring-offset);
    }
  }
}
</style>
