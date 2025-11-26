<script setup lang="ts">
defineProps({
disabled: {
type: Boolean,
default: false
}
})
</script>
<template>
  <div class="comp2">
      <span>
    {{ disabled }} <!-- Отображается: true  -->
  </span>
    <button :disabled="disabled">Кнопка</button> <!-- Заблокирована  -->
  </div>
</template>