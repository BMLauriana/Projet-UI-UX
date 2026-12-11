<template>
  <div>
    <h1>Trouver le mot</h1>
    <p>
      étudiant 1:  BOUKARI Touré Axel <br>
      étudiant 2: BE MANANTSOA Lauriana <br>
      étudiant 3: RABARISON Tiana Mélanie
    </p>
    <button @click="demarer"> Démarrer une partie</button>
    <button> Consulter les précédentes parties</button>
  </div>

</template>
<script>
export default {
  methods : {
    demarer(){
      this.$emit('start-game')
    }
  }
}

</script>

<style scoped>

</style>