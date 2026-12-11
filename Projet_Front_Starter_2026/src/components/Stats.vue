<template>
  <button @click="goToHome" >Revenir à la page principale</button>
  <div> Stats</div>
</template>

<script>
export default {
  name: 'Stat',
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