<script setup>
import { ref } from 'vue'

// --- VERİLER ---
const categories = [
  { id: 1, title: 'MONT & CEKET',              imageName: 's1' },
  { id: 2, title: 'TRİKO',                     imageName: 's2' },
  { id: 3, title: 'SWEATSHIRT',                imageName: 's3' },
  { id: 4, title: 'POLO & T-SHIRT',            imageName: 's4' },
  { id: 5, title: 'GÖMLEK',                    imageName: 's5' },
  { id: 6, title: 'SPOR AYAKKABI & SNEAKER',   imageName: 's6' },
  { id: 7, title: 'EŞOFMAN',                   imageName: 's7' },
  { id: 8, title: 'PANTOLON',                  imageName: 's8' }
]

// --- RESİM ÇEKME (Assets klasöründen s1.jpg, s2.jpg...) ---
const getImageUrl = (name) => {
  return new URL(`../../assets/${name}.jpg`, import.meta.url).href
}

// --- SCROLL MANTIĞI ---
const sliderTrack = ref(null)

const scrollLeft = () => {
  if (sliderTrack.value) {
    sliderTrack.value.scrollBy({ left: -320, behavior: 'smooth' })
  }
}

const scrollRight = () => {
  if (sliderTrack.value) {
    sliderTrack.value.scrollBy({ left: 320, behavior: 'smooth' })
  }
}
</script>

<template>
  <section class="category-slider-container">
    
    <h2 class="section-title">TARZINI YANSITACAK PARÇALAR</h2>

    <div class="slider-wrapper">
      
      <button class="nav-btn prev" @click="scrollLeft">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
          <path d="M15 18l-6-6 6-6" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>

      <div class="slider-track" ref="sliderTrack">
        
        <div v-for="cat in categories" :key="cat.id" class="category-card">
          <div class="image-frame">
            <img :src="getImageUrl(cat.imageName)" :alt="cat.title" />
          </div>
          <span class="category-title">{{ cat.title }}</span>
        </div>

      </div>

      <button class="nav-btn next" @click="scrollRight">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
          <path d="M9 18l6-6-6-6" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>

    </div>
  </section>
</template>

<style scoped>
.category-slider-container {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px;
}

.section-title {
  text-align: center;
  font-size: 20px;
  font-weight: 400; /* Çok kalın değil, görseldeki gibi */
  margin-bottom: 30px;
  letter-spacing: 0.5px;
  text-transform: uppercase;
}

.slider-wrapper {
  position: relative;
  width: 100%;
}

.slider-track {
  display: flex;
  gap: 20px;
  overflow-x: auto;
  scroll-behavior: smooth;
  padding-bottom: 10px; /* Scrollbar payı */
  scrollbar-width: none; /* Scrollbar gizle (Firefox) */
}
.slider-track::-webkit-scrollbar {
  display: none; /* Scrollbar gizle (Chrome/Safari) */
}

/* --- KART TASARIMI --- */
.category-card {
  flex-shrink: 0;
  width: 300px; /* Kart genişliği */
  cursor: pointer;
}

/* Siyah Çerçeve Efekti */
.image-frame {
  width: 100%;
  height: 380px; /* Dikdörtgen form */
  background-color: black; /* Çerçeve rengi */
  padding: 15px; /* Çerçevenin kalınlığı */
  margin-bottom: 15px;
}

.image-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.category-title {
  font-size: 12px;
  font-weight: bold;
  color: #000;
  text-transform: uppercase;
  display: block;
}

/* --- BUTONLAR --- */
.nav-btn {
  position: absolute;
  top: 45%; /* Görselin ortasına denk gelsin */
  transform: translateY(-50%);
  background: transparent;
  border: none;
  cursor: pointer;
  z-index: 10;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.nav-btn svg {
  filter: drop-shadow(0 0 2px rgba(0,0,0,0.5)); /* Beyaz okun görünmesi için gölge */
}

.prev { left: 20px; }
.next { right: 20px; }

/* Mobil Uyum */
@media (max-width: 768px) {
  .category-card {
    width: 220px;
  }
  .image-frame {
    height: 280px;
    padding: 10px;
  }
}
</style>