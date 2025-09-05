<script lang="ts" setup>
import type { TaskFilter } from "../types";

const props = defineProps<{
  type: TaskFilter;
  currentFilter?: TaskFilter;
}>();

const emit = defineEmits<{
  (e: "filter-change", filter: TaskFilter): void;
}>();
</script>
<template>
  <button
    class="secondary"
    :class="{ contrast: props.currentFilter === props.type }"
    @click="emit('filter-change', props.type)"
  >
    {{ props.type }}
  </button>
</template>
<style lang="css" scoped>
button {
  text-transform: capitalize;
}
</style>
