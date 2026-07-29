<template>
  <div class="all">
    <div class="text">
      <h1 class="titlef">microVMs</h1>
      <h1 class="titles">The fastest VM infratructure for sandboxes.</h1>
      <p class="swordsf">
        Our microVM infrastructure is ready for large deployments that require low latency and start
        times.
      </p>
      <p class="swordss">
        We use a unique checkpointing technology that resumes VMs in 500 ms and clones them in &lt;1
        second.
      </p>
      <p><a href="###" class="btn">Learn More ></a></p>
    </div>
    <div class="picture">
      <img src="@\assets\PageTwo.png" />
    </div>
  </div>
</template>

<script></script>

<style lang="css" scoped>
.all {
  background-color: rgb(198, 255, 75);
  height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
}
.text {
  max-width: 500px;
  font-size: 20px;
  color: rgba(44, 43, 43, 0.74);
  margin-left: 200px;
}
.picture {
  margin-left: 200px;
}
img {
  max-width: 700px;
  height: auto;
}
.titlef {
  font-weight: 500;
  color: rgb(40, 40, 40);
}
.titles {
  font-weight: 500;
  margin-top: -30px;
}
h1 {
  max-width: 300px;
}
p {
  font-size: 18px;
}
</style>
