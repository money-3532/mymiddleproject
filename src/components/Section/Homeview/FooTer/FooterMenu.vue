<script setup>
import SandboxLogo from '@/components/Header/SandboxLogo.vue'
</script>
<template>
  <div class="Footer">
    <SandboxLogo class="logo"></SandboxLogo>
    <div class="Menu">
      <div class="usecase">
        <h4>Use Cases</h4>
        <p><a href="###">CodeSandbox SDK</a></p>
        <p><a href="###">Code in Sandboxes</a></p>
        <p><a href="###">Storybook Integration</a></p>
        <p><a href="###">Learn & Experiment</a></p>
      </div>
      <div class="ecosystem">
        <h4>Ecosystem</h4>
        <p><a href="###">Features</a></p>
        <p><a href="###">VS Code Extension</a></p>
        <p><a href="###">Sandpack</a></p>
        <p><a href="###">Status</a></p>
        <p><a href="###">Pricing</a></p>
      </div>
      <div class="explore">
        <h4>Explore</h4>
        <p><a href="###">Discover</a></p>
        <p><a href="###">Changelog</a></p>
        <p><a href="###">Documentation</a></p>
        <p><a href="###">Blog</a></p>
      </div>
      <div class="company">
        <h4>Company</h4>
        <p><a href="###">About</a></p>
        <p><a href="###">Support</a></p>
        <p><a href="###">Careers</a></p>
        <p><a href="###">Brand kit</a></p>
      </div>
    </div>
  </div>
</template>
<style scoped>
.Footer {
  margin: 0;
  color: rgb(163, 163, 163);
  background-color: rgb(19, 19, 19);
  display: flex;
  justify-content:space-between;
  flex-wrap: wrap;
  padding: 50px 250px;
  border-bottom: 1px solid rgb(50, 50, 50);
}
.logo {
margin-left:20px;
  margin-top: 0;
  height: 100%;
}
.Menu {
  height: 100%;
  display: flex;
  gap: 80px;
  font-size: 12px;
}
a {
  color: rgb(112, 112, 112);
}
a:hover {
  text-decoration: underline;
  color: rgb(165, 166, 167);
}
</style>
