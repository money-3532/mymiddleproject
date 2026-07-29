<script setup>
import PageFive from '@/components/Section/FeaTure/PageFive.vue'
import PageFour from '@/components/Section/FeaTure/PageFour.vue'
import PageOne from '@/components/Section/FeaTure/PageOne.vue'
import PageSix from '@/components/Section/FeaTure/PageSix.vue'
import PageThree from '@/components/Section/FeaTure/PageThree.vue'
import PageTwo from '@/components/Section/FeaTure/PageTwo.vue'
import PageSeven from '@/components/Section/FeaTure/PageSeven.vue'
</script>

<template>
  <div>
    <div class="page page1"><PageOne /></div>
    <div class="page page2"><PageTwo /></div>
    <div class="page page3"><PageThree /></div>
    <div class="page page4"><PageFour /></div>
    <div class="page page5"><PageFive /></div>
    <div class="page page6"><PageSix /></div>
    <div class="page page7"><PageSeven /></div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  height: 700vh;
}
.page {
  height: 100vh;
  width: 100%;
  position: sticky;
  top: 0;
  overflow: hidden;
}

.page1 {
  z-index: 1;
}
.page2 {
  z-index: 2;
}
.page3 {
  z-index: 3;
}
.page4 {
  z-index: 4;
}
.page5 {
  z-index: 5;
}
.page6 {
  z-index: 6;
}
.page7 {
  z-index: 7;
}
</style>
