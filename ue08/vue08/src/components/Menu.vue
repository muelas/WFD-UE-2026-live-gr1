<script setup lang="ts">
import {computed, ref} from "vue";

const activePage = ref(0);

// nav als array von objekten
const links = ref([
  {text: "Home", link: "index.html", title: "Home Page", content: "This is the content of the Home Page"},
  {text: "About", link: "about.html", title: "About Page", content: "This is the content of the About Page"},
  {text: "Contact", link: "contact.html", title: "Contact Page", content: "This is the content of the Contact Page"},
]);

function setActivePage(i: number) {
  activePage.value = i;
  console.log("Active page changed: " + activePage.value);
}

const activeTitle = computed(() => {
  return links.value[activePage.value].title;
});

const activeContent = computed(() => {
  return links.value[activePage.value].content;
})


const darkTheme = ref(false);

const themeClasses = computed(() => {
  return {
    light: !darkTheme.value,
    'bg-light': darkTheme.value === false,
    dark: darkTheme.value === true,
    'bg-dark': darkTheme.value,
  };
});
</script>

<template>
  <h2>Menü</h2>
  <nav>
    <ul>
      <li v-for="(item,index) in links" :class="{ active: activePage === index }">
        <a
            @click.prevent="setActivePage(index)"
            v-bind:href="item.link">
          {{ item.text }}
        </a>
      </li>
    </ul>
    <button @click.right="darkTheme=!darkTheme">Toggle Dark (Right Click!)</button>
  </nav>

  <main :class="themeClasses">
    <h3> {{ activeTitle }} </h3>
    <p> {{ activeContent }}</p>
  </main>
</template>

<style scoped>
.active {
  background-color: deeppink;
}

.light {
  color: black;
}

.bg-light {
  background-color: white;
}

.dark {
  color: floralwhite;
}

.bg-dark {
  background-color: black;
}
</style>