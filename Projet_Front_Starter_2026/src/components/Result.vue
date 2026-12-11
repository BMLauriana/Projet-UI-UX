<template>
<div>
  <button @click="goToHome">Revenir à la page principale</button>
  <h1>Result</h1>
</div>
</template>

<script>
export  default {
  name: 'Result',
  data(){
    return {
    }
  },
  methods:{
    goToHome : function(){
      this.$emit('go-back')
    }
  }
}
</script>
<style scoped>

</style>