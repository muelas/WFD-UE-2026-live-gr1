<script setup lang="ts">

import {ref} from "vue";

// 1) nav als array von strings
const nav = ref(["Home", "About", "Contact", "Neu"]);
// 2) nav als array von objekten
const links = ref([
  {text: "Home", link: "index.html"},
  {text: "About", link: "about.html"},
  {text: "Contact", link: "contact.html"},
]);
</script>

<template>
  <h2>Data Bindings</h2>
  <nav>
    <h3>Nav mit strings</h3>
    <ul>
      <li v-for="item in nav">
        {{ item }}
      </li>
    </ul>
    <h3>Nav mit objects</h3>
    <ul>
      <li v-for="item in links">
        <a v-bind:href="item.link">
          {{ item.text }}
        </a>
      </li>
    </ul>
  </nav>
</template>

<style scoped>

</style>