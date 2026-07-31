<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
const props = defineProps({
  userInfo: { type: Array, required: true },
  speed: {
    type: Number,
    default: 1.5,
  },
})
const containerRef = ref(null)
let scrollInterval = null
let isScrolling = ref(true)
const SCROLL_STEP = 1.5
let oneSetWidth = 0
const updateOneSetWidth = () => {
  if (!containerRef.value) return
  const cards = containerRef.value.querySelectorAll('.MyCard')
  const totalCards = props.userInfo.length
  if (cards.length >= totalCards) {
    const firstCard = cards[0]
    const gap =
      parseFloat(getComputedStyle(containerRef.value.querySelector('.scroll-track')).gap) || 20
    oneSetWidth = (firstCard.offsetWidth + gap) * totalCards
  }
}
const startScroll = () => {
  if (scrollInterval) return
  scrollInterval = setInterval(() => {
    if (!containerRef.value || !isScrolling.value) return
    const container = containerRef.value
    container.scrollLeft += SCROLL_STEP

    if (container.scrollLeft >= oneSetWidth) {
      container.scrollLeft -= oneSetWidth
    }
  }, props.speed)
}
const pauseScroll = () => {
  isScrolling.value = false
}
const resumeScroll = () => {
  isScrolling.value = true
}
onMounted(() => {
  updateOneSetWidth()
  window.addEventListener('resize', updateOneSetWidth)
  startScroll()
})
onUnmounted(() => {
  if (scrollInterval) clearInterval(scrollInterval)
  window.removeEventListener('resize', updateOneSetWidth)
})
</script>

<template>
  <div
    class="scroll-container"
    ref="containerRef"
    @mousedown="pauseScroll"
    @mouseup="resumeScroll"
    @mouseleave="resumeScroll"
    @touchstart="pauseScroll"
    @touchend="resumeScroll"
  >
    <div class="scroll-track">
      <div class="MyCard" v-for="item in props.userInfo" :key="item.id">
        <p class="userwords">{{ item.words }}</p>
        <div class="info-wrapper">
          <img :src="item.picture" alt="头像" class="avatar" />
          <div class="user-meta">
            <p class="username">
              {{ item.name }}<br />
              <span class="characters">{{ item.characters }}</span>
            </p>
          </div>
        </div>
      </div>
      <div class="MyCard" v-for="item in props.userInfo" :key="'copy-' + item.id">
        <p class="userwords">{{ item.words }}</p>
        <div class="info-wrapper">
          <img :src="item.picture" alt="头像" class="avatar" />
          <div class="user-meta">
            <p class="username">
              {{ item.name }}<br />
              <span class="characters">{{ item.characters }}</span>
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.scroll-container {
  overflow-x: auto;
  overflow-y: hidden;
  white-space: nowrap;
  scroll-behavior: auto; /*滚动无平滑缓动，瞬间移动*/
  -webkit-overflow-scrolling: touch;
  width: 100%;
  user-select: none;
  scrollbar-width: none;
}
/* Chrome、Edge、Safari 隐藏滚动条 */
.scroll-container::-webkit-scrollbar {
  display: none;
}
.scroll-track {
  display: inline-flex;
  gap: 20px;
}
.MyCard {
  box-sizing: border-box;
  padding: 30px 40px;
  border-radius: 20px;
  flex-shrink: 0;
  width: 600px;
  height: 300px;
  color: #050504;
  background-color: rgb(198, 255, 73);
  white-space: normal;
}
.info-wrapper {
  display: flex;
  margin-top: 60px;
}
.userwords {
  margin-top: 20px;
  padding: 0 20px;
  font-size: 20px;
  font-weight: 700;
  height: 70px;
}
.avatar {
  border-radius: 50%;
  width: 50px;
  height: 50px;
}
.username {
  font-size: 14px;
  position: relative;
  top: -20px;
  left: 30px;
}
.characters {
  color: rgba(126, 121, 121, 0.564);
  font-size: 15px;
}
</style>
