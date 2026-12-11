<template>
<div>
  <h1> GAME</h1>
  <div>
  <input type="text">
    <button>Valider</button>
  </div>
</div>
</template>

<script>
import { words } from '../words.js'
export default {
  data(){
    return{
      secretWord: words[Math.floor(Math.random() * words.length)]
    }
  }
}

</script>

<style scoped>

</style>