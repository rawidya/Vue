<script setup>
import { ref, onMounted } from 'vue'

const age = ref(20)

onMounted(() => {
  age.value = age.value + 1
})
</script>

<script>
export default {
  data() {
    return {
      produk: {
        namaProduk: 'Honkai Pass',
        hargaProduk: 'Rp.180.000',
        gambarProduk: 'https://i.pinimg.com/originals/95/57/1e/95571e41fec43a5abff02d09d6dc03a0.gif',
        linkBeli: 'https://amazon.com//honkaipass',
        stock: 5,
        diskon: true,
        darkmode: false, 
      }
    }
  },
  methods: {
    toggleMode() {
      this.produk.darkmode = !this.produk.darkmode
    }
  }
}
</script>

<template>
  <div :class="['card', produk.darkmode ? 'dark-theme' : 'light-theme']">
    
    <button @click="toggleMode" class="btn-mode">
       {{ produk.darkmode ? ' ☀️Light Mode' : ' 🌙Dark Mode' }}
    </button>

    <h1>{{ produk.namaProduk }}</h1>
    <img v-bind:src="produk.gambarProduk" width="300">
    <p>Harga: {{ produk.hargaProduk }}</p>
    
    <span class="diskon" v-if="produk.diskon">Sedang Diskon</span>
    <span class="tidak-diskon" v-else>Sedang Tidak Diskon</span>

    <p :class="produk.stock > 0 ? 'tersedia' : 'habis'">
      {{ produk.stock > 0 ? 'Stock Tersedia' : 'Stock Habis' }}
    </p>

    <a :href="produk.linkBeli" :style="{
      backgroundColor: produk.stock > 0 ? 'green' : 'red',
      color: 'white',
      padding: '10px',
      display: 'inline-block',
      marginTop: '10px',
      textDecoration: 'none',
      borderRadius: '5px'
    }">Beli Product</a>
  </div>
</template>

<style scoped>
.card {
  width: 300px;
  border: 1px black solid;
  padding: 20px;
  border-radius: 10px;
  transition: all 0.3s ease;
}

.light-theme {
  background-color: #f9f9f9;
  color: #333;
}
.light-theme h1, .light-theme p {
  color: black;
}

.dark-theme {
  background-color: #2c3e50;
  color: white;
  border-color: #444;
}
.dark-theme h1, .dark-theme p {
  color: white;
}

.btn-mode {
  margin-bottom: 15px;
  padding: 5px 10px;
  cursor: pointer;
  border-radius: 5px;
  border: 1px solid #ccc;
}

.tersedia { color: green; font-weight: bold; }
.habis { color: red; font-weight: bold; }

.diskon {
  color: white;
  font-weight: bold;
  background-color: #0c9105;
  padding: 5px;
}
.tidak-diskon {
  color: white;
  font-weight: bold;
  background-color: #910505;
  padding: 5px;
}
.btn-mode {
  background-color: #21262b;
  color: white;
  border: none;
}
</style>