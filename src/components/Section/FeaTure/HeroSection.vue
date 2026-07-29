<template>
  <div class="hero">
    <div class="news">
      <NewsSection></NewsSection>
    </div>
    <div class="main">
      <div class="text-box">
        <h1 class="title">
          Discover all<br />
          CodeSandbox <br />features.
        </h1>
        <p class="smallwords">
          Learn why our sandboxes are perfect for<br />
          development teams and programmatic code<br />
          execution at scale.
        </p>
        <a href="###" class="startforfree"> Start for free > </a>
      </div>
    </div>
  </div>
</template>

<script setup>
import NewsSection from '@/components/Header/NewsSection.vue'
</script>
<style lang="css" scoped>
.hero {
  width: 100%;
  height: 100vh;
  background-image: url('@/assets/FeatureHeroBackground.png');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
  position: relative;
  overflow: hidden;
}
.main {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.text-box {
  text-align: center;
}
.title {
  margin-top: 80px;
  color: #d4ff79;
  font-size: 100px;
}
.smallwords {
  color: rgb(175, 181, 187);
  font-size: 25px;
}
.startforfree {
  color: #98be46;
}
.startforfree:hover {
  text-decoration: underline;
}
</style>
