<script setup>
import IconAtom from '../atoms/IconAtom.vue'
import UnderlineInput from '../atoms/UnderlineInput.vue' // Atomu içeri al

defineProps(['modelValue'])
defineEmits(['update:modelValue'])
</script>

<template>
  <div class="search-wrapper">
    <UnderlineInput 
      placeholder="Ara" 
      class="flex-grow"
      :modelValue="modelValue"
      @update:modelValue="$emit('update:modelValue', $event)"
    />
    <IconAtom name="search" class="search-icon" />
  </div>
</template>

<style scoped>
.search-wrapper {
  display: flex;
  align-items: center; /* Input ve ikonu hizalar */
  position: relative;
  /* Border işini zaten UnderlineInput hallediyor, burada gerek kalmayabilir */
}

.search-icon {
  position: absolute;
  right: 0;
  width: 20px;
  /* Input'un üzerine gelmemesi için input'a padding-right vermek gerekebilir */
}
</style>