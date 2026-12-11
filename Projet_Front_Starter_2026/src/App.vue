<template>
  <main>
    <Home/>
  </main>
</template>

<script>
import Home from "./components/Home.vue";

export default {
  name: 'App',
  components: {Home}
}
</script>

<style>
body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  color: #243447;
}
main {
  max-width: 48rem;
  margin: 2rem auto;
  padding: 0 1rem;
}
</style>
