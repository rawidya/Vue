<script setup>
import { ref, onMounted } from 'vue'
import HelloWorld from './components/HelloWorld.vue'

const name = 'Param'
const age = ref(20)
const hello = '<h1>Hello World</h1>' 
const classHello = 'hello'
const id = "hello";

onMounted(() => {
  age.value = age.value + 1
})
</script>
<script>
export default{
    data(){
    return{
        namaProduk:'honkai pass',
        hargaProduk:'Rp.180.000',
        linkBeli:'https://amazon.com//honkaipass honkai pass',
        gambarProduk:'https://i.pinimg.com/originals/95/57/1e/95571e41fec43a5abff02d09d6dc03a0.gif',
    }
}
}

</script>
<template>
    <h1>{{ namaProduk }}</h1>
    <p>harga:{{ hargaProduk }}</p>
    <a v-bind:href="linkBeli">Beli Product</a>
    <img v-bind:src="gambarProduk" width=300>
</template>

<style>
</style>