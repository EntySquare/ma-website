<script lang="ts" setup name="AppTopnav"></script>
<template>
  <nav class="app-topnav">
    <div class="container">
      <img src="@/assets/images/logo.png" alt="" srcset="" />
      <div class="main_nav">
        <h1><router-link to="/">Home</router-link></h1>
        <h1><router-link to="/">App</router-link></h1>
        <h1><router-link to="/">Docs</router-link></h1>
      </div>
      <img src="@/assets/images/inter.png" alt="" srcset="" />
    </div>
  </nav>
</template>

<style scoped lang="less">
.app-topnav {
  background: #0d0d0d;
  min-height: 64px;
  padding: 0 20px;

  h1 {
    font-family: Inter;
    font-weight: 400;
    font-style: Regular;
    font-size: 13px;
    leading-trim: NONE;
    line-height: 150%;
    letter-spacing: 0%;
  }
  .container {
    height: 100%;
    max-width: 1024px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 30px;
    .main_nav {
      display: flex;
      gap: 20px;
    }
  }
}
</style>
