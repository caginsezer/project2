<script setup>
import LogoAtom from '../atoms/LogoAtom.vue'
import IconAtom from '../atoms/IconAtom.vue'
import FooterColumn from '../molecules/FooterColumn.vue'

// QR Kodunu import ediyoruz
const getQrImage = () => {
  return new URL(`../../assets/qr.jpg`, import.meta.url).href
}

// Footer Link Verileri (Aynen Korundu)
const columns = [
  {
    title: 'MÜŞTERİ İLİŞKİLERİ',
    links: [
      'Bize Ulaşın', 'Sıkça Sorulan Sorular', 'İade ve İptal Politikası', 
      'Kampanya Bilgilendirme', 'Kullanım Şartları', 'Aydınlatma Metni', 
      'Site Haritası', 'Sipariş Takip', 'İşlem Rehberi'
    ]
  },
  {
    title: 'KURUMSAL',
    links: ['Hakkımızda', 'Mağazalarımız', 'Sanal Çadır', 'Bilgi Toplum Hizmetleri', 'Çerez Ayarları']
  },
  {
    title: 'KADIN KATEGORİLER',
    links: [
      'Outlet Kadın Polo', 'Outlet Kadın T-Shirt & Bluz', 'Outlet Kadın Gömlek', 
      'Outlet Kadın Sweatshirt', 'Outlet Kadın Yelek', 'Outlet Kadın Elbise', 
      'Outlet Kadın Mont & Ceket', 'Outlet Kadın Spor Ayakkabı & Sneaker', 
      'Outlet Kadın Ayakkabı', 'Outlet Kadın Çanta & Cüzdan'
    ]
  },
  {
    title: 'GRUP MARKALAR',
    links: [
      'FashFed', 'Lacoste', 'GANT', 'Nautica', 'SuperStep', 'SuperKids', 
      'Converse', 'Intersport', 'UNITED4', 'Sanal Çadır', 'The Kooples'
    ]
  },
  {
    title: 'ERKEK KATEGORİLER',
    links: [
      'Outlet Erkek Polo', 'Outlet Erkek T-Shirt', 'Outlet Erkek Gömlek', 
      'Outlet Erkek Sweatshirt', 'Outlet Erkek Eşofman', 'Outlet Erkek Yelek', 
      'Outlet Erkek Mont & Ceket', 'Outlet Erkek İç Giyim', 
      'Outlet Erkek Spor Ayakkabı & Sneaker', 'Outlet Erkek Terlik & Sandalet'
    ]
  }
]
</script>

<template>
  <footer class="footer">
    <div class="footer-container">
      
      <div class="brand-section">
        <div class="footer-logo">
          <LogoAtom />
        </div>
        
        <div class="contact-text">
          <span>Müşteri İlişkileri</span>
          <span class="phone">0 850 800 01 20</span>
        </div>

        <div class="social-icons">
          <a href="#" class="social-box"><IconAtom name="instagram" /></a>
          <a href="#" class="social-box"><IconAtom name="facebook" /></a>
          <a href="#" class="social-box"><IconAtom name="twitter" /></a>
        </div>

        <div class="qr-wrapper">
           <img :src="getQrImage()" alt="ETBIS QR Kod" />
           <p class="etbis-text">ETBİS'e Kayıtlıdır.</p>
        </div>
      </div>

      <div class="links-section">
        <FooterColumn 
          v-for="(col, index) in columns" 
          :key="index" 
          :title="col.title" 
          :links="col.links" 
        />
      </div>

    </div>

    <div class="copyright-row">
      <div class="copyright-text">
        Occasion bir EREN PERAKENDE markasıdır. © Eren Holding
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: #f5f5f5;
  padding: 60px 40px 30px;
  color: #333;
  font-family: 'Arial', sans-serif;
}

.footer-container {
  display: flex;
  max-width: 1400px;
  margin: 0 auto;
  gap: 60px;
}

/* --- SOL BÖLÜM --- */
.brand-section {
  width: 300px; 
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.contact-text {
  font-size: 14px;
  color: #000;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.contact-text .phone {
  font-weight: bold;
}

.social-icons {
  display: flex;
  gap: 10px;
}

/* KARE SOSYAL İKON KAPSAYICISI */
.social-box {
  width: 30px;
  height: 30px;
  background-color: #333;
  border-radius: 4px; 
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}

.social-box:hover {
  background-color: black;
}

/* Not: İkonun rengini artık IconAtom içindeki fill="white" hallediyor */
.social-box :deep(svg) {
  width: 15px;
  height: 15px;
}


.qr-wrapper {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 5px;
}
.qr-wrapper img {
  width: 80px;
  height: auto;
  display: block;
}
.etbis-text {
  font-size: 10px;
  color: #d31e1e;
  font-weight: bold;
}

/* --- SAĞ BÖLÜM (LİNKLER) --- */
.links-section {
  flex-grow: 1;
  grid-template-columns: repeat(5, minmax(130px, 1fr)); 
  display: grid;
  gap: 20px 10px;
}

/* --- ALT COPYRIGHT --- */
.copyright-row {
  margin-top: 60px;
  text-align: right;
}
.copyright-text {
  font-size: 11px;
  color: #666;
}

/* Mobil Uyum */
@media (max-width: 1024px) {
  .footer-container {
    flex-direction: column;
    gap: 30px;
  }
  .links-section {
    grid-template-columns: repeat(2, 1fr);
  }
  .brand-section {
    width: 100%;
  }
  .copyright-row {
    text-align: center;
  }
}
</style>