<script setup lang="ts">
import type { Task } from "../types";

const props = defineProps<{
  tasks: Task[];
}>();

const emit = defineEmits<{
  (e: "toggle-task", id: string): void;
  (e: "delete-task", id: string): void;
}>();
</script>
<template>
  <TransitionGroup name="list" tag="div">
    <article v-for="task in props.tasks" :key="task.id" class="task">
      <label>
        <input
          type="checkbox"
          :checked="task.done"
          @input="emit('toggle-task', task.id)"
        />
        <span :class="{ done: task.done }">{{ task.title }}</span>
      </label>
      <button class="outline" @click="emit('delete-task', task.id)">
        Delete
      </button>
    </article>
  </TransitionGroup>
</template>

<style lang="css" scoped>
.task {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.done {
  text-decoration: line-through;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(100px);
}
</style>
