# AtaWare

**Windows 10/11 için hafif, reklam ve telemetri içermeyen sistem izleme, fan kontrolü, optimizasyon ve birleşik kontrol merkezi.**

[![Sürüm](https://img.shields.io/github/v/release/atalayztrkk/AtaWare-Releases?label=s%C3%BCr%C3%BCm&color=ED6B0E&style=flat-square)](https://github.com/atalayztrkk/AtaWare-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-190D09?style=flat-square)](https://github.com/atalayztrkk/AtaWare-Releases/releases/latest)
[![Gizlilik](https://img.shields.io/badge/telemetri-SIFIR-5E9E75?style=flat-square)](#gizlilik-ve-güvenlik)
[![Lisans](https://img.shields.io/badge/lisans-Tüm%20Hakları%20Saklıdır-C94A38?style=flat-square)](LICENSE)

[İndir (Setup .exe)](https://github.com/atalayztrkk/AtaWare-Releases/releases/latest) · [Hata / Cihaz Bildir](https://github.com/atalayztrkk/AtaWare-Releases/issues/new) · [Değişiklik Notları](https://github.com/atalayztrkk/AtaWare-Releases/releases)

---

## Neden AtaWare?

- **Düşük RAM & CPU Tüketimi:** Pencereyi kapattığınızda `WebView2` arayüzü tamamen serbest bırakılır ve bellek kırpılır; uygulama sistem tepsisinde minimum kaynakla çalışır. Aktif bir fan eğrisi yoksa arka plan sensör sorguları da otomatik durur.
- **Sıfır Veri Toplama:** Hesap yok, bulut yok, analitik yok, arka planda hiçbir sunucuya veri gönderilmez.
- **Hepsi Tek Uygulamada:** Ekran parlaklığı/kontrastı, uygulama bazlı ses mikseri, Bluetooth/dongle pil takibi, fan kontrolü ve sistem optimizasyonu tek bir sistem tepsisi simgesinde birleşir.
- **Otomatik İmzalı Güncelleme:** Yeni sürümler `ed25519` kriptografik imzayla doğrulanır ve uygulama içinden tek tıkla güncellenir.

---

## Öne Çıkan Özellikler

### Ana Sayfa ve İzleme
- **Optimizasyon Performans Puanı (0–100):** Tek bakışta sisteminizin performans durumunu görün; karta tıklayarak doğrudan iyileştirme ekranına geçin.
- **Canlı Donanım Takibi:** CPU, GPU, RAM ve Depolama kullanımı, sıcaklıklar, frekanslar ve anlık disk okuma/yazma hızları.
- **Tek Tıkla RAM Önbelleği Temizleme:** Gereksiz bekleyen belleği güvenle boşaltın.
- **Bug ve Hata Bildirme:** İsterseniz kişisel veri içermeyen donanım özetiyle (CPU/GPU/RAM/sürüm) hata, performans sorunu, öneri veya desteklenmeyen cihaz (`VID/PID`) bildirin.

### Birleşik Sistem Tepsisi (`TrayPopup`)
Tek bir tepsi simgesinde 4 sekme:
- **Sistem:** Canlı CPU/GPU/RAM çubukları ve hızlı bellek temizleme.
- **Ekran:** Donanımsal **DDC/CI** parlaklık ve kontrast kontrolü, tek kaydırıcılı **Eşitle** modu ve DDC/CI desteklemeyen ekranlarda kullanıcı onaylı yazılımsal karartma.
- **Ses:** Çıkış cihazı değiştirme, ana ses ve uygulama bazlı ses mikseri / sessize alma.
- **Bluetooth & Kablosuz Pil:**
  - Standart Bluetooth cihazları (`DEVPKEY_Bluetooth_Battery`)
  - **Sony DualSense & DualSense Edge** (`USB` + `Bluetooth` HID raporu ve şarj durumu)
  - **Logitech Lightspeed / Unifying** (`HID++ 2.0`: `0x1004`, `0x1000`, `0x1F20` — ör. G733)
  - **Razer Kablosuz** (`VID_1532` CRC doğrulamalı pil ve şarj durumu)
  - **XInput Kablosuz Oyun Kolları** (Xbox, ZD Gaming, 8BitDo, GameSir, Flydigi vb.)

### Fan Kontrol
- Anakart/kasa (`LHM` / SuperIO) fanları için hazır profiller: **Otomatik**, **Sessiz**, **Dengeli**, **Performans**.
- Fareyle **sürüklenebilir çok noktalı fan eğrisi editörü**.
- **Özel fan adı**, 3 saniyelik **Test Et** darbesi, **kalıcı sıralama** ve **`0 RPM` boş kanal gizleme**.
- **Histerezis ve yumuşatma** (`°C`, hızlanma ve yavaşlama süreleri).
- **85°C+ %100 Güvenlik Kilidi** ve uygulama kapanışında otomatik BIOS varsayılanına dönüş.

### Optimizasyon
- Gerçek **RAM hızı (XMP/EXPO)**, **Windows Güç Planı**, **Oyun Modu**, **HAGS**, **Ekran Yenileme Hızı (Hz)** ve **Başlangıç Programları** denetimi.
- Ekran kartı markasına özel (**NVIDIA / AMD / Intel**) ve **BIOS** performans rehberleri.
- Güvenli, geri alınabilir Windows ayarlarını tek tıkla uygulayın; güvenlik özellikleri asla sessizce kapatılmaz.

### Bilgisayarım & Ağ Araçları
- **İşlemci / Ekran Kartı / Bellek / Depolama** detaylı donanım bilgileri, **S.M.A.R.T.** sağlık raporu, **Disk Hız Testi**, **Depolama Temizliği** ve paralel **Disk Analizörü**.
- **Ağ:** DNS yöneticisi (yedekli & ping testli), oyun sunucusu ping ölçümü ve **Hız Testi** + geçmişi.
- **İşlemler & Oturum Geçmişi:** Anlık kaynak tüketimi ve uygulama kullanım süreleri.

---

## Gizlilik ve Güvenlik

- **Veri Toplama Yok:** AtaWare hiçbir kişisel verinizi, dosya içeriğinizi, tarayıcı geçmişinizi veya sistem kaydınızı toplamaz, saklamaz ve dış sunuculara göndermez.
- **%100 Yerel Çalışma:** Tüm sensör, fan, ekran, ses ve ayar verileri yalnızca kendi bilgisayarınızda işlenir.
- **İnternet Erişimi:** Yalnızca sizin başlattığınız hız/ping testlerinde, güncelleme kontrolünde ve dış tarayıcıda açtığınız hata bildirim bağlantılarında kullanılır.
- **İmzalı Güncellemeler:** Her yeni sürüm `ed25519` anahtarıyla doğrulanır; doğrulanmayan hiçbir paket kurulmaz.

---

## Kurulum

1. [Son Sürüm (Releases)](https://github.com/atalayztrkk/AtaWare-Releases/releases/latest) sayfasından **`AtaWare_1.0.0_x64-setup.exe`** dosyasını indirin.
2. Kurulum sihirbazını çalıştırın ve **Yönetici (Administrator)** iznini onaylayın *(donanım sensörleri, fan kontrolü ve güç/HAGS ayarları için gereklidir)*.
3. **Windows SmartScreen Notu:** Uygulama bireysel geliştirici ürünü olduğundan henüz ücretli kod imzalama sertifikası (EV Code Signing) içermez. İlk açılışta SmartScreen uyarısı çıkarsa **"Ek bilgi → Yine de çalıştır"** seçeneğini kullanabilirsiniz.

### Sistem Gereksinimleri
- Windows 10 veya Windows 11 (64-bit)
- Yönetici hesabı
- *Not:* Ekran kartı fanları güvenlik amacıyla tamamen sürücü/BIOS kontrolünde bırakılır.

---

## Geri Bildirim ve Cihaz Desteği

Bir hata gördüyseniz, öneriniz varsa veya kablosuz kulaklık/gamepad piliniz görünmüyorsa:
- Uygulama içindeki **Ana Sayfa → Bug ve Hata Bildirme** butonunu kullanın *(yeni cihaz eklememiz için **`Cihaz / Pil`** türünü seçip marka/model ve varsa `VID/PID` kodunu yazmanız yeterlidir)*.
- Doğrudan **[GitHub Issues](https://github.com/atalayztrkk/AtaWare-Releases/issues/new)** üzerinden de yazabilirsiniz.

---

## Lisans

**Copyright © 2026 AtaWare — Tüm Hakları Saklıdır (All Rights Reserved).**  
Bu yazılımın izinsiz kopyalanması, değiştirilmesi, yeniden dağıtılması veya ticari amaçla kullanılması yasaktır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
