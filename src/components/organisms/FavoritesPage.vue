<script setup>
import { ref } from 'vue'
import BlackButton from '../atoms/BlackButton.vue'
import IconAtom from '../atoms/IconAtom.vue'

// --- ÜRÜN VERİLERİ ---
const favorites = [
  {
    id: 1,
    brand: 'CONVERSE',
    title: 'Converse Chuck 70 Plus Canvas Unisex Siyah Sneaker',
    priceOriginal: '3.849 TL',
    priceSelling: '3.299 TL',
    imageName: 'fav1', // fav1.jpg
    sizes: ['40', '41', '42', '43']
  },
  {
    id: 2,
    brand: 'LACOSTE',
    title: 'Lacoste L003 Neo Erkek Sarı Sneaker',
    priceOriginal: '4.349 TL',
    priceSelling: '2.999 TL',
    imageName: 'fav2', // fav2.jpg
    sizes: ['40', '41', '42', '43']
  }
]

// --- RESİM YÜKLEME ---
const getImageUrl = (name) => {
  // assets klasöründen fav1.jpg ve fav2.jpg dosyalarını bulur
  return new URL(`../../assets/${name}.jpg`, import.meta.url).href
}

</script>

<template>
  <div class="favorites-container">
    <h2 class="page-title">Favorilerim</h2>

    <div class="favorites-grid">
      
      <div v-for="product in favorites" :key="product.id" class="product-card">
        
        <div class="image-wrapper">
          <img :src="getImageUrl(product.imageName)" :alt="product.title" class="product-img" />
          <button class="remove-fav-btn">
             <IconAtom name="heart" class="heart-icon-filled" />
          </button>
        </div>

        <div class="info-wrapper">
          <h3 class="brand-name">{{ product.brand }}</h3>
          <p class="product-title">{{ product.title }}</p>
          
          <div class="price-row">
             <span class="old-price">{{ product.priceOriginal }}</span>
             <span class="new-price">{{ product.priceSelling }}</span>
          </div>

          <div class="trend-alert">
             <IconAtom name="arrow-up" style="width: 14px; transform: rotate(45deg);" />
             Son 10 Günün En Düşük Fiyatı
          </div>
        </div>

        <div class="actions-wrapper">
          
          <div class="size-select-box">
            <select>
              <option v-for="size in product.sizes" :key="size">{{ size }}</option>
            </select>
            <span class="arrow">∨</span>
          </div>

          <div class="add-btn">
            <BlackButton text="Sepete Ekle" style="font-size: 12px; padding: 12px 0;" />
          </div>
        </div>

      </div>

    </div>
  </div>
</template>

<style scoped>
.favorites-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  background-color: white;
}

.page-title {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 30px;
  color: #000;
}

/* GRID YAPISI */
.favorites-grid {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

/* KART STİLLERİ */
.product-card {
  width: 300px; /* Görseldeki gibi dar kartlar */
  display: flex;
  flex-direction: column;
}

/* Resim */
.image-wrapper {
  position: relative;
  width: 100%;
  height: 350px; /* Görseldeki oran */
  background-color: #f5f5f5; /* Hafif gri fon */
  margin-bottom: 15px;
}

.product-img {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Resmi kutuya sığdır */
  mix-blend-mode: multiply; /* Arka planı resimle kaynaştırır (opsiyonel) */
}

/* Kalp İkonu */
.remove-fav-btn {
  position: absolute;
  top: 15px;
  right: 15px;
  background: none;
  border: none;
  cursor: pointer;
  color: black; 
}
/* Kalbin içini doldurmak için */
.heart-icon-filled :deep(path) {
  fill: black;
  stroke: black;
}

/* Bilgiler */
.info-wrapper {
  margin-bottom: 20px;
}

.brand-name {
  font-size: 14px;
  font-weight: bold;
  margin: 0 0 5px 0;
  text-transform: uppercase;
}

.product-title {
  font-size: 13px;
  color: #333;
  margin: 0 0 10px 0;
  line-height: 1.4;
  height: 36px; /* 2 satırda kalsın diye yükseklik sınırı */
  overflow: hidden;
}

.price-row {
  margin-bottom: 8px;
}

.old-price {
  font-size: 13px;
  text-decoration: line-through;
  color: #999;
  margin-right: 10px;
}

.new-price {
  font-size: 14px;
  font-weight: bold;
  color: #000;
}

.trend-alert {
  font-size: 11px;
  color: #d31e1e; /* Kırmızı */
  font-weight: bold;
  display: flex;
  align-items: center;
  gap: 4px;
}

/* Aksiyonlar */
.actions-wrapper {
  display: flex;
  gap: 10px;
}

.size-select-box {
  position: relative;
  width: 70px; /* Küçük kutu */
  height: 45px; /* Butonla aynı yükseklik olsun */
  border: 1px solid #ccc;
}

.size-select-box select {
  width: 100%;
  height: 100%;
  border: none;
  background: white;
  padding-left: 10px;
  appearance: none;
  font-size: 13px;
  cursor: pointer;
}

.size-select-box .arrow {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 10px;
  pointer-events: none;
}

.add-btn {
  flex-grow: 1; /* Kalan alanı kapla */
}

/* Mobil Uyum */
@media (max-width: 768px) {
  .favorites-grid {
    justify-content: center;
  }
  .product-card {
    width: 100%; /* Mobilde tam genişlik */
    max-width: 400px;
  }
}
</style>