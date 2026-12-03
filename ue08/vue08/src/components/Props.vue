<script setup lang="ts">
interface MyProps {
  num: number,
  txt: string,
  note?: string,
}

defineProps<MyProps>();
</script>

<template>
  <p>{{ $props.num }} - {{ $props.txt }}</p>
  <p v-if="$props.note!==undefined"> ({{ $props.note }} </p>
</template>

<style scoped>

</style>