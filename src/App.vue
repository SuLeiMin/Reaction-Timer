<template>
  <div>
    <h1>
      Reaction Timer
    </h1>
    <button @click="start" :disabled="isPlaying">play</button> 
    <DisplayBlock v-if="isPlaying" :delay="delay" @end="endGame" />
    <p>Reaction time : {{ score }} ms</p>
  </div>
  
</template>

<script>
import DisplayBlock from './components/DisplayBlock.vue';

export default {
  name: 'App',
  components: {
    DisplayBlock
  },
  
  data(){
    return{
      isPlaying:false,
      delay:null,
      score: null
    }
  },
  methods:{
    start(){
      this.delay = 2000 + Math.random() * 5000
      this.isPlaying = true
    },
    endGame(reactionTime){
      this.score = reactionTime
      this.isPlaying = false
    }
    
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #444;
  margin-top: 60px;
}
</style>
