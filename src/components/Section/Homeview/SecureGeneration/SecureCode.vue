<script setup>
const props = defineProps({
  Card: {
    type: Array,
    required: true,
    default: () => [],
  },
})
</script>
<template>
  <div class="Secure-container">
    <div class="secure-code" v-for="item in props.Card" :key="item.id">
      <div class="icon">
        <span class="material-symbol-outlined">
          {{ item.icon }}
        </span>
      </div>
      <h2 class="title">{{ item.title }}</h2>
      <p class="description">{{ item.description }}</p>
    </div>
  </div>
</template>
<style>
.Secure-container {
  display: flex;
  flex-wrap: wrap;
  gap: 50px;
  justify-content: center;
  align-items: flex-start;
}
.secure-code {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 350px;
  min-height: 250px;
}
.icon {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background-color: #9c8fe03f;
}
.title {
  font-size: 25px;
  margin: 20px 0 10px;
  color: azure;
}
.description {
  font-size: 16px;
  white-space: pre-wrap;
  color: #b6b5b5;
}
</style>
