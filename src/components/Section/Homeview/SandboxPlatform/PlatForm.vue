<script setup>
const props = defineProps({
  abilities: {
    type: Array,
    required: true,
    default: () => [],
  },
})
</script>
<template>
  <div class="sandbox-platform">
    <div class="sandbox-item" v-for="item in props.abilities" :key="item.id">
      <h1 class="item-title">{{ item.title }}</h1>
      <p class="item-description">{{ item.description }}</p>
    </div>
  </div>
</template>
<style>
.sandbox-platform {
  font-size: 14px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
}
.sandbox-item {
  padding: 20px 50px;
  width: 600px;
}
.item-title{
  font-weight:500;
}
.item-description {
  font-size: 16px;
  color: rgb(103, 103, 103);
}
</style>
