<script setup></script>
<template>
  <div class="news-section">
    <div class="news-section1">
      <button class="new">New</button>
      <span class="newswords">
        CodeSandbox is now part of
        <a href="#" class="strongwords">Together AI!</a>
        We have joined forces to launch
        <a href="#" class="strongwords">CodeSandbox SDK </a>
        and bring code interpretation to generative AI.
      </span>
      <button class="learnmorebtn">
        <span>Learn more ></span>
      </button>
    </div>
  </div>
</template>
<style setup>
.news-section1 {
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
</style>
