<template>
  <div>
    <h1>Trouver le mot</h1>
    <p>
      étudiant 1:  BOUKARI Touré Axel <br>
      étudiant 2: BE MANANTSOA Lauriana <br>
      étudiant 3: RABARISON Tiana Mélanie
    </p>
    <button @click="demarer"> Démarrer une partie</button>
    <button @click="showStats"> Consulter les précédentes parties</button>
  </div>

</template>
<script >
export  default {
  name: 'Home',
  methods: {
    showStats: function() {
      this.$emit('view-stats');
      console.log("showStats method called, event emitted");
    },
    demarer(){
      this.$emit('start-game')
    }
  }
}
</script>

<style scoped>

</style>