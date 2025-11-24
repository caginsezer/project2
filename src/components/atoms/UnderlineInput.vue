<script setup>
defineProps({
  placeholder: String,
  modelValue: String,
  type: {
    type: String,
    default: 'text'
  }
})
defineEmits(['update:modelValue'])
</script>

<template>
  <div class="input-group">
    <input 
      :type="type" 
      class="input-field" 
      :placeholder="placeholder"
      :value="modelValue"
      @input="$emit('update:modelValue', $event.target.value)"
    />
  </div>
</template>

<style scoped>
.input-group {
  width: 100%;
  margin-bottom: 20px;
}

.input-field {
  width: 100%;
  border: none;
  border-bottom: 1px solid #e5e5e5;
  padding: 10px 0;
  font-size: 14px;
  color: #000;
  outline: none;
  transition: border-color 0.3s;
}

.input-field:focus {
  border-bottom-color: #000; /* Tıklanınca siyah olur */
}

.input-field::placeholder {
  color: #ccc;
}
</style>