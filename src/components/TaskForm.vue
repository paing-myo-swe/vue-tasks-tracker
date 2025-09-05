<script setup lang="ts">
import { ref } from "vue";

const newTask = ref("");
const error = ref("");
const emit = defineEmits<{
  addTask: [newTask: string];
}>();
const addNewTask = () => {
  if (newTask.value.trim() === "") {
    error.value = "Task cannot be empty";
    return;
  }
  emit("addTask", newTask.value);
  newTask.value = "";
  error.value = "";
};
</script>
<template>
  <form @submit.prevent="addNewTask">
    <label for="new-task">New Task</label>
    <input
      id="new-task"
      type="text"
      v-model="newTask"
      placeholder="Enter task"
      :aria-invalid="!!error || undefined"
      @input="error = ''"
    />
    <small id="invalid-helper" v-if="error"> {{ error }} </small>
    <div class="button-container">
      <button>Add Task</button>
    </div>
  </form>
</template>

<style scoped>
form {
  margin: 1rem 0;
}
</style>
