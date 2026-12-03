<script setup lang="ts">
import Menu from "@/components/Menu.vue";
import Props from "@/components/Props.vue";
</script>

<template>
  <Menu></Menu>
  <h2>Props</h2>
  <Props :num="1" txt="Prop Komponente A"></Props>
  <Props :num="2" txt="Prop Komponente B"></Props>
  <Props :num="3" txt="Prop Komponente C" note="Achtung!"></Props>
</template>

<style scoped></style>
