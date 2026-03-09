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
        produk:{
        namaProduk:'honkai pass',
        hargaProduk:'Rp.180.000',
        gambarProduk:'https://i.pinimg.com/originals/95/57/1e/95571e41fec43a5abff02d09d6dc03a0.gif',
        linkBeli:'https://amazon.com//honkaipass honkai pass',
        stock:5,
        }
        
    }
}
}

</script>
<template>
    <div class="card">
        <h1>{{ produk.namaProduk }}</h1>
        <img v-bind:src="produk.gambarProduk" width=300>
    <p>harga:{{ produk.hargaProduk }}</p>
    <p v-bind:class="produk.stock> 0 ? 'tersedia':'habis' ">
        {{produk.stock> 0 ? 'stock Tersedia' : 'stock habis' }}
    </p>
    <a v-bind:href="produk.linkBeli" :style="{
        backgroundColor: produk.stock > 0 ? 'green' : 'red',
        color:'white',
        padding:'10px',
        textDecoration:'none',
    }">Beli Product</a>
    </div>
</template>

<style scoped>
    .card{
        width: 300px;
        border: 1px black solid;
        padding: 13px;
        border-radius:10px;
        background-color: gray ;
        
    }
    h1{
        color:black;
    }
    p{
        color:black;
    }
    .tersedia{
        color: green;
    }

    .habis{
        color:red;
    }
</style>