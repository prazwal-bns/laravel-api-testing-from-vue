<script setup>
import HelloWorld from './components/HelloWorld.vue'
import {onMounted, ref} from 'vue';

  const prompts = ref([])

  onMounted(() => {
    fetch('http://127.0.0.1:8000/api/v1/prompt-generations', {
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
        'Authorization': 'Bearer 7|IG3DnXbIGDUptZDmTrI2LQ0479JZW0dAI1wrH5v9341d9dd9',
      }
    })
    .then(response => response.json())
    .then(result => {
        debugger;
        prompts.value = results.data
    })
  })

</script>

<template>
  <div>
    <a href="https://vite.dev" target="_blank">
      <img src="/vite.svg" class="logo" alt="Vite logo" />
    </a>
    <a href="https://vuejs.org/" target="_blank">
      <img src="./assets/vue.svg" class="logo vue" alt="Vue logo" />
    </a>
  </div>
  <HelloWorld msg="Vite + Vue" />
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
