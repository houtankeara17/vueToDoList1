<template>
  <li class="todo-item">
    <input type="checkbox" v-model="todo.completed" />
    <span :class="{ done: todo.completed }">{{ todo.title }}</span>
  </li>
</template>

<script>
export default {
  name: "TodoItem",
  props: {
    todo: Object
  }
}
</script>

<style scoped>
.todo-item {
  margin: 8px 0;
  list-style: none;
}
.done {
  text-decoration: line-through;
  color: gray;
}
</style>
