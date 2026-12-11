<template>
  <main>
    <div v-if="current_url === 'home'">
      <Home />
    </div>
    <div v-if="current_url === 'game'">
      <Game />
    </div>
    <div @go-back="goBack" v-if="current_url === 'results'">
      <Results />
    </div>
    <div @go-back="goBack" v-if="current_url === 'stats'">
      <Stats />
    </div>
    <div v-else>
      <Home />
    </div>
  </main>
</template>

<script>
import axios from "axios";

import Home from "./components/Home.vue";
import Game from "./components/Game.vue";
import Results from "./components/Results.vue";
import Stats from "./components/Stats.vue";

export default {
  name: "App",
  components: { Home, Game, Results, Stats },
  data: {
    current_url: "home",
  },
  methods: {
    goBack() {
      this.current_url = "home";
    },
  },
};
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
