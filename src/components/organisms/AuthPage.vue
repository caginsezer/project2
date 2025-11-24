<script setup>
import { ref, watch } from 'vue'
import UnderlineInput from '../atoms/UnderlineInput.vue'
import BlackButton from '../atoms/BlackButton.vue'
import IconAtom from '../atoms/IconAtom.vue'
import girisGorseli from '@/assets/giris1.jpg'

// --- 1. PROPS (App.vue'dan gelen komutu dinler) ---
const props = defineProps({
  openingTab: {
    type: String,
    default: 'register' // Varsayılan olarak Kayıt Ol açık gelsin
  }
})

// --- 2. DURUM YÖNETİMİ ---
const activeTab = ref(props.openingTab) // Başlangıç tabı
const showPassword = ref(false) // Şifre göster/gizle durumu

// App.vue'dan menüye tıklanınca buradaki tabı güncelle
watch(() => props.openingTab, (newVal) => {
  activeTab.value = newVal
})

// --- 3. FORM VERİLERİ ---
const registerData = ref({
  name: '',
  surname: '',
  phone: '',
  email: '',
  password: '',
  birthDay: '',
  birthMonth: '',
  birthYear: '',
  gender: '',
  agreements: {
    kvkk: false,
    userAgreement: false,
    commercial: false
  }
})

const loginData = ref({
  email: '',
  password: ''
})

// Tarih verileri için döngüler
const days = Array.from({length: 31}, (_, i) => i + 1)
const months = ['Ocak', 'Şubat', 'Mart', 'Nisan', 'Mayıs', 'Haziran', 'Temmuz', 'Ağustos', 'Eylül', 'Ekim', 'Kasım', 'Aralık']
const years = Array.from({length: 80}, (_, i) => 2010 - i)

// Şifre Göster/Gizle Fonksiyonu
const togglePassword = () => {
  showPassword.value = !showPassword.value
}
</script>

<template>
  <div class="auth-container">
    
    <div class="form-section">
      
      <div class="tabs-header">
        <button 
          @click="activeTab = 'login'"
          :class="{ 'active': activeTab === 'login' }"
        >
          Giriş Yap
        </button>
        <span class="divider">|</span>
        <button 
          @click="activeTab = 'register'"
          :class="{ 'active': activeTab === 'register' }"
        >
          Kayıt Ol
        </button>
      </div>

      <div class="form-content">
        
        <div v-if="activeTab === 'register'" class="register-form fade-in">
          
          <div class="form-row">
            <div class="input-col">
              <label class="input-label">Ad</label>
              <UnderlineInput v-model="registerData.name" />
            </div>
            <div class="input-col">
              <label class="input-label">Soyad</label>
              <UnderlineInput v-model="registerData.surname" />
            </div>
          </div>

          <div class="form-row">
            <div class="input-col">
              <label class="input-label">Telefon Numarası</label>
              <UnderlineInput v-model="registerData.phone" placeholder="0(5__) __ __" />
            </div>
            <div class="input-col">
              <label class="input-label">E-posta Adresi</label>
              <UnderlineInput v-model="registerData.email" />
            </div>
          </div>

          <div class="form-row full-width relative">
            <div class="input-col" style="width: 100%;">
              <label class="input-label">Şifre</label>
              <UnderlineInput 
                :type="showPassword ? 'text' : 'password'" 
                v-model="registerData.password" 
              />
              <button class="eye-btn" @click="togglePassword">
                <IconAtom name="eye-off" style="width: 20px; color: #ccc;" />
              </button>
            </div>
          </div>

          <div class="form-row dates-gender-row">
            <div class="date-group">
              <label class="input-label">Doğum tarihi</label>
              <div class="select-row">
                <select v-model="registerData.birthDay" class="minimal-select">
                   <option value="" disabled selected>Seç...</option>
                   <option v-for="d in days" :key="d" :value="d">{{ d }}</option>
                </select>
                <select v-model="registerData.birthMonth" class="minimal-select">
                   <option value="" disabled selected>Seç...</option>
                   <option v-for="m in months" :key="m" :value="m">{{ m }}</option>
                </select>
                <select v-model="registerData.birthYear" class="minimal-select">
                   <option value="" disabled selected>Seç...</option>
                   <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
                </select>
              </div>
            </div>

            <div class="gender-group">
              <label class="input-label">Cinsiyet</label>
              <select v-model="registerData.gender" class="minimal-select full-select">
                <option value="" disabled selected>Seçiniz</option>
                <option value="kadin">Kadın</option>
                <option value="erkek">Erkek</option>
              </select>
            </div>
          </div>

          <div class="checkbox-container">
            <div class="checkbox-item">
              <input type="checkbox" id="kvkk" v-model="registerData.agreements.kvkk">
              <label for="kvkk">Üyelik Formu <a href="#">Aydınlatma Metni'ni</a> okudum.</label>
            </div>
            <div class="checkbox-item">
              <input type="checkbox" id="sozlesme" v-model="registerData.agreements.userAgreement">
              <label for="sozlesme"><a href="#">Kullanıcı Sözleşmesi'ni</a> okudum, kabul ediyorum.</label>
            </div>
            <div class="checkbox-item">
              <input type="checkbox" id="ticari" v-model="registerData.agreements.commercial">
              <label for="ticari">Tarafıma ticari elektronik ileti gönderilmesine ve bu kapsamda verilerimin işlenmesine <a href="#">açık rıza</a> veriyorum.</label>
            </div>
          </div>

          <div class="action-btn">
            <BlackButton text="Üye Ol" />
          </div>

        </div> 
        <div v-else class="login-form fade-in">
           <div class="form-row full-width">
             <div class="input-col" style="width: 100%;">
                <label class="input-label">E-posta</label>
                <UnderlineInput v-model="loginData.email" placeholder="E-posta Adresi" />
             </div>
           </div>
           
           <div class="form-row full-width relative">
             <div class="input-col" style="width: 100%;">
                <label class="input-label">Şifre</label>
                <UnderlineInput 
                  :type="showPassword ? 'text' : 'password'"
                  v-model="loginData.password" 
                  placeholder="Şifre" 
                />
                <button class="eye-btn" @click="togglePassword">
                  <IconAtom name="eye-off" style="width: 20px; color: #ccc;" />
                </button>
             </div>
           </div>
           
           <div class="forgot-pass">
             <a href="#">Şifremi Unuttum</a>
           </div>

           <br />
           <BlackButton text="Giriş Yap" />
        </div> 
        </div>
    </div>

    <div class="image-section">
      <img :src="girisGorseli" class="cover-image" alt="Occasion Kampanya" />
    </div>

  </div>
</template>

<style scoped>
/* --- ANA KONTEYNER --- */
.auth-container {
  display: flex;
  width: 100%;
  min-height: 850px; /* Form uzun olduğu için yükseklik verdik */
  background-color: white;
}

/* --- SOL FORM ALANI --- */
.form-section {
  width: 50%;
  padding: 60px 80px; /* Görseldeki geniş boşluklar */
  display: flex;
  flex-direction: column;
}

/* Tab Başlıkları */
.tabs-header {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 50px;
}

.tabs-header button {
  background: none;
  border: none;
  font-size: 16px;
  color: #999;
  cursor: pointer;
  padding-bottom: 5px;
  font-weight: 500;
  transition: color 0.3s;
}

.tabs-header button.active {
  color: #000;
  border-bottom: 2px solid #000;
}

.tabs-header .divider {
  color: #ddd;
  font-size: 20px;
  font-weight: 100;
}

/* --- GRID SİSTEMİ (FORM) --- */
.form-row {
  display: flex;
  gap: 30px; /* Inputlar arası boşluk */
  margin-bottom: 25px;
}

.input-col {
  flex: 1; /* Eşit genişlik */
  position: relative;
}

.input-label {
  font-size: 12px;
  color: #ccc;
  display: block;
  margin-bottom: 5px;
}

.full-width {
  width: 100%;
}

.relative {
  position: relative;
}

/* Göz İkonu Konumu */
.eye-btn {
  position: absolute;
  right: 0;
  bottom: 15px; /* Çizgiye yakın */
  background: none;
  border: none;
  cursor: pointer;
  z-index: 10;
}

/* --- TARİH VE CİNSİYET GRUBU --- */
.dates-gender-row {
  align-items: flex-end; /* Alt çizgi hizalaması */
}

.date-group { flex: 2; }
.gender-group { flex: 1; }

.select-row {
  display: flex;
  gap: 15px;
}

/* Özel Select Stili (Inputa benzesin diye) */
.minimal-select {
  width: 100%;
  border: none;
  border-bottom: 1px solid #e5e5e5;
  padding: 10px 0;
  background: white;
  font-size: 14px;
  color: #333;
  outline: none;
  cursor: pointer;
  border-radius: 0;
  /* Varsayılan oku kaldırıp custom ok eklenebilir, şimdilik sade */
}

.minimal-select:focus {
  border-bottom-color: black;
}

/* --- CHECKBOX ALANI --- */
.checkbox-container {
  margin-top: 30px;
  margin-bottom: 30px;
}

.checkbox-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-bottom: 12px;
}

.checkbox-item input[type="checkbox"] {
  margin-top: 3px;
  accent-color: black;
  cursor: pointer;
  width: 14px;
  height: 14px;
}

.checkbox-item label {
  font-size: 11px;
  color: #333;
  line-height: 1.4;
  cursor: pointer;
}

.checkbox-item a {
  color: #000;
  text-decoration: underline;
  font-weight: bold;
}

/* Buton ve Linkler */
.action-btn {
  margin-top: 20px;
}

.forgot-pass {
  text-align: right;
  margin-top: 10px;
}
.forgot-pass a {
  font-size: 11px;
  color: #999;
  text-decoration: underline;
}

/* --- SAĞ TARAF (RESİM) --- */
.image-section {
  width: 50%;
  background-color: #f4f4f4;
  position: relative;
}

.cover-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
  display: block;
}

/* --- ANİMASYON --- */
.fade-in {
  animation: fadeIn 0.4s ease;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

/* --- MOBİL UYUMLULUK --- */
@media (max-width: 1024px) {
  .auth-container { flex-direction: column; }
  .form-section, .image-section { width: 100%; padding: 40px; }
  .form-row { flex-direction: column; gap: 15px; }
  .image-section { height: 350px; order: -1; }
  .select-row { gap: 10px; }
}
</style>