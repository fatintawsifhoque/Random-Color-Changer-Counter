<template>
  <section class="h-screen w-screen flex  justify-center items-center" :style="{ backgroundColor: color }" >
    <div class=" h-45 w-xs bg-white border border-black rounded-2xl flex flex-col justify-center items-center">
      <p class="text-xl font-bold">Color code - {{ color }} </p>
      <br>
      <p class="text-xl font-bold">Count - {{ count }} </p>

      <div class=" mt-5 w-2/3 flex justify-between">
        <button class="border border-amber-600 p-2 rounded-xl cursor-pointer" @click="generate()">Generate</button>
        <button class="border border-amber-600 p-2 rounded-xl cursor-pointer" @click="reset()">Reset</button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const color = ref('rgb(255, 224, 130)')
const count = ref(0)
const generate = () => {
  let first = Math.floor(Math.random() * 256)
  let second = Math.floor(Math.random() * 256)
  let third = Math.floor(Math.random() * 256)
  color.value =`rgb(${first}, ${second}, ${third})`
  count.value++
}
const reset = () => {
  color.value = 'rgb(255, 224, 130)'
  count.value = 0
}
</script>

<style scoped>
</style>