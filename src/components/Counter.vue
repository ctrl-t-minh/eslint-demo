<script setup lang="ts">
import { ref } from "vue";

const title = ref("Mein Zähler");
const count = ref(0);
const items = ref(["Apfel", "Banane", "Kirsche"]);

// (1) Ungenutzte Variable — wird von no-unused-vars erkannt
const name = "Counter Demo";

function increment() {
  count.value++;
  // Loose equality — wird von eqeqeq erkannt
  if (count.value == 10) {
    alert("Zehn erreicht!");
  }
}

// (2) Floating Promise — wird von @typescript-eslint/no-floating-promises erkannt
async function loadData() {
  fetch("/api/data");
}
</script>

<template>
  <div class="counter">
    <h1>{{ title }}</h1>
    <p>Anzahl: {{ count }}</p>

    <button @click="increment">+1</button>
    <button @click="loadData">Daten laden</button>

    <ul>
      <!-- (3) Fehlendes :key — wird von vue/require-v-for-key erkannt -->
      <li v-for="item in items">{{ item }}</li>
    </ul>
  </div>
</template>

<style scoped>
.counter {
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
}
button {
  margin-right: 0.5rem;
}
</style>
