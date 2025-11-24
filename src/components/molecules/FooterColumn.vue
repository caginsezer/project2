<script setup>
defineProps({
  title: String,
  links: Array // ['Link 1', 'Link 2'] şeklinde gelecek
})
</script>

<template>
  <div class="footer-column">
    <h4 class="column-title">{{ title }}</h4>
    <ul class="link-list">
      <li v-for="(link, index) in links" :key="index">
        <a href="#" class="footer-link">{{ link }}</a>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.footer-column {
  margin-bottom: 20px;
}

.column-title {
  font-size: 12px;
  font-weight: bold;
  color: #333;
  margin-bottom: 15px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.link-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.link-list li {
  margin-bottom: 10px;
}

.footer-link {
  text-decoration: none;
  color: #666; /* Görseldeki gri ton */
  font-size: 12px;
  transition: color 0.2s;
}

.footer-link:hover {
  color: #000;
  text-decoration: underline;
}
</style>