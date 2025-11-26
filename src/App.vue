<script setup>
import Comp1 from './Comp1.vue';
</script>
<template>
  <div class="outer">
    <Comp1 disabled /> <!-- disabled=true передается как атрибут -->
  </div>
</template>
<style scoped>
.outer {
  height: 100vh;
  width: 100%;
  display: grid;
  align-items: center;
  place-content: center;
}
</style>