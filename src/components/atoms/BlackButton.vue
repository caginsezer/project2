<script setup>
defineProps({
  text: String
})
</script>

<template>
  <button class="btn-black">
    {{ text }}
  </button>
</template>

<style scoped>
.btn-black {
  width: 100%;
  background-color: #1a1a1a; /* Tam siyah değil, görseldeki gibi hafif mat */
  color: white;
  padding: 15px 0;
  border: none;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.2s;
}

.btn-black:hover {
  opacity: 0.9;
}
</style>