<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
const props = defineProps({
  max: {
    type: Number,
    required: true,
  },
  type: {
    type: String,
    required: true,
  },
  speed1: {
    type: Number,
    required: true,
  },
  speed2: {
    type: Number,
    required: true,
  },
  unit: {
    type: String,
    required: true,
  },
})
const count = ref(0)
let animated = false
const box = ref(null)
const showNumber = computed(() => {
  return Number(count.value).toLocaleString()
})
function start() {
  let current = 0
  const max = props.max
  let timer = setInterval(() => {
    current += props.speed1
    count.value = current
    if (current >= max) {
      count.value = max
      clearInterval(timer)
    }
  }, props.speed2)
}
function check() {
  if (animated) return
  let top = box.value.getBoundingClientRect().top
  let winH = window.innerHeight
  if (top < winH) {
    animated = true
    start()
  }
}
onMounted(() => {
  window.addEventListener('scroll', check)
  check()
})
onUnmounted(() => {
  window.removeEventListener('scroll', check)
})
</script>
<template>
  <div class="digital-autoincreter" ref="box">
    <p class="number-container">
      {{ showNumber }}<span>{{ props.unit }}</span>
    </p>
    <p class="types">{{ props.type }}</p>
  </div>
</template>
<style scoped>
.digital-autoincreter {
  height: 150px;
  width: 300px;
  padding: 20px;
  margin: 20px;
  background-color: rgb(19, 19, 19);
  color: azure;
  border-top: 4px solid rgb(45, 45, 45);
}
.number-container {
  font-size: 50px;
  width: 100%;
  margin-top: 0;
}
.types {
  font-size: 20px;
  margin-top: -50px;
}
</style>
