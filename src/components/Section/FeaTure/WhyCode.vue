<template>
  <div class="all">
    <div class="square"></div>
    <div class="title">
      <h1>Why CodeSandbox?</h1>
    </div>
    <div class="text">
      <div class="box text1">
        <span class="icon"
          ><svg
            xmlns="http://www.w3.org/2000/svg"
            height="50px"
            viewBox="0 -960 960 960"
            width="50px"
            fill="#e3e3e3"
          >
            <path
              d="M200-200v-560 454-85 191Zm0 80q-33 0-56.5-23.5T120-200v-560q0-33 23.5-56.5T200-840h560q33 0 56.5 23.5T840-760v320h-80v-320H200v560h280v80H200Zm494 40L552-222l57-56 85 85 170-170 56 57L694-80ZM348.5-451.5Q360-463 360-480t-11.5-28.5Q337-520 320-520t-28.5 11.5Q280-497 280-480t11.5 28.5Q303-440 320-440t28.5-11.5Zm0-160Q360-623 360-640t-11.5-28.5Q337-680 320-680t-28.5 11.5Q280-657 280-640t11.5 28.5Q303-600 320-600t28.5-11.5ZM440-440h240v-80H440v80Zm0-160h240v-80H440v80Z"
            />
          </svg>
        </span>
        <h2 class="title">Empowering</h2>
        <span class="words"
          >We provide everyone with access to powerful microVMs and APIs that allow creating and
          using powerful code environments.</span
        >
      </div>
      <div class="box text2">
        <span class="icon"
          ><svg
            xmlns="http://www.w3.org/2000/svg"
            height="50px"
            viewBox="0 -960 960 960"
            width="50px"
            fill="#e3e3e3"
          >
            <path
              d="m452-160 200-390H512v-250L312-410h140v250Zm28 80q-83 0-156-31.5T197-197q-54-54-85.5-127T80-480q0-83 31.5-156T197-763q54-54 127-85.5T480-880q83 0 156 31.5T763-763q54 54 85.5 127T880-480q0 83-31.5 156T763-197q-54 54-127 85.5T480-80Zm0-400Zm226.5 226.5Q800-347 800-480t-93.5-226.5Q613-800 480-800t-226.5 93.5Q160-613 160-480t93.5 226.5Q347-160 480-160t226.5-93.5Z"
            />
          </svg>
        </span>
        <h2 class="title">Secure and reliable</h2>
        <span class="words"
          >CodeSandbox is SOC 2 Type II compliant, ensuring that your data is secure and that your
          repositories will inherit the same privacy you have on GitHub.</span
        >
      </div>
      <div class="box text3">
        <span class="icon"
          ><svg
            xmlns="http://www.w3.org/2000/svg"
            height="50px"
            viewBox="0 -960 960 960"
            width="50px"
            fill="#e3e3e3"
          >
            <path
              d="M360-840v-80h240v80H360Zm80 440h80v-240h-80v240Zm-99.5 291.5Q275-137 226-186t-77.5-114.5Q120-366 120-440t28.5-139.5Q177-645 226-694t114.5-77.5Q406-800 480-800q62 0 119 20t107 58l56-56 56 56-56 56q38 50 58 107t20 119q0 74-28.5 139.5T734-186q-49 49-114.5 77.5T480-80q-74 0-139.5-28.5ZM678-242q82-82 82-198t-82-198q-82-82-198-82t-198 82q-82 82-82 198t82 198q82 82 198 82t198-82ZM480-440Z"
            />
          </svg>
        </span>
        <h2 class="title">Open source, always</h2>
        <span class="words"
          >We will keep open-sourcing cutting-edge technology that empowers other developers to
          learn, experiment and create a better web for everyone.</span
        >
      </div>
    </div>
  </div>
</template>

<script setup></script>

<style lang="css" scoped>
.all {
  width: 100%;
  height: 100vh;
  background-color: #151515;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.square {
  width: 130px;
  height: 130px;
  box-shadow: inset 0 0 0 12.5px #f0f0f0;
  margin-top: 100px;
}
h1 {
  font-size: 150px;
  margin-top: 0px;
  text-align: center;
  color: #f0f0f0;
}
.text {
  display: flex;
  gap: 30px;
}
.box {
  width: 350px;
  height: 200px;
  padding: 20px;
  background-color: #151515;
  border-top: 3px solid #d4ff79;
}
.icon:hover path {
  fill: #d4ff79;
}
h2 {
  font-weight: 500;
}
.words {
  color: #b6b5b5;
  font-size: 18px;
}
</style>
