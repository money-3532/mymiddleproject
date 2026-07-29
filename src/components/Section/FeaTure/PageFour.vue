<template>
  <div class="all">
    <div class="picture">
      <img src="@\assets\PageFour.png" />
    </div>
    <div class="text">
      <h1 class="titlef">Pre-configured environments</h1>
      <h1 class="titles">Powered by Dev Containers.</h1>
      <p class="swordsf">
        Our Dev Containers integration allows you to set up any dev environment in CodeSandbox.
      </p>
      <p class="swordss">
        You can also use a Dockerfile or Docker Compose to run any programming language, server, or
        database.
      </p>
      <p><a href="###" class="btn">See our tutorial > </a></p>
    </div>
  </div>
</template>

<script></script>

<style lang="css" scoped>
.all {
  background-color: rgb(32, 32, 32);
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
  margin-left: 200px;
}
img {
  max-width: 600px;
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
