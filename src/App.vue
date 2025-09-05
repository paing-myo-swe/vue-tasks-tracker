<script setup lang="ts">
import { computed, ref } from "vue";
import TaskForm from "./components/TaskForm.vue";
import { Task, type TaskFilter } from "./types";
import TaskList from "./components/TaskList.vue";
import FilterButton from "./components/FilterButton.vue";

const tasks = ref<Task[]>([]);

const handleTaskAdded = (task: string) => {
  tasks.value.push({
    id: crypto.randomUUID(),
    title: task,
    done: false,
  });
};

const handleToggleTask = (id: string) => {
  const task = tasks.value.find((t) => t.id === id);
  if (task) {
    task.done = !task.done;
  }
};

const totalDoneTasks = computed(() => {
  return tasks.value.reduce((acc, task) => (task.done ? acc + 1 : acc), 0);
});

const handleTaskDeleted = (id: string) => {
  tasks.value = tasks.value.filter((t) => t.id !== id);
};

const selectedFilter = ref<TaskFilter>("all");
const filteredTasks = computed(() => {
  switch (selectedFilter.value) {
    case "all":
      return tasks.value;
    case "todo":
      return tasks.value.filter((t) => !t.done);
    case "done":
      return tasks.value.filter((t) => t.done);
    default:
      return tasks.value;
  }
});

const handleFilterChange = (filter: TaskFilter) => {
  selectedFilter.value = filter;
};
</script>

<template>
  <main>
    <TaskForm @add-task="handleTaskAdded" />
    <h3 v-if="!tasks.length">Add a task to get started.</h3>
    <h3 v-else>{{ totalDoneTasks }}/ {{ tasks.length }} tasks completed</h3>
    <div class="button-container">
      <FilterButton
        :type="'all'"
        @filter-change="handleFilterChange"
        :currentFilter="selectedFilter"
      />
      <FilterButton
        :type="'todo'"
        @filter-change="handleFilterChange"
        :currentFilter="selectedFilter"
      />
      <FilterButton
        :type="'done'"
        @filter-change="handleFilterChange"
        :currentFilter="selectedFilter"
      />
    </div>
    <TaskList
      :tasks="filteredTasks"
      @toggle-task="handleToggleTask"
      @delete-task="handleTaskDeleted"
    />
  </main>
</template>

<style scoped>
main {
  min-width: 800px;
  margin: 1rem auto;
  padding: 1rem;
}

.button-container {
  display: flex;
  justify-content: flex-end;
  gap: 0.5rem;
}
</style>
