<script setup lang="ts">
/**
 * Dock items that belong together and come and go together: closed, the group folds to
 * nothing, divider and all, and the dock shrinks around it; opened, it unfolds and the dock
 * grows. Folded items are inert. The icons inside may still grow upward out of the glass.
 */
const { open } = defineProps<{ open: boolean }>();
defineSlots<{ default(): unknown }>();
</script>

<template>
  <div :data-closed="open ? undefined : ''" :inert="!open">
    <div><slot></slot></div>
  </div>
</template>

<style scoped>
/* the column animates from nothing to its content's width (0fr to 1fr) */
div:has(> div) {
  display: grid;
  grid-template-columns: 1fr;
  align-self: stretch;
  opacity: 1;
  transition:
    grid-template-columns var(--dock-duration-morph) var(--dock-ease-morph),
    opacity var(--dock-duration-swap) var(--dock-ease-swap);

  &[data-closed] {
    grid-template-columns: 0fr;
    opacity: 0;
  }

  > div {
    display: flex;
    align-items: center;
    min-width: 0;
    /* cut at the sides while folding; open above, for an icon that grows */
    overflow-x: clip;
    overflow-y: visible;

    /* the divider that leads the group, folding with it */
    &::before {
      content: "";
      flex-shrink: 0;
      width: var(--border-width);
      height: var(--dock-divider-length);
      margin-inline: var(--dock-divider-margin);
      background: var(--dock-line);
    }
  }
}
</style>
