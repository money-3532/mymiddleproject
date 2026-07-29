<script setup>
import TopHeader from './components/Header/TopHeader.vue'
</script>

<template>
  <TopHeader></TopHeader>
  <router-view />
</template>
<style scoped>
:global(body) {
  margin: 0;
  padding: 0;
}
</style>
