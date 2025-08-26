<template>
  <div>
    <h2>📌 My Todo List</h2>
    <ul>
      <TodoItem v-for="todo in todos" :key="todo.id" :todo="todo" />
    </ul>
  </div>
</template>

<script>
import TodoItem from "./TodoItem.vue"

export default {
  name: "TodoList",
  components: { TodoItem },
  data() {
    return {
      todos: []
    }
  },
  async mounted() {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos?_limit=10")
    this.todos = await response.json()
  }
}
</script>
