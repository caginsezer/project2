<script setup>
import IconAtom from '../atoms/IconAtom.vue'

// ÜRÜN VERİLERİ
const products = [
  {
    id: 1,
    brand: 'Lacoste',
    title: 'Lacoste Erkek Regular Fit Kapüşonlu Siyah Şişme Mont',
    colorCount: '+4 Renk',
    priceOriginal: '', 
    priceSelling: '13.999 TL',
    priceBasket: '10.499 TL',
    badges: ['Sepette %25 İndirim'],
    imageName: 'urun1', 
    trend: false
  },
  {
    id: 2,
    brand: 'Gant',
    title: 'GANT Erkek Lacivert Regular Fit Dik Yaka Kaz Tüyü Mont',
    colorCount: '+3 Renk',
    priceOriginal: '18.999 TL',
    priceSelling: '16.999 TL',
    priceBasket: '', 
    badges: ['-%11'],
    imageName: 'urun2', 
    trend: true 
  },
  {
    id: 3,
    brand: 'Nautica',
    title: 'Nautica Erkek Mavi Regular Fit Mont',
    colorCount: '+3 Renk',
    priceOriginal: '',
    priceSelling: '7.999 TL',
    priceBasket: '5.599 TL',
    badges: ['Sepette %30 İndirim'],
    imageName: 'urun3', 
    trend: false
  }
]

// Resim Yükleme
const getImageUrl = (name) => {
  return new URL(`../../assets/${name}.jpg`, import.meta.url).href
}
</script>

<template>
  <div class="listing-container">
    
    <div class="filter-bar">
      
      <div class="filter-left">
        <IconAtom name="filter-slider" style="width: 20px; height: 20px;" />
        <span class="filter-text">Filtre</span>
        <IconAtom name="plus" style="width: 16px; height: 16px;" />
      </div>

      <div class="filter-right">
        <div class="action-item">
          <span>Sırala</span>
          <IconAtom name="sort-desc" style="width: 18px; height: 18px;" />
        </div>
        <div class="action-item">
          <span>Görünüm</span>
          <div class="grid-icons">
             <IconAtom name="grid-view" style="width: 18px; height: 18px;" />
          </div>
        </div>
        <div class="product-count">1446 ürün</div>
      </div>
    </div>

    <div class="product-grid">
      <div v-for="product in products" :key="product.id" class="product-card">
        
        <div class="image-wrapper">
          <img :src="getImageUrl(product.imageName)" :alt="product.title" class="prod-img" />
          
          <button class="icon-btn heart-btn"><IconAtom name="heart" /></button>
          <button class="icon-btn bag-btn"><IconAtom name="bag" /></button>

          <div class="badges-container">
            <span v-for="(badge, index) in product.badges" :key="index" class="badge red">
              {{ badge }}
            </span>
          </div>
        </div>

        <div class="details-wrapper">
          <span class="color-count">{{ product.colorCount }}</span>
          <h3 class="brand-name">{{ product.brand }}</h3>
          <p class="prod-title">{{ product.title }}</p>

          <div class="price-box">
             <div class="standard-prices">
                <span v-if="product.priceOriginal" class="old-price">{{ product.priceOriginal }}</span>
                <span class="current-price">{{ product.priceSelling }}</span>
             </div>
             <div v-if="product.priceBasket" class="basket-price-row">
               <span class="basket-label">Sepette:</span>
               <span class="basket-price">{{ product.priceBasket }}</span>
             </div>
          </div>

          <div v-if="product.trend" class="trend-alert">
             <IconAtom name="arrow-up" style="width: 12px; transform: rotate(45deg);" />
             Son 10 Günün En Düşük Fiyatı
          </div>
        </div>

      </div>
    </div>

  </div>
</template>

<style scoped>
.listing-container {
  width: 100%;
  /* Büyütüldü: 960px -> 1250px */
  max-width: 1100px; 
  margin: 0 auto;
  padding: 30px 40px; /* Kenar boşlukları arttırıldı */
  background-color: white;
}

/* ÜST FİLTRE ÇUBUĞU */
.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding-bottom: 10px;
  color: #333;
  font-family: 'Arial', sans-serif;
}

.filter-left {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}
.filter-text {
  font-weight: normal;
  font-size: 16px; /* Font büyütüldü */
}

.filter-right {
  display: flex;
  align-items: center;
  gap: 25px;
  font-size: 14px; /* Font büyütüldü */
}

.action-item {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-weight: bold;
}

.product-count {
  color: #666;
  font-size: 13px;
  font-weight: normal;
}

/* GRID */
.product-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px; /* Aralıklar genişletildi */
}

.product-card {
  display: flex;
  flex-direction: column;
}

/* Resim Alanı */
.image-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 3 / 4;
  background-color: #f5f5f5;
  margin-bottom: 15px;
}

.prod-img { width: 100%; height: 100%; object-fit: cover; }

.icon-btn {
  position: absolute;
  background: none;
  border: none;
  cursor: pointer;
  padding: 6px;
  transform: scale(1); /* İkonlar normal boyutuna döndü */
}
.heart-btn { top: 10px; right: 10px; }
.bag-btn { bottom: 10px; right: 10px; }

.badges-container {
  position: absolute;
  bottom: 10px;
  left: 0;
  display: flex;
  flex-direction: column;
  gap: 3px;
}
.badge.red {
  background-color: #d31e1e;
  color: white;
  font-size: 11px; /* Font büyütüldü */
  padding: 4px 8px;
  font-weight: bold;
}

/* Bilgiler */
.details-wrapper { padding: 0 4px; }

.color-count { font-size: 11px; color: #666; margin-bottom: 4px; display: block; }

.brand-name {
  font-size: 14px; /* Font büyütüldü */
  font-weight: bold;
  margin: 0 0 4px 0;
  color: #000;
}

.prod-title {
  font-size: 13px; /* Font büyütüldü */
  color: #333;
  line-height: 1.4;
  margin: 0 0 10px 0;
  height: 36px; 
  overflow: hidden;
}

.standard-prices { margin-bottom: 4px; }
.old-price { font-size: 12px; text-decoration: line-through; color: #999; margin-right: 8px; }
.current-price { font-size: 15px; font-weight: bold; color: #000; }

.basket-price-row { color: #d31e1e; font-size: 15px; font-weight: bold; }
.basket-label { font-weight: normal; font-size: 12px; margin-right: 5px; }

.trend-alert { 
  margin-top: 8px; 
  font-size: 11px; 
  color: #d31e1e; 
  font-weight: bold; 
  display: flex; 
  align-items: center; 
  gap: 4px; 
}

@media (max-width: 900px) {
  .product-grid { grid-template-columns: repeat(2, 1fr); }
  .filter-bar { flex-direction: column; align-items: flex-start; gap: 15px; }
  .filter-right { width: 100%; justify-content: space-between; }
}
</style>