# YILDIZLARARASI

Dikey, mobil, 3D futbol oyunu. Penaltı, frikik, kuşbakışı pas ve online 1v1 arenalar.

- **Oyun:** `public/index.html` (tek dosya, Three.js)
- **Giriş:** Google ile (Firebase Authentication)
- **Jetonlar:** Firestore, `users/{uid}`
- **Canlı eşleşme:** Realtime Database (`queue`, `invites`, `matches`)
- **Yayın:** Firebase Hosting. `main` dalına her push'ta GitHub Actions otomatik yayınlar.

Firebase ayarlanmadan da oyun açılır: o durumda "çevrimdışı" modda çalışır, rakip olarak bot gelir.

---

## Kurulum (bir kere yapılır)

### 1. Firebase projesi
1. https://console.firebase.google.com adresine git, **Proje ekle**'ye bas, adını yaz (örnek: `yildizlararasi`). Google Analytics'i kapatabilirsin.
2. Proje ana sayfasında **</>** (Web) simgesine bas, uygulamaya bir ad ver ve **Kaydet**'e bas.
3. Çıkan `firebaseConfig` bilgilerini kopyala ve `public/firebase-config.js` dosyasındaki ilgili yerlere yapıştır.

### 2. Google ile giriş
**Build → Authentication → Başlayın → Sign-in method → Google**'ı etkinleştir, destek e-postanı seç, kaydet.

### 3. Firestore (jetonlar)
1. **Build → Firestore Database → Veritabanı oluştur**: konum `europe-west` (eur3), "production mode".
2. **Kurallar** sekmesine `firestore.rules` dosyasının içeriğini yapıştır, **Yayınla**'ya bas.

### 4. Realtime Database (eşleşme)
1. **Build → Realtime Database → Veritabanı oluştur**: konum Belçika (`europe-west1`), "locked mode".
2. Sayfanın üstündeki adresi (`https://...firebasedatabase.app`) `firebase-config.js` dosyasında `databaseURL` alanına yaz.
3. **Kurallar** sekmesine `database.rules.json` dosyasının içeriğini yapıştır, **Yayınla**'ya bas.

### 5. Proje kimliği
`.firebaserc` dosyasındaki `PROJE-ID` yazan yere kendi proje kimliğini yaz. Kimliği **Proje ayarları → Genel → Proje kimliği** kısmında bulabilirsin.

### 6. GitHub
1. https://github.com/new adresinden yeni bir depo oluştur (örnek: `yildizlararasi`).
2. Bu klasördeki her şeyi depoya yükle. Telefondan **Add file → Upload files** ile yükleyebilirsin. `.github` klasörü gizli olduğu için onu ayrıca **Create new file** ile, `.github/workflows/firebase-hosting.yml` yolunu yazarak oluştur.

### 7. Otomatik yayın (GitHub → Firebase)
1. Firebase'de **Proje ayarları → Hizmet hesapları → Yeni özel anahtar oluştur**'a bas. Bir JSON dosyası iner.
2. GitHub'da deponun **Settings → Secrets and variables → Actions → New repository secret** kısmına git:
   - Ad: `FIREBASE_SERVICE_ACCOUNT`
   - Değer: JSON dosyasının **tüm içeriği**
3. Depoda herhangi bir değişikliği `main` dalına gönder. **Actions** sekmesinde yayının çalıştığını görürsün.

Oyunun adresi: **https://PROJE-ID.web.app**

iPhone'da Safari ile bu adresi aç, **Paylaş → Ana Ekrana Ekle**'ye bas. Oyun tam ekran, uygulama gibi açılır.

---

## Bilgisayardan (isteğe bağlı)
```bash
npm i -g firebase-tools
firebase login
firebase deploy        # hosting + kurallar birlikte
```

## Notlar
- Jeton hesabı oyuncunun kendi cihazında yapılıyor. Büyüyen ya da para kazandıran bir oyunda, hileye karşı maç sonucu ve jeton işlemleri sunucuya (Cloud Functions) taşınmalı.
- Direk sesi: "Oculus Audio Pack 01", Oculus VR, LLC, CC BY 4.0
