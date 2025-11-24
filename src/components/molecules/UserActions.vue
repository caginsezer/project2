<script setup>
import IconAtom from '../atoms/IconAtom.vue'
</script>

<template>
  <div class="actions">
    <div class="action-item">
      <IconAtom name="user" />
    </div>
    
    <div class="action-item">
      <IconAtom name="heart" />
    </div>

    <div class="action-item cart-container">
      <IconAtom name="bag" />
      <span class="badge">0</span>
    </div>
  </div>
</template>

<style scoped>
.actions {
  display: flex;
  gap: 20px; /* İkonlar arası boşluk */
  align-items: center;
}

.action-item {
  cursor: pointer;
  display: flex;
  align-items: center;
}

.cart-container {
  position: relative;
}

.badge {
  position: absolute;
  bottom: -2px;
  right: -5px;
  background-color: black;
  color: white;
  font-size: 10px;
  font-weight: bold;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>