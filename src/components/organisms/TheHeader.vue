<script setup>
import LogoAtom from '../atoms/LogoAtom.vue'
import SearchBar from '../molecules/SearchBar.vue'
import UserActions from '../molecules/UserActions.vue'
</script>

<template>
  <header class="site-header">
    
    <div class="top-announcement-bar">
      SİPARİŞLERİNİZ 2-7 İŞ GÜNÜ İÇERİSİNDE KARGOYA VERİLECEKTİR.
    </div>

    <div class="header-content">
      
      <div class="header-left">
        </div>

      <div class="header-center">
        <LogoAtom />
      </div>

      <div class="header-right">
        <SearchBar class="desktop-search" />
        <UserActions />
      </div>

    </div>

  </header>
</template>

<style scoped>
/* Ana Kapsayıcı */
.site-header {
  width: 100%;
  background-color: white;
}

/* --- SİYAH ÇUBUK STİLİ --- */
.top-announcement-bar {
  background-color: #1a1a1a; /* Görseldeki koyu renk */
  color: white;
  text-align: center;
  font-size: 11px; /* Küçük ve zarif font */
  font-weight: bold;
  padding: 12px 0; /* Yeterli yükseklik */
  letter-spacing: 0.5px; /* Harf aralığı */
}

/* --- ANA HEADER STİLİ --- */
.header-content {
  display: grid;
  grid-template-columns: 1fr auto 1fr; /* Sol - Orta(Logo) - Sağ */
  align-items: center;
  padding: 30px 40px; /* Geniş ferah boşluk */
  border-bottom: 1px solid #f5f5f5; /* Altına ince çizgi */
}

.header-center {
  text-align: center;
}

.header-right {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 30px;
}

/* Mobil Uyumluluk */
@media (max-width: 768px) {
  .desktop-search {
    display: none; /* Mobilde arama çubuğunu gizle (ikon olabilir) */
  }
  .header-content {
    padding: 20px;
  }
  .top-announcement-bar {
    font-size: 10px; /* Mobilde yazı biraz küçülsün */
    padding: 10px 0;
  }
}
</style>