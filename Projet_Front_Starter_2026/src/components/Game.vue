<template>
<div>
  <h1> GAME</h1>
  <div>
  <input type="text" v-model="testword" maxlength="5">
    <button @click="valider">Valider</button>
  </div>
</div>
</template>

<script>
import { words } from '../words.js'
export default {
  data(){
    return{
      secretWord: words[Math.floor(Math.random() * words.length)],
      testword: '',
      validatedword:'',
    }
  },
  methods:{
    valider: function (){
      if(this.testword.length===5 &&){
        function supprimerAccents(str) {
          return str.normalize("NFD").replace(/[\u0300-\u036f]/g, "");
        }
        this.validatedword = this.testword.toLowerCase();
        console.log(this.validatedword)
        this.testword=''
      }
    }
  }

}

</script>

<style scoped>

</style>