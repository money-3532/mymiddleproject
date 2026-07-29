<script setup>
const images = [
  'https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Falgolia.a8da3961.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fmicrosoft.73a237e1.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fintel.8f37f35e.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fnvidia.cd0e3efe.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fatlassian.6951c1d4.png&w=640&q=75',
  'https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fuber.c72e37e8.png&w=640&q=75',
  'https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fstripe.b63b30d6.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fzendesk.9554db3d.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fadobe.eb5d0979.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fshopify.a92c5be1.png&w=640&q=75',
  'https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Falgolia.a8da3961.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fmicrosoft.73a237e1.png&w=640&q=75',
  '	https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fintel.8f37f35e.png&w=640&q=75',
  '',
]
</script>
<template>
  <div class="scroll-wrapper">
    <div class="scroll-track">
      <img v-for="(img, i) in images" :key="i" :src="img" class="scroll-img" />->
      <img v-for="(img, i) in images" :key="'copy-' + i" :src="img" class="scroll-img" />
    </div>
  </div>
</template>
<style scoped>
.scroll-wrapper {
  background-color: #f0f0f0;
  overflow: hidden;
  width: 100%;
}
.scroll-track {
  display: flex;
  width: max-content;
  animation: scroll 50s linear infinite;
}
.scroll-img {
  height: 150px;
  flex-shrink: 1;
  object-fit: none;
}

@keyframes scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}
</style>
