<script setup>
import { ref } from 'vue'

// Marka verileri (İsimleri sadece alt text için tutuyoruz, ekrana yazmayacağız)
const brands = [
  { id: 1, name: 'LACOSTE',    imageIndex: 1 },
  { id: 2, name: 'NAUTICA',    imageIndex: 2 },
  { id: 3, name: 'CONVERSE',   imageIndex: 3 },
  { id: 4, name: 'UNITED4',    imageIndex: 4 },
  { id: 5, name: 'THE KOOPLES',imageIndex: 5 },
  { id: 6, name: 'GANT',       imageIndex: 6 },
  { id: 7, name: 'SUPERSTEP',  imageIndex: 7 },
  { id: 8, name: 'LACOSTE',    imageIndex: 8 }
]

// Resim Yolu
const getImageUrl = (index) => {
  return new URL(`../../assets/slider${index}.jpg`, import.meta.url).href
}

// Scroll Mantığı
const sliderTrack = ref(null)

const scrollRight = () => {
  if (sliderTrack.value) {
    // Kaydırma miktarını kare boyutuna göre ayarladım
    sliderTrack.value.scrollBy({ left: 320, behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="slider-wrapper">
    
    <div class="slider-track" ref="sliderTrack">
      <div 
        v-for="brand in brands" 
        :key="brand.id" 
        class="slide-item"
      >
        <img :src="getImageUrl(brand.imageIndex)" :alt="brand.name" class="slide-img" />
      </div>
    </div>

    <button class="nav-btn next" @click="scrollRight">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="black" stroke-width="2">
        <path d="M9 18l6-6-6-6" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </button>

  </div>
</template>

<style scoped>
.slider-wrapper {
  position: relative;
  width: 100%;
  /* max-width: 1400px;  İstersen sınırlayabilirsin */
  margin: 0 auto;
  padding: 20px 0; /* Üstten alttan biraz boşluk */
  overflow: hidden;
}

.slider-track {
  display: flex;
  gap: 15px; /* Görseller arası boşluk */
  overflow-x: auto;
  scroll-behavior: smooth;
  padding: 0 20px; /* Kenarlardan boşluk */
  scrollbar-width: none; 
}
.slider-track::-webkit-scrollbar {
  display: none;
}

/* --- KART TASARIMI (TAM KARE) --- */
.slide-item {
  position: relative;
  /* Genişlik ve Yükseklik eşit = KARE */
  width: 300px; 
  height: 300px;    
  flex-shrink: 0;
  cursor: pointer;
  overflow: hidden;
}

.slide-img {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Resmi kareye doldur */
  transition: transform 0.5s ease;
  display: block;
}

/* Hover Efekti: Hafif yaklaşma */
.slide-item:hover .slide-img {
  transform: scale(1.05);
}

/* Buton Tasarımı */
.nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background-color: white;
  border: none;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  transition: all 0.3s;
}

.nav-btn.next {
  right: 30px;
}

.nav-btn:hover {
  background-color: #f8f8f8;
  transform: translateY(-50%) scale(1.1);
}

/* Mobil Uyum */
@media (max-width: 768px) {
  .slide-item {
    width: 220px;
    height: 220px;
  }
}
</style>