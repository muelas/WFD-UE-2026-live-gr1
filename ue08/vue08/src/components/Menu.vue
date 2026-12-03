<script setup lang="ts">
import {ref} from "vue";

// nav als array von objekten
const links = ref([
  {text: "Home", link: "index.html", title: "Home Page", content: "This is the content of the Home Page"},
  {text: "About", link: "about.html", title: "About Page", content: "This is the content of the About Page"},
  {text: "Contact", link: "contact.html", title: "Contact Page", content: "This is the content of the Contact Page"},
]);
</script>

<template>
  <h2>Menü</h2>
  <nav>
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