<script setup>
import { ref } from 'vue'
import UnderlineInput from '../atoms/UnderlineInput.vue'
import BlackButton from '../atoms/BlackButton.vue'

// --- KULLANICI BİLGİLERİ ---
const userData = ref({
  name: 'Çağın',
  surname: 'Sezer',
  phone: '05511835582', // Görseldeki numara
  email: 'caginsezer@gmail.com',
  birthDay: '31',
  birthMonth: 'Ekim',
  birthYear: '2004',
  gender: 'Erkek'
})

// --- İLETİŞİM AYARLARI ---
const settings = ref({
  email: false,
  sms: false,
  call: false
})

// Tarih seçenekleri
const days = Array.from({length: 31}, (_, i) => i + 1)
const months = ['Ocak', 'Şubat', 'Mart', 'Nisan', 'Mayıs', 'Haziran', 'Temmuz', 'Ağustos', 'Eylül', 'Ekim', 'Kasım', 'Aralık']
const years = Array.from({length: 80}, (_, i) => 2010 - i)

// Sol Menü Linkleri
const menuLinks = [
  { text: 'Hesabım & İletişim Ayarları', active: true },
  { text: 'Siparişlerim', active: false },
  { text: 'Adres Bilgilerim', active: false },
  { text: 'Şifre Değiştir', active: false },
  { text: 'Favorilerim', active: false },
  { text: 'Kuponlarım', active: false },
  { text: 'Bize Ulaşın', active: false },
  { text: 'Sıkça Sorulan Sorular', active: false },
  { text: 'Çıkış Yap', active: false }
]
</script>

<template>
  <div class="account-container">
    
    <aside class="sidebar-column">
      <div class="greeting">
        <span class="hello-text">Merhaba</span>
        <h2 class="user-name">{{ userData.name }} {{ userData.surname }}</h2>
      </div>

      <ul class="nav-list">
        <li v-for="(link, i) in menuLinks" :key="i">
          <a href="#" :class="{ active: link.active }">{{ link.text }}</a>
        </li>
      </ul>
    </aside>

    <div class="vertical-divider"></div>

    <section class="personal-info-column">
      <h2 class="section-title">Kişisel Bilgilerim</h2>

      <div class="form-grid">
        <div class="input-group">
          <label>Ad</label>
          <UnderlineInput v-model="userData.name" />
        </div>

        <div class="input-group">
          <label>Soyad</label>
          <UnderlineInput v-model="userData.surname" />
        </div>

        <div class="input-group">
          <label>Telefon numarası</label>
          <div class="disabled-input">{{ userData.phone }}</div>
        </div>

        <div class="input-group">
          <label>Email adresi</label>
          <UnderlineInput v-model="userData.email" />
        </div>

        <div class="input-group date-group">
          <label>Doğum tarihi</label>
          <div class="select-row">
            <div class="custom-select">
              <select v-model="userData.birthDay">
                <option v-for="d in days" :key="d" :value="d">{{ d }}</option>
              </select>
              <span class="arrow">∨</span>
            </div>
            <div class="custom-select">
              <select v-model="userData.birthMonth">
                <option v-for="m in months" :key="m" :value="m">{{ m }}</option>
              </select>
              <span class="arrow">∨</span>
            </div>
            <div class="custom-select">
              <select v-model="userData.birthYear">
                <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
              </select>
              <span class="arrow">∨</span>
            </div>
          </div>
        </div>

        <div class="input-group">
          <label>Cinsiyet</label>
          <div class="custom-select full-width">
            <select v-model="userData.gender">
              <option>Erkek</option>
              <option>Kadın</option>
            </select>
            <span class="arrow">∨</span>
          </div>
        </div>
      </div>

      <div class="save-btn">
        <BlackButton text="Bilgileri Kaydet" />
      </div>
    </section>

    <div class="vertical-divider"></div>

    <section class="settings-column">
      <h2 class="section-title">İletişim Ayarları</h2>
      <p class="settings-desc">Kampanyalarımızdan hangi yolla haberdar olmak istersiniz?</p>

      <div class="checkbox-group">
        <div class="checkbox-item">
          <input type="checkbox" id="mail-opt" v-model="settings.email">
          <label for="mail-opt">(Kayıtlı e-mailiniz: {{ userData.email }}) ile mail almaya devam edersiniz.</label>
        </div>

        <div class="checkbox-item">
          <input type="checkbox" id="sms-opt" v-model="settings.sms">
          <label for="sms-opt">(Kayıtlı telefon numaranız: {{ userData.phone }}) ile SMS almaya devam edersiniz</label>
        </div>

        <div class="checkbox-item">
          <input type="checkbox" id="call-opt" v-model="settings.call">
          <label for="call-opt">(Kayıtlı telefon numaranız: {{ userData.phone }}) ile Arama almaya devam edersiniz</label>
        </div>
      </div>

      <p class="info-text">
        Kampanya için e-posta almasanız bile sipariş ve üyelik ayarları ile alakalı e-posta almaya devam edersiniz.
      </p>

      <div class="save-btn">
        <BlackButton text="İletişim Ayarlarını Kaydet" />
      </div>
    </section>

  </div>
</template>

<style scoped>
.account-container {
  display: flex;
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px;
  background-color: white;
  min-height: 600px;
}

/* --- DİKEY AYIRICI ÇİZGİ --- */
.vertical-divider {
  width: 1px;
  background-color: #e5e5e5;
  margin: 0 40px;
}

/* --- 1. SOL SÜTUN --- */
.sidebar-column {
  width: 250px;
  flex-shrink: 0;
}

.greeting { margin-bottom: 40px; }
.hello-text { font-size: 14px; color: #333; display: block; margin-bottom: 5px; }
.user-name { font-size: 22px; font-weight: bold; color: #000; margin: 0; }

.nav-list { list-style: none; padding: 0; margin: 0; }
.nav-list li { margin-bottom: 18px; }
.nav-list a {
  text-decoration: none;
  color: #333;
  font-size: 14px;
  transition: color 0.2s;
}
.nav-list a:hover { color: #000; }
.nav-list a.active { font-weight: bold; text-decoration: underline; color: #000; }

/* --- 2. ORTA SÜTUN --- */
.personal-info-column {
  flex: 1;
  max-width: 500px; /* Form çok yayılmasın */
}

.section-title {
  font-size: 20px;
  font-weight: bold;
  color: #000;
  margin-bottom: 30px;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px 20px;
  margin-bottom: 40px;
}

.input-group label {
  display: block;
  font-size: 12px;
  color: #ccc; /* Görseldeki gri renk */
  font-weight: bold;
  margin-bottom: 5px;
}

/* Disabled Input Görünümü */
.disabled-input {
  background-color: #f4f4f4;
  padding: 10px;
  font-size: 14px;
  color: #999;
  border-bottom: 1px solid #e5e5e5;
}

/* Select Yapıları */
.date-group { grid-column: span 1; } /* Tarih alanı */
.select-row { display: flex; gap: 10px; }

.custom-select {
  position: relative;
  flex: 1;
  border-bottom: 1px solid #e5e5e5;
}
.custom-select.full-width { width: 100%; }

.custom-select select {
  width: 100%;
  padding: 8px 0;
  border: none;
  background: transparent;
  appearance: none;
  font-size: 14px;
  cursor: pointer;
}

.custom-select .arrow {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  font-size: 10px;
  pointer-events: none;
}

.save-btn {
  width: 200px; /* Buton genişliği */
}

/* --- 3. SAĞ SÜTUN --- */
.settings-column {
  flex: 1;
  max-width: 400px;
}

.settings-desc {
  font-size: 14px;
  color: #333;
  margin-bottom: 20px;
}

.checkbox-group { margin-bottom: 30px; }

.checkbox-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-bottom: 15px;
}

.checkbox-item input {
  margin-top: 4px;
  width: 16px;
  height: 16px;
  accent-color: black;
  cursor: pointer;
}

.checkbox-item label {
  font-size: 12px;
  color: #333;
  line-height: 1.4;
  cursor: pointer;
}

.info-text {
  font-size: 12px;
  color: #333;
  margin-bottom: 30px;
  line-height: 1.4;
}

/* Mobil Uyum */
@media (max-width: 1024px) {
  .account-container { flex-direction: column; }
  .vertical-divider { 
    width: 100%; height: 1px; margin: 30px 0; 
  }
  .sidebar-column, .personal-info-column, .settings-column {
    width: 100%; max-width: 100%;
  }
}
</style>