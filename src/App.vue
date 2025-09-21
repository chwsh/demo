<script setup>
import UploadResume from './components/UploadResume.vue'
</script>

<template>
  <UploadResume />
</template>

<style>
html {
  box-sizing: border-box;
}

*, *::before, *::after {
  box-sizing: inherit;
}

html, body {
  margin: 0;
  padding: 0; /* Remove padding from html, body */
  height: 100%; /* Ensure html and body take full viewport height */
  overflow: hidden; /* Prevent scrolling */
}
/* 可以根据需要在这里添加全局样式，或者App.vue本身的样式 */
</style>
