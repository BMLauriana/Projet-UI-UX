<template>
  <main>
    <div   v-if="current_url === 'home'">
      <Home @view-stats="viewStats" @start-game="startGame"/>
    </div>
    <div v-else-if="current_url === 'game'">
      <Game />
    </div>
    <div  v-else-if="current_url === 'results'">
      <Results @go-back="goBack" />
    </div>
    <div v-else-if="current_url === 'stats'">
      <Stats @go-back="goBack"  />
    </div>
  </main>
</template>

<script>
import Home from "./components/Home.vue";
import Game from "./components/Game.vue";
import Results from "./components/Result.vue";
import Stats from "./components/Stats.vue";

export default {
  name: "App",
  components: { Home, Game, Results, Stats },
  data(){
      return {
        current_url: 'home',
      }
  },
  methods: {
    goBack() {
      this.current_url = 'home';
    },
    viewStats() {
      this.current_url = 'stats';
      console.log("viewStats method called, current_url set to 'stats'");
    },
    startGame(){
      this.current_url ="game"
    }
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
