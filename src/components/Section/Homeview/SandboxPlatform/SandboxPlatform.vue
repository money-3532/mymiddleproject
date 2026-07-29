<script setup>
import PlatForm from './PlatForm.vue'
const ability = [
  {
    id: 1,
    title: 'AI agents',
    description:
      'Give agents a sandbox to resolve user prompts, or create \n autonomous agents running on sandboxes. You can run multiple agents in parallel without them interfering with each other. Using the forking mechanism, you can also A/B test different agents.',
  },
  {
    id: 2,
    title: 'Development environments at scale',
    description:
      'Create a sandbox for each developer or student, and run their code in the sandbox.This way, you can run multiple development environments in parallel without them interfering with each other.',
  },
  {
    id: 3,
    title: 'Secure code interpretation & evals',
    description:
      'Run code in a sandbox to interpret it. This way, you can run untrusted code without worrying about it affecting your system. You can also run popular evals on any piece of code.',
  },
  {
    id: 4,
    title: 'CI/CD',
    description:
      'Run tests inside a sandbox, and hibernate the sandbox when the tests are done. This way, you can quickly start the sandbox again when you need to run the tests again or evaluate the results.',
  },
]
</script>
<template>
  <div class="sandbox-platform">
    <h1 class="sandbox-title">Built for AI agents and more</h1>
    <PlatForm class="platform" :abilities="ability" />
  </div>
</template>
<style scoped>
.sandbox-platform {
  background-color: #e3ff73;
  padding: 80px 0px;
  width: 100%;
}
.sandbox-title {
  text-align: center;
  font-size: 70px;
  font-weight:500;
  width: 100%;
  margin: 30px 0;
}
.platform {
  padding: 0px 50px;
  width: 100%;
}
</style>
