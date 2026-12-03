<script setup lang="ts">
import {ref} from "vue";

const isDisabled = ref(false);

function handler(event: Event) {
  console.log("Event Handler!");
  isDisabled.value = true;
}
</script>

<template>
  <h2>Events</h2>
  <button :disabled="isDisabled" v-on:click="isDisabled=!isDisabled">Click me</button>
  <button :disabled="isDisabled" @click="handler">CLick me!!!</button>
</template>

<style scoped>

</style>