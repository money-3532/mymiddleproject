<script setup>
import SandboxLogo from './SandboxLogo.vue'
import DropDown from './DropDown.vue'
import TryforFreebtn from './TryforFreebtn.vue'
import { onMounted } from 'vue'
import { onUnmounted } from 'vue'
import { ref } from 'vue'
onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})
onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
const showNav = ref(true)
let lastScrollTop = 0
const handleScroll = () => {
  const scrollTop = window.scrollY
  if (scrollTop > lastScrollTop && scrollTop - lastScrollTop > 10) {
    showNav.value = false
  } else if (scrollTop < lastScrollTop) {
    showNav.value = true
  }
  lastScrollTop = scrollTop
}
const item = [
  {
    id: 1,
    links: '#',
    firstwords: 'CodeSandbox SDK',
    secondwords: 'Programmatically spin up dev environments.',
  },
  {
    id: 2,
    links: '#',
    firstwords: 'Sandpack',
    secondwords: 'Live coding in the browser.',
  },
  {
    id: 3,
    links: '#',
    firstwords: 'Storybook Integration',
    secondwords: 'Give a code playground to every story.',
  },
  {
    id: 4,
    links: '#',
    firstwords: 'Code in Sandboxes',
    secondwords: 'Prototype your ideas in record time.',
  },
  {
    id: 5,
    links: '#',
    firstwords: 'Learn & Experiment',
    secondwords: 'Try frameworks and experiment new tools.',
  },
]
const source = [
  {
    id: 1,
    links: '#',
    firstwords: 'Templates',
    secondwords: 'Find inspiration for your next project.',
  },
  {
    id: 2,
    links: '#',
    firstwords: 'Blog',
    secondwords: 'Read news and insights from our team.',
  },
  {
    id: 3,
    links: '#',
    firstwords: 'Community',
    secondwords: 'Engage with other community members.',
  },
  {
    id: 4,
    links: '#',
    firstwords: 'Changelog',
    secondwords: 'Check out our latest features and fixes.',
  },
]
</script>
<template>
  <div class="App" :class="{ 'nav-hidden': !showNav }">
    <nav class="navbar">
      <div class="nav-left"><SandboxLogo /></div>
      <div class="nav-links">
        <router-link to="/Feature">Features</router-link>
        <DropDown :items="item" navitem-text="Use Cases" />
        <a href="#">SDK</a>
        <DropDown :items="source" navitem-text="Resources" />
        <a href="#">Docs</a>
        <a href="#">Support</a>
        <a href="#">Pricing</a>
      </div>
      <div class="nav-right">
        <a href="#" class="sign-in">Sign in</a>
        <TryforFreebtn class="Trybtn" />
      </div>
    </nav>
  </div>
</template>
<style scoped>
:global(body) {
  margin: 0;
  padding: 0;
}
.navbar a {
  color: #888;
  font-size: 12px;
}
.App {
  position: sticky;
  top: 0;
  z-index: 1000;
  font-family: 'Inter', sans-serif;
}
.nav-hidden {
  transform: translateY(-100%);
  transition: 0.2s;
}
.navbar {
  padding: 8px 250px;
  display: flex;
  position: relative;
  margin: 0;
  align-items: center;
  justify-content: space-between;
  background-color: rgb(26, 26, 26);
  color: #888;
}
.nav-links {
  display: flex;
  align-items: center;
  gap: 20px;
}
.nav-links a:hover {
  color: #d6d3d3;
  transition: all 0.3s;
}
.nav-right {
  gap: 18px;
  display: flex;
  align-items: center;
}
.sign-in:hover {
  color: #d6d3d3;
  transition: all 0.3s;
}
</style>
