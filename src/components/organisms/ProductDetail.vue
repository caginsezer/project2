<script setup>
import { ref } from 'vue'
import BlackButton from '../atoms/BlackButton.vue'
import IconAtom from '../atoms/IconAtom.vue'

// --- ÜRÜN VERİLERİ ---
const product = {
  brand: 'Converse',
  title: 'Converse Chuck 70 Plus Canvas Unisex Siyah Sneaker',
  modelCode: 'A00916C.001',
  price: {
    original: '3.849 TL',
    selling: '3.299 TL',
    basket: '2.474 TL'
  },
  badges: ['Sepette -%25', '-%14'],
  colors: ['Siyah'],
  sizes: ['36', '37', '38', '39', '40', '41', '42', '43', '44']
}

const selectedSize = ref('')

// --- RESİMLER (Assets klasöründen çekmek için) ---
const getProductImage = (index) => {
  return new URL(`../../assets/converse${index}.jpg`, import.meta.url).href
}
// 1'den 5'e kadar olan resimler
const images = [1, 2, 3, 4, 5].map(i => getProductImage(i))

</script>

<template>
  <div class="product-page-container">
    
    <div class="product-gallery">
      <div v-for="(img, index) in images" :key="index" class="gallery-item">
        <img :src="img" alt="Converse Ürün Görseli" />
      </div>
    </div>

    <div class="product-info">
      
      <h2 class="brand-name">{{ product.brand }}</h2>
      <h1 class="product-title">{{ product.title }}</h1>

      <div class="price-container">
        <div class="top-prices">
          <span class="original-price">{{ product.price.original }}</span>
          <span class="selling-price">{{ product.price.selling }}</span>
          <div class="badges">
            <span v-for="badge in product.badges" :key="badge" class="badge red">{{ badge }}</span>
          </div>
        </div>
        
        <div class="basket-price-row">
          <span class="basket-label">Sepette:</span>
          <span class="basket-price">{{ product.price.basket }}</span>
        </div>

        <div class="trend-alert">
          <IconAtom name="arrow-up" style="width: 16px; transform: rotate(45deg); display:inline-block;" /> 
          Son 10 Günün En Düşük Fiyatı
        </div>
      </div>

      <div class="color-selection">
        <span class="selection-label">Renk: <strong>{{ product.colors[0] }}</strong></span>
        <div class="color-box selected">
          <img :src="images[0]" alt="Renk" />
        </div>
      </div>

      <div class="size-selection">
        <div class="size-header">
          <span class="selection-label">Beden</span>
          <a href="#" class="size-guide">Beden Rehberi</a>
        </div>
        <div class="custom-select-wrapper">
          <select v-model="selectedSize" class="size-select">
            <option value="" disabled selected>Seç</option>
            <option v-for="size in product.sizes" :key="size" :value="size">{{ size }}</option>
          </select>
          <span class="select-arrow">∨</span>
        </div>
      </div>

      <div class="actions-row">
        <div class="add-to-cart-btn">
          <BlackButton text="Sepete Ekle" />
        </div>
        <div class="icon-actions">
          <button class="icon-btn"><IconAtom name="heart" /></button>
          <button class="icon-btn"><IconAtom name="share" /></button>
        </div>
      </div>
      
      <div class="shipment-note">
        Occasion tarafından gönderilecektir.
      </div>

      <div class="description-area">
        <h3>{{ product.title }} Ürün Özellikleri</h3>
        <p class="model-code">Model {{ product.modelCode }}</p>
        
        <p class="desc-title">ALIŞILMADIK TASARIM, DURDURULAMAZ STİL</p>
        <p class="desc-text">
          Tüm zamanların klasiği beklenmedik bir güncelleme yaparak Chuck 70 Plus olarak hayatına giriyor. İkonik özellikleri geleceğe dönük stille birleştiriyoruz. Karışık ağırlıklı kanvasın birleşimi, iddialı bir görünüm için cesur, asimetrik çizgilerle bir araya geliyor.
        </p>

        <p class="desc-title">Neden tercih etmelisin</p>
        <ul class="feature-list">
          <li>Yaklaşık %50 geri dönüştürülmüş 12 oz ve 16 oz kanvastan yapılmış sayalı, HIGH TOP SNEAKER</li>
          <li>Gün boyu konfor için OrthoLite yastıklama</li>
          <li>Çarpıcı bir stil için asimetrik, kaynaşmış tasarım ve uzatılmış dil</li>
          <li>Bölünmüş kauçuk dış taban</li>
          <li>Topuk boyu: 4 cm</li>
        </ul>

        <div class="shipping-info">
          <h4>Gönderim ve İade</h4>
          <p>
            Siparişinin en kısa sürede sana güvenli olarak ulaşması için özenle çalışıyoruz. Siparişin 2-7 iş günü içerisinde kargoya verilecektir. Herhangi bir sorun olduğunda bize her türlü konuda 0850 800 01 20 numaralı hattımızdan veya iletişim formumuzu doldurarak ulaşabilirsin. Müşteri İlişkileri ekibimiz en kısa sürede sana geri dönüş sağlayacaktır.
          </p>
          <p>
            Sitemizden almış olduğun ürünü kullanılmamış olması kaydıyla 14 gün içerisinde ücretsiz şekilde iade edebilirsin. Bu süre ürünlerinin teslim edildiği tarihten itibaren başlar.
          </p>
        </div>

      </div> </div> </div> </template>

<style scoped>
.product-page-container {
  display: flex;
  gap: 40px;
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px 80px 20px; /* Alttan 80px boşluk bıraktık ki footer'a yapışmasın */
  background-color: white;
  align-items: flex-start; /* Sütunları yukarı yasla */
}

/* GALERİ */
.product-gallery {
  flex: 1.5;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.gallery-item img {
  width: 100%;
  height: auto;
  object-fit: cover;
  display: block;
  background-color: #f6f6f6;
}

/* BİLGİ ALANI */
.product-info {
  flex: 1;
  padding-left: 20px;
  /* İstersen sağ tarafı sabitleyebilirsin, böylece resimler kayarken bilgi sabit kalır */
  /* position: sticky; top: 20px; */ 
}

.brand-name { font-size: 16px; font-weight: bold; margin-bottom: 5px; color: #000; }
.product-title { font-size: 16px; font-weight: 400; color: #333; margin-bottom: 20px; line-height: 1.4; }

/* Fiyat */
.price-container { margin-bottom: 30px; }
.top-prices { display: flex; align-items: center; gap: 10px; margin-bottom: 5px; }
.original-price { text-decoration: line-through; color: #999; font-size: 14px; }
.selling-price { font-weight: bold; font-size: 16px; color: #000; }
.badges { display: flex; gap: 5px; }
.badge.red { background-color: #d31e1e; color: white; font-size: 11px; padding: 2px 6px; font-weight: bold; }
.basket-price-row { margin-bottom: 8px; }
.basket-label { color: #d31e1e; font-size: 14px; margin-right: 5px; }
.basket-price { color: #d31e1e; font-weight: bold; font-size: 18px; }
.trend-alert { font-size: 11px; color: #d31e1e; font-weight: bold; display: flex; align-items: center; gap: 5px; }

/* Seçimler */
.color-selection { margin-bottom: 30px; }
.selection-label { display: block; font-size: 13px; margin-bottom: 10px; }
.color-box { width: 50px; height: 60px; border: 1px solid #ccc; cursor: pointer; padding: 2px; }
.color-box.selected { border: 1px solid #000; }
.color-box img { width: 100%; height: 100%; object-fit: cover; }

.size-selection { margin-bottom: 30px; }
.size-header { display: flex; justify-content: space-between; margin-bottom: 10px; }
.size-guide { font-size: 12px; color: #666; text-decoration: underline; }
.custom-select-wrapper { position: relative; width: 100%; }
.size-select { width: 100%; padding: 12px; font-size: 14px; border: 1px solid #e5e5e5; appearance: none; background: white; cursor: pointer; }
.select-arrow { position: absolute; right: 15px; top: 50%; transform: translateY(-50%); font-size: 10px; pointer-events: none; }

/* Butonlar */
.actions-row { display: flex; gap: 15px; margin-bottom: 15px; }
.add-to-cart-btn { flex-grow: 1; }
.icon-actions { display: flex; gap: 10px; }
.icon-btn { width: 45px; height: 100%; border: 1px solid #e5e5e5; background: white; cursor: pointer; display: flex; align-items: center; justify-content: center; }
.icon-btn:hover { border-color: black; }
.shipment-note { font-size: 11px; color: #666; text-decoration: underline; margin-bottom: 40px; }

/* Açıklamalar */
.description-area h3 { font-size: 14px; font-weight: bold; margin-bottom: 15px; }
.model-code { font-size: 12px; color: #666; margin-bottom: 20px; }
.desc-title { font-size: 12px; font-weight: bold; margin-top: 20px; margin-bottom: 5px; text-transform: uppercase; }
.desc-text { font-size: 12px; color: #333; line-height: 1.6; }
.feature-list { font-size: 12px; color: #333; padding-left: 15px; line-height: 1.6; }

/* GÖNDERİM VE İADE STİLİ */
.shipping-info { 
  margin-top: 50px; /* Üstten boşluk */
  border-top: 1px solid #e5e5e5; /* Ayırıcı çizgi */
  padding-top: 30px; 
  padding-bottom: 20px;
}
.shipping-info h4 { 
  font-size: 14px;
  font-weight: bold; 
  margin-bottom: 15px; 
  color: #000;
}
.shipping-info p { 
  font-size: 12px; 
  color: #333; 
  line-height: 1.6;
  margin-bottom: 15px; 
}

@media (max-width: 1024px) {
  .product-page-container { flex-direction: column; }
  .product-gallery { grid-template-columns: 1fr; }
}
</style>