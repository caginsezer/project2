<script setup>
import { ref } from 'vue'

/* --------------------------------------------------------------------------
   BİLEŞENLER
   -------------------------------------------------------------------------- */
import TheHeader from './components/organisms/TheHeader.vue'
import TheFooter from './components/organisms/TheFooter.vue'
import BrandSlider from './components/organisms/BrandSlider.vue'
import CategorySlider from './components/organisms/CategorySlider.vue'
import CampaignsSection from './components/organisms/CampaignsSection.vue'
import ProductListing from './components/organisms/ProductListing.vue'
import ProductDetail from './components/organisms/ProductDetail.vue'
import FavoritesPage from './components/organisms/FavoritesPage.vue'
import ShoppingBasket from './components/organisms/ShoppingBasket.vue'
import AuthPage from './components/organisms/AuthPage.vue'
import AccountSettingsPage from './components/organisms/AccountSettingsPage.vue'

/* --------------------------------------------------------------------------
   DURUM YÖNETİMİ
   -------------------------------------------------------------------------- */
const activeView = ref('profile') 

const menuItems = [
  { id: 'header', label: 'Header (Üst Bar)' },
  { id: 'footer', label: 'Footer (Alt Bar)' },
  { id: 'slider', label: 'Ana Sayfa: Marka Slider' },
  { id: 'cat-slider', label: 'Ana Sayfa: Kategori Slider' },
  { id: 'campaigns', label: 'Ana Sayfa: Kampanyalar' },
  { id: 'listing', label: 'Ürün Listeleme Sayfası' },
  { id: 'product', label: 'Ürün Detay Sayfası' },
  { id: 'favorites', label: 'Favorilerim Sayfası' },
  { id: 'basket', label: 'Sepetim' },
  { id: 'auth-login', label: 'Sayfa: Giriş Yap' },
  { id: 'auth-register', label: 'Sayfa: Kayıt Ol' },
  { id: 'profile', label: 'Profil: Hesabım & Ayarlar' }
]
</script>

<template>
  <div class="dev-layout">
    
    <aside class="sidebar">
      <div class="sidebar-header">
        <h3>Proje Kontrol</h3>
        <p>Geliştirici Paneli</p>
      </div>
      
      <nav class="menu">
        <button 
          v-for="item in menuItems" 
          :key="item.id"
          @click="activeView = item.id"
          :class="{ 'active': activeView === item.id }"
        >
          {{ item.label }}
        </button>
      </nav>

      <div class="info-box">
        <p>Aktif Görünüm:</p>
        <strong>{{ activeView.toUpperCase() }}</strong>
      </div>
    </aside>

    <main class="preview-area">
      
      <div v-if="activeView === 'header'" class="preview-wrapper">
        <TheHeader />
      </div>

      <div v-if="activeView === 'footer'" class="preview-wrapper">
        <TheFooter />
      </div>

      <div v-if="activeView === 'slider'" class="preview-wrapper centered-top">
        <div style="width: 100%;"><BrandSlider /></div>
      </div>

      <div v-if="activeView === 'cat-slider'" class="preview-wrapper centered-top">
        <CategorySlider />
      </div>

      <div v-if="activeView === 'campaigns'" class="preview-wrapper centered-top">
        <CampaignsSection />
      </div>

      <div v-if="activeView === 'listing'" class="preview-wrapper">
        <ProductListing />
      </div>

      <div v-if="activeView === 'product'" class="preview-wrapper">
        <ProductDetail />
      </div>

      <div v-if="activeView === 'favorites'" class="preview-wrapper">
        <FavoritesPage />
      </div>

      <div v-if="activeView === 'basket'" class="preview-wrapper">
        <ShoppingBasket />
      </div>

      <div v-if="activeView === 'auth-login'" class="preview-wrapper">
        <AuthPage openingTab="login" />
      </div>

      <div v-if="activeView === 'auth-register'" class="preview-wrapper">
        <AuthPage openingTab="register" />
      </div>

      <div v-if="activeView === 'profile'" class="preview-wrapper">
        <AccountSettingsPage />
      </div>

    </main>

  </div>
</template>

<style>
/* Global Reset */
body { margin: 0; padding: 0; font-family: 'Arial', sans-serif; }

.dev-layout {
  display: flex;
  height: 100vh;
  width: 100vw;
  overflow: hidden;
}

/* --- SIDEBAR --- */
.sidebar {
  width: 260px;
  background-color: #1e1e1e;
  color: white;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #333;
  flex-shrink: 0;
}

.sidebar-header {
  padding: 20px;
  border-bottom: 1px solid #333;
  background-color: #252526;
}
.sidebar-header h3 { margin: 0; font-size: 18px; }
.sidebar-header p { margin: 5px 0 0; font-size: 12px; color: #888; }

.menu {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.menu button {
  background: transparent;
  border: 1px solid #444;
  color: #ccc;
  padding: 12px;
  text-align: left;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.2s;
}
.menu button:hover { background-color: #2d2d2d; color: white; }
.menu button.active { background-color: #007acc; border-color: #007acc; color: white; font-weight: bold; }

.info-box {
  margin-top: auto;
  padding: 20px;
  background-color: #252526;
  font-size: 12px;
  color: #888;
}

/* --- PREVIEW --- */
.preview-area {
  flex-grow: 1;
  background-color: #f3f4f6;
  overflow-y: auto;
  position: relative;
}

.preview-wrapper {
  background-color: white;
  min-height: 100%;
}

.centered-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px;
  background-color: #f9f9f9;
}

.centered-top {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding-top: 40px;
  background-color: white;
}
</style>