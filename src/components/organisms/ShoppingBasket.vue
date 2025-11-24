<script setup>
import { ref } from 'vue'
import BlackButton from '../atoms/BlackButton.vue'
import IconAtom from '../atoms/IconAtom.vue'

// --- SEPET VERİSİ (Görseldeki Ürün) ---
const cartItem = {
  id: 1,
  brand: 'Hoss X Gant New',
  title: 'Generation Erkek Lacivert Sweatshirt',
  variant: 'Lacivert | L',
  quantity: 1,
  priceOriginal: '4.999 TL',
  priceSelling: '3.499 TL',
  discount: '-30%',
  trend: true, // Son 10 günün en düşük fiyatı
  imageName: 'sepet1' // sepet1.jpg
}

// --- SİPARİŞ ÖZETİ VERİLERİ ---
const summary = {
  subtotal: '3.499 TL',
  cartDiscount: '699 TL', // Sepette %20
  discountLabel: 'SEPETTE %20 İNDİRİM',
  total: '2.799 TL'
}

// --- GÖRSEL YÜKLEME ---
const getImageUrl = (name) => {
  return new URL(`../../assets/${name}.jpg`, import.meta.url).href
}

// Miktar Artır/Azalt
const increase = () => cartItem.quantity++
const decrease = () => { if(cartItem.quantity > 1) cartItem.quantity-- }

</script>

<template>
  <div class="basket-page-container">
    
    <div class="basket-left">
      <h2 class="section-title">SEPETİM <span class="item-count">(1)</span></h2>
      
      <div class="basket-item">
        
        <div class="item-image">
          <img :src="getImageUrl(cartItem.imageName)" :alt="cartItem.title" />
        </div>

        <div class="item-details">
          
          <div class="info-header">
            <div class="text-info">
              <h3 class="item-brand">{{ cartItem.brand }}</h3>
              <p class="item-title">{{ cartItem.title }}</p>
              <p class="item-variant">{{ cartItem.variant }}</p>
            </div>
            
            <button class="delete-btn">Sil <span class="x-mark">✕</span></button>
          </div>

          <div class="controls-row">
            <div class="quantity-selector">
              <button @click="decrease" class="qty-btn">−</button>
              <span class="qty-val">{{ cartItem.quantity }}</span>
              <button @click="increase" class="qty-btn">+</button>
            </div>

            <div class="price-group">
              <span class="old-price">{{ cartItem.priceOriginal }}</span>
              <span class="current-price">{{ cartItem.priceSelling }}</span>
              <span class="discount-tag">{{ cartItem.discount }}</span>
            </div>
          </div>

          <div v-if="cartItem.trend" class="trend-msg">
             <IconAtom name="arrow-up" style="width: 12px; transform: rotate(45deg);" />
             Son 10 Günün En Düşük Fiyatı
          </div>

        </div>
      </div>

      <div class="gift-option">
        <input type="checkbox" id="gift" />
        <label for="gift">Hediye Paketi İstiyorum</label>
      </div>

      <a href="#" class="continue-shopping">Alışverişe Devam Et</a>
    </div>

    <div class="basket-right">
      <h2 class="section-title">SİPARİŞ ÖZETİ</h2>

      <div class="summary-box">
        
        <div class="summary-row">
          <span>ÜRÜNLERİN TOPLAMI</span>
          <span class="price-text">{{ summary.subtotal }}</span>
        </div>
        
        <div class="summary-row discount-row">
          <span>{{ summary.discountLabel }}</span>
          <span>{{ summary.cartDiscount }}</span>
        </div>

        <hr class="divider" />

        <div class="coupon-section">
          <label>İNDİRİM KODU</label>
          <div class="coupon-input-group">
            <input type="text" placeholder="Buraya Giriniz" />
            <button class="apply-btn">Uygula</button>
          </div>
        </div>

        <div class="total-row">
          <span>GENEL TOPLAM</span>
          <span class="total-price">{{ summary.total }}</span>
        </div>

        <div class="checkout-btn-wrapper">
          <BlackButton text="Alışverişi Tamamla" />
        </div>

      </div>
    </div>

  </div>
</template>

<style scoped>
.basket-page-container {
  display: flex;
  gap: 40px;
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  background-color: white;
  align-items: flex-start;
}

.section-title {
  font-size: 16px;
  font-weight: bold; /* Görselde kalın değil, normal gibi ama başlık */
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.item-count {
  font-weight: normal;
  color: #666;
}

/* --- SOL TARAF --- */
.basket-left {
  flex: 1.8; /* Sol taraf daha geniş */
}

.basket-item {
  display: flex;
  gap: 20px;
  padding-bottom: 20px;
  border-bottom: 1px solid #f0f0f0;
  margin-bottom: 20px;
}

.item-image {
  width: 120px;
  height: 150px;
  background-color: #f9f9f9;
  flex-shrink: 0;
}
.item-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.item-details {
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.info-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.item-brand { font-size: 14px; font-weight: normal; margin: 0 0 4px 0; }
.item-title { font-size: 14px; font-weight: bold; margin: 0 0 8px 0; line-height: 1.3; }
.item-variant { font-size: 12px; color: #666; }

.delete-btn {
  background: none;
  border: none;
  font-size: 12px;
  color: #333;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 5px;
}
.x-mark { font-size: 14px; color: #999; }

/* Kontroller ve Fiyat */
.controls-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 20px;
}

.quantity-selector {
  display: flex;
  align-items: center;
  gap: 15px;
  font-size: 16px;
}
.qty-btn { border: none; background: none; cursor: pointer; font-size: 18px; color: #666; }
.qty-val { font-weight: bold; }

.price-group {
  display: flex;
  align-items: center;
  gap: 10px;
}
.old-price { text-decoration: line-through; color: #ccc; font-size: 13px; }
.current-price { font-weight: bold; font-size: 16px; color: #000; }
.discount-tag { color: #d31e1e; font-size: 13px; font-weight: bold; }

.trend-msg {
  font-size: 11px;
  color: #d31e1e;
  font-weight: bold;
  margin-top: 10px;
  display: flex;
  align-items: center;
  gap: 5px;
}

/* Hediye Paketi */
.gift-option {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 40px;
}
.gift-option input { accent-color: black; }
.gift-option label { font-size: 13px; color: #333; }

.continue-shopping {
  font-size: 13px;
  color: #000;
  text-decoration: underline;
  font-weight: bold;
}

/* --- SAĞ TARAF (ÖZET) --- */
.basket-right {
  flex: 1; /* Sağ taraf daha dar */
}

.summary-box {
  background-color: white; /* Görselde beyaz, border yok gibi */
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 15px;
  font-size: 13px;
  color: #333;
}

.price-text { font-weight: bold; }

.discount-row {
  color: #d31e1e;
  font-weight: bold;
}

.divider {
  border: none;
  border-top: 1px solid #f0f0f0;
  margin: 20px 0;
}

/* İndirim Kodu */
.coupon-section { margin-bottom: 30px; }
.coupon-section label { display: block; font-size: 12px; font-weight: bold; margin-bottom: 8px; }

.coupon-input-group {
  display: flex;
  height: 40px;
}
.coupon-input-group input {
  flex-grow: 1;
  border: none;
  background-color: #f0f0f0;
  padding: 0 15px;
  font-size: 13px;
  outline: none;
}
.apply-btn {
  background-color: #333;
  color: white;
  border: none;
  padding: 0 20px;
  font-size: 13px;
  cursor: pointer;
}

.total-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  font-size: 16px;
}
.total-row span:first-child { font-size: 14px; color: #333; }
.total-price { font-size: 20px; font-weight: bold; }

.checkout-btn-wrapper {
  width: 100%;
}

/* Mobil Uyum */
@media (max-width: 900px) {
  .basket-page-container { flex-direction: column; }
  .basket-left, .basket-right { width: 100%; }
}
</style>