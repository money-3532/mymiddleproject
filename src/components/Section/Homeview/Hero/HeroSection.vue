<script setup>
import StartforFreebtn from './StartforFreebtn.vue'
import NewsSection from '@/components/Header/NewsSection.vue'
</script>
<template>
  <div class="hero">
    <NewsSection />
    <div class="hero-section2">
      <div class="section2">
        <h1 class="section2-title">
          <div class="title-first">
            <span class="first-S">S</span>
            <span class="first-a">a</span>
            <span class="first-n">n</span>
            <span class="first-d">d</span>
            <span class="first-b">b</span>
            <span class="first-o">o</span>
            <span class="first-x">x</span>
            <span class="first-e">e</span>
            <span class="first-s">s</span>
          </div>
          <div class="title-second">
            <span class="second-b">b</span>
            <span class="second-u">u</span>
            <span class="second-i">i</span>
            <span class="second-l">l</span>
            <span class="second-t">t </span>
            <span class="second-f">f</span>
            <span class="second-o">o</span>
            <span class="second-r">r </span>
            <span class="second-s">s</span>
            <span class="second-c">c</span>
            <span class="second-a">a</span>
            <span class="second-l">l</span>
            <span class="second-e">e</span>
          </div>
        </h1>
        <div class="section2-description">
          <p>
            Programmatically spin up isolated sandboxes for instant<br />
            code execution in your AI agents and code playgrounds.
          </p>
        </div>
        <div class="section2-final">
          <StartforFreebtn />
          <a href="#" class="smallwords"><span>Try CodeSandbox SDK ></span></a>
        </div>
      </div>
    </div>
  </div>
</template>
<style scoped>
.hero-section1 {
  display: flex;
  align-items: center;
  padding: 8px 250px;
  background-color: #c1f05c;
}
.new {
  padding: 4px 7px;
  border: none;
  font-size: 12px;
  border-radius: 50px;
  color: rgb(223, 222, 222);
  background-color: black;
}
.newswords {
  flex: 1;
  margin-left: 10px;
  font-size: 12px;
}
.strongwords {
  color: black;
  text-decoration-line: underline;
}
.learnmorebtn {
  color: #e4ffa6;
  background-color: black;
  padding: 5px 6px;
  font-size: 12px;
  border-radius: 5px;
}
.learnmorebtn:hover {
  cursor: pointer;
  color: #d6d3d3;
  transition: all 0.3s;
}

.hero-section2 {
  background-color: rgb(26, 26, 26);
  padding: 70px 300px;
}
.section2 {
  animation:
    stroke-line 2.5s ease-out forwards,
    fill-gradient 2.5s 0.5s ease-out forwards;
}
.section2-title {
  margin-top: 0;
  letter-spacing: -2px;
  font-weight: 400;
  font-size: 120px;
}

.title-second {
  margin-top: -50px;
}
.section2-description {
  color: azure;
  margin-top: -50px;
  font-size: 25px;
  font-weight: 500;
  text-wrap: balance;
  animation: description-stroke-line 2.5s ease-out forwards;
}
.section2-final {
  margin-top: 50px;
}
.smallwords {
  color: rgb(220, 247, 133);
  margin-left: 30px;
  font-size: 20px;
}
.smallwords:hover {
  text-decoration-line: underline;
  color: rgb(237, 255, 176);
}

@keyframes stroke-line {
  0% {
    clip-path: polygon(0% 0%, 0% 0%, 0% 0%, 0% 0%);
  }
  25% {
    clip-path: polygon(0% 0%, 50% 0%, 25% 25%, 0% 50%);
  }
  50% {
    clip-path: polygon(0% 0%, 100% 0%, 50% 50%, 0% 100%);
  }
  100% {
    clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%);
  }
}
@keyframes fill-gradient {
  0% {
    color: transparent;
    -webkit-text-stroke: 2px #dcff50;
  }
  100% {
    color: #dcff50;
    -webkit-text-stroke: 0;
  }
}
@keyframes description-stroke-line {
  0% {
    -webkit-text-stroke: 2px #f6f6f6;
  }
  100% {
    -webkit-text-stroke: 0;
  }
}
@keyframes title-second-stroke-line {
  0% {
    color: transparent;
    -webkit-text-stroke: 2px #f6f6f6;
  }
  100% {
    color: #f1ffba;
    -webkit-text-stroke: 0;
  }
}
</style>
