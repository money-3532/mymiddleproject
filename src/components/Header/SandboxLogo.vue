<script setup>
const goHome = () => {
  const homeUrl = `${import.meta.env.BASE_URL}`
  window.location.href = homeUrl
}
</script>
<template>
  <span class="logo" @click="goHome">
    <div class="square"></div>
    <div class="logowords">
      <div class="codesandbox">CodeSandbox</div>
      <div class="smalllogowords">
        <span class="first">a together</span>
        <span class="second">.</span>
        <span class="third">ai company</span>
      </div>
    </div>
  </span>
</template>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap');
a {
  text-decoration: none;
  display: inline-block;
}
.logo {
  width: 210px;
  display: flex;
  align-items: center;
  color: #888;
  gap: 4px;
}
.logo:hover {
  color: #d6d3d3;
  transition: all 0.3s;
  cursor: pointer;
}
.logowords {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.square {
  width: 26px;
  height: 26px;
  box-shadow: inset 0 0 0 2.5px currentColor;
}
.codesandbox {
  font-family: 'Inter', sans-serif;
  margin-top: 0;
  font-size: 20px;
  font-weight: 800;
  line-height: 1;
}
.smalllogowords {
  font-size: 10px;
  line-height: 1;
}
.second {
  color: rgb(45, 45, 251);
}
</style>
