<template>
  <div class="SDK">
    <div class="SDK-box">
      <div class="picture">
        <img src="@\assets\PageOne.png" />
      </div>
      <div class="text">
        <h1 class="titlef">CodeSandbox SDK</h1>
        <h1 class="titles">The power of sandboxes at scale.</h1>
        <p class="swordsf">
          Programmatically spin up sandboxes quickly and<br />
          securely to run untrusted code at scale.
        </p>
        <p class="swordss">
          Build your AI agents or online code editor powered by our robust infrastructure.
        </p>
        <a href="###">Explore the SDK ></a>
      </div>
    </div>
  </div>
</template>

<script></script>

<style lang="css" scoped>
.SDK {
  width: 100%;
  height: 100vh;
  background-color: rgb(19, 19, 19);
  display: flex;
  align-items: center;
  justify-content: center;
}
.SDK-box {
  background-color: rgb(19, 19, 19);
  width: 80%;
  display: flex;
  justify-content: space-between;
}
img {
  max-width: 650px;
  height: auto;
}
.text {
  background-color: rgb(19, 19, 19);
  max-width: 500px;
  font-size: 20px;
}
.titlef {
  color: #f1f1f1;
  margin-bottom: -30px;
}
.swordsf {
  margin-top: -10px;
}
a {
  color: #d4ff79;
}
a:hover {
  text-decoration: underline;
}
</style>
