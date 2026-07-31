<script setup>
const props = defineProps({
  items: {
    type: Array,
    required: true,
    default: () => [],
  },
  navitemText: {
    type: String,
    required: true,
  },
})
</script>
<template>
  <div class="headerNavItems">
    <a href="#" class="text">{{ props.navitemText }}</a>
    <div class="dropdownmenu" role="menu">
      <div v-for="item in items" :key="item.id">
        <a :href="item.links" class="menu-item" @click.prevent>
          <span class="item-words">
            <span class="words-first">{{ item.firstwords }}</span>
            <br />
            <span class="words-second">{{ item.secondwords }}</span>
          </span>
        </a>
      </div>
    </div>
  </div>
</template>
<style>
.headerNavItems {
  top: 100%;
  position: relative;
  display: flex;
  align-items: center;
}
.text {
  font-size: 12px;
  color: #888;
}
.dropdownmenu {
  position: absolute;
  top: 100%;
  left: 0;
  transform: translateY(25px);
  background-color: rgb(32, 32, 32);
  box-shadow: 0 0 5px rgba(159, 159, 159, 0.4);
  border-radius: 15px;
  padding: 5px 0;
  width: 300px;
  padding: 5px 2px;
  z-index: 1000;
  opacity: 0;
  visibility: hidden;
  transition:
    opacity 0.2s ease,
    visibility 0.2s;
}
.headerNavItems:hover .dropdownmenu {
  opacity: 1;
  visibility: visible;
}
.menu-item {
  display: block;
  width: 100%;
  padding: 10px 20px;
  text-decoration: none;
  box-sizing: border-box;
}
.words-first {
  color: #c3c3c3;
  font-size: 12px;
  transition: color 0.3s;
}
.words-second {
  color: #888;
  font-size: 12px;
}
.menu-item:not(:last-child) {
  border-bottom: 1px solid #eee;
}
.menu-item:hover {
  .words-first {
    color: #f0ecec;
  }
}
</style>
