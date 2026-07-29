<script setup>
import ExploreTem from './ExploreTem.vue'
import CardScroll from './CardScroll.vue'
import DigitalAutoincreter from './DigitalAutoincreter.vue'
import StartforFreebtn from '../Hero/StartforFreebtn.vue'
import Brian from '@/assets/Brian.png'
import Jonnie from '@/assets/Jonnie.png'
import Rober from '@/assets/Rober.png'
import RanMa from '@/assets/RanMa.png'
import Dominik from '@/assets/Dominik.png'
import Edwin from '@/assets/Edwin.png'
import Matthew from '@/assets/Matthew.png'
const userlist1 = [
  {
    id: 1,
    name: 'Brian Vaughn',
    words: 'Its dramatically improved my experience of sharing ideas',
    picture: Brian,
    characters: 'Software Engineer, React Team',
  },
  {
    id: 2,
    name: 'Jonnie Hallman',
    words: 'It feels much more like my local environment.',
    picture: Jonnie,
    characters: 'Designer Developer, Stripe',
  },
  {
    id: 3,
    name: 'Robert Rizk',
    words:
      'We found this technology to be the best on the market today to sustain a very high load of requests.',
    picture: Rober,
    characters: 'Co-Founder and COO of Blackbox AI',
  },
  {
    id: 4,
    name: 'Ran Ma',
    words:
      'CodeSandbox SDK provides the critical dev environment infrastructure that brings our vision to life.',
    picture: RanMa,
    characters: 'Co-Founder & CTO of Superblocks',
  },
]
const userlist2 = [
  {
    id: 1,
    name: 'Dominik',
    words: "It's such a huge productivity boost.",
    picture: Dominik,
    characters: 'Frontend Tech Lead at Adverity',
  },
  {
    id: 2,
    name: 'Edwin Webb',
    words: "It's a great experience and I miss some of its features when developing in VS Code.",
    picture: Edwin,
    characters: 'Senior Software Engineer',
  },
  {
    id: 3,
    name: 'Matthew Phillips',
    words:
      'The new CodeSandbox is the first online editor I can see myself using to build a full project.',
    picture: Matthew,
    characters: 'Matthew PhillipsCo-creator of Astro',
  },
]
const items = [
  {
    id: 1,
    unit: ' million+',
    max: 4,
    speed1: 1,
    speed2: 1000,
    type: 'users',
  },
  {
    id: 2,
    unit: '+',
    max: 10000,
    speed1: 9,
    speed2: 0.1,
    type: 'repositories connected',
  },
  {
    id: 3,
    unit: '+',
    max: 20000,
    speed1: 19,
    speed2: 0.01,
    type: 'organizations',
  },
  {
    id: 4,
    unit: ' billion+',
    max: 1,
    speed1: 0.1,
    speed2: 300,
    type: 'lines of code written',
  },
]
</script>
<template>
  <div class="all">
    <div class="template">
      <p class="universe">Template universe</p>
      <h1 class="start">Start with your favorite stack.</h1>
      <div class="explore">
        <p class="found">No templates found.</p>
        <ExploreTem class="explorebtn"></ExploreTem>
      </div>
    </div>
    <CardScroll class="Card" :userInfo="userlist1" :speed="40"></CardScroll>
    <CardScroll class="Card" :userInfo="userlist2" :speed="30"></CardScroll>
    <div class="digital">
      <div class="increase" v-for="item in items" :key="item.id">
        <DigitalAutoincreter
          :max="item.max"
          :type="item.type"
          :speed1="item.speed1"
          :speed2="item.speed2"
          :unit="item.unit"
        ></DigitalAutoincreter>
      </div>
    </div>
    <div class="join">
      <h1 class="joinfu">Join the future of <br />building</h1>
      <StartforFreebtn class="startbtn"></StartforFreebtn>
      <img
        src="https://codesandbox.io/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fimage.4a712740.png&w=3840&q=75"
        />
    </div>
  </div>
</template>
<style scoped>
.all {
  background-color: rgb(19, 19, 19);
  color: azure;
}
.template {
  padding: 80px 250px;
  background-color: rgb(19, 19, 19);
}
.universe {
  font-size: 30px;
  font-weight: 500;
}
.start {
  font-size: 80px;
  font-weight: 500;
  margin-top: -20px;
}
.explore {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
}
.found {
  font-size: 15px;
}
.explorebtn {
  margin: 40px 0;
}
.Card {
  margin-top: 20px;
}
.digital {
  margin-top: 50px;
  display: flex;
  justify-content: space-evenly;
  flex-wrap: wrap;
}
.join {
  margin-top: -20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}
.joinfu{
  font-size: 80px;
  font-weight: 500;
}
img {
  width: 1800px;
  height: auto;
}
</style>
