<template>
  <div class="all">
    <div class="text">
      <h1 class="titlef">Powerful DevTools</h1>
      <h1 class="titles">What if you never again had to write yarn start, npm run, etc.?</h1>
      <p class="swordsf">
        Our DevTools allow you to create shortcuts to run any command, both at startup, file change
        or with a click.
      </p>
      <p class="swordss">
        Create standardized dev containers and automate tasks for starting development servers,
        lint, build, terminals, database servers and much more.
      </p>
      <p><a href="###" class="btn">Explore DevTools ></a></p>
    </div>
    <div class="picture">
      <img src="@\assets\PageFive.png" />
    </div>
  </div>
</template>

<script></script>

<style lang="css" scoped>
.all {
  background-color: rgb(0, 0, 0);
  height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
}
.text {
  max-width: 500px;
  font-size: 20px;
  margin-left: 200px;
}
.picture {
  margin-left: 100px;
}
img {
  max-width: 900px;
  height: auto;
}
.titlef {
  font-weight: 500;
  color: rgb(228, 228, 228);
}
.titles {
  font-weight: 500;
  margin-top: -30px;
}
h1 {
  max-width: 500px;
}
p {
  font-size: 18px;
}
a {
  color: #d4ff79;
}
a:hover {
  text-decoration: underline;
}
</style>
