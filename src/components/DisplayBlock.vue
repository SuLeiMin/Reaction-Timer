<template>
  <div class="block" v-if="showBlock" @click="stopTimer">
    click me 
  </div>
</template>

<script>
export default {
    props:['delay']
    ,
    data(){
      return{
        showBlock : false,
        timer :null,
        reactionTime: 0
      }
    },
    mounted(){
      console.log('component mounted')
      setTimeout(() => {
        this.showBlock = true 
        console.log(this.delay)
      },this.delay)
    },
    methods:{
        startTimer(){
            this.timer = setInterval(()=>{
                this.reactionTime += 10
            },10)
        },
        stopTimer(){
            clearInterval(this.timer)
            this.$emit('end',this.reactionTime)
        }
    }
}
</script>

<style>
    .block{
        width:200px;
        border-radius: 20px;
        background: green;
        color: white;
        text-align: center;
        padding: 100px 0;
        margin: 40px auto;
    }
</style>