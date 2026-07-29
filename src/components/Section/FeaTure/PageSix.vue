<template>
  <div class="all">
    <div class="text">
      <h1 class="titlef">VS Code Extension</h1>
      <h1 class="titles">Get the best of both worlds.</h1>
      <p class="swordsf">
        Enjoy the power of running your code in the cloud and live collaboration together with the
        productivity benefits of VS Code extensions, keybindings and themes.
      </p>
      <p>
        <a href="###" class="Learnmore">Explore DevTools ></a>
        <br />
        <a href="###" class="install">install the extension ></a>
      </p>
    </div>
    <div class="picture">
      <img src="@\assets\PageSix.png" />
    </div>
  </div>
</template>

<script></script>

<style lang="css" scoped>
.all {
  background-color: #0971f1;
  height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
}
.text {
  max-width: 500px;
  font-size: 20px;
  margin-left: 200px;
  color: #f0f0f08c;
}
.picture {
  margin-left: 100px;
}
img {
  max-width: 800px;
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
.Learnmore {
  color: #d4ff79;
}
.install {
  color: #fbfcf9;
}
a:hover {
  text-decoration: underline;
}
</style>
