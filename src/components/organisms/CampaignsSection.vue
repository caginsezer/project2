<script setup>
// --- GÖRSEL YÜKLEME ---
const getImageUrl = (name) => {
  return new URL(`../../assets/${name}.jpg`, import.meta.url).href
}

// Kampanya verileri
const campaigns = [
  { id: 1, imageName: 'kampanya1', alt: 'Online Özel Markalar' },
  { id: 2, imageName: 'kampanya2', alt: 'Mobil Uygulamaya Özel' },
  { id: 3, imageName: 'kampanya3', alt: 'Ayakkabı Koleksiyonu' }
]
</script>

<template>
  <section class="campaigns-container">
    <div class="campaigns-grid">
      
      <div 
        v-for="campaign in campaigns" 
        :key="campaign.id" 
        class="campaign-card"
      >
        <a href="#" class="campaign-link">
          <img 
            :src="getImageUrl(campaign.imageName)" 
            :alt="campaign.alt" 
            class="campaign-img" 
          />
          <div class="hover-overlay"></div>
        </a>
      </div>

    </div>
  </section>
</template>

<style scoped>
.campaigns-container {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px;
}

/* Grid Yapısı */
.campaigns-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px; /* BOŞLUK KÜÇÜLTÜLDÜ (20px -> 10px) */
}

/* Kart Tasarımı */
.campaign-card {
  position: relative;
  overflow: hidden;
  cursor: pointer;
  border-radius: 2px;
}

.campaign-link {
  display: block;
  width: 100%;
  height: 100%;
}

.campaign-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

/* Hover Efektleri */
.campaign-card:hover .campaign-img {
  transform: scale(1.03);
}

.hover-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0);
  transition: background-color 0.3s;
}

.campaign-card:hover .hover-overlay {
  background-color: rgba(0, 0, 0, 0.05);
}

/* Mobil Uyumluluk */
@media (max-width: 900px) {
  .campaigns-grid {
    grid-template-columns: 1fr;
    gap: 10px;
  }
}
</style>