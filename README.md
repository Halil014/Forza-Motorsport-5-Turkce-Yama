
# Forza Motorsport 5 Türkçe Yama

**Forza Motorsport 5** (`Forza_1.0.0.20_x64`) için hazırlanmış kapsamlı Türkçe yerelleştirme paketi.  
Oyun içi tüm menüler, sürüş yardımları, kariyer, modifiye, ince ayar (tuning) rehberleri, 48 otomobil üreticisinin tarihçesi ve 49 Top Gear / Digital Stig / kariyer video altyazısı Türkçeleştirilmiştir.

<img width="1917" height="1078" alt="Ekran görüntüsü 2026-12-20 203043" src="https://github.com/user-attachments/assets/3624ba9b-d546-4c7b-b02b-e2cf5dff73aa" />
<img width="1917" height="1078" alt="Ekran görüntüsü 2026-12-20 203123" src="https://github.com/user-attachments/assets/95239c21-d114-4710-939e-c2b8165a4bd9" />


## Öne Çıkan Özellikler

- **Tam Kapsamlı Çeviri:** 92 `.str` dil dosyası (hem `EN.zip` hem `GB.zip`) — menüler, HUD, kariyer, pistler, modifiye, ince ayar rehberleri, rozet/unvanlar, çok oyunculu lobi, vitrin, açık artırma ve tasarım (livery) editörü.
- **49 Video ve Seslendirme Altyazısı:** Jeremy Clarkson, Richard Hammond, James May ve Digital Stig anlatımlarının tamamı Türkçe altyazılı (`EN` + `GB`).
- **48 Marka Tarihçesi:** Araç üreticilerinin detaylı geçmiş metinleri Türkçeye uyarlanmıştır. *(Marka, araç ve parça üreticisi özel adları orijinal haliyle korunmuştur.)*
- **Orijinal Tasarımı Koruyan Yerli Türkçe Fontlar:** Dışarıdan farklı bir font koymak yerine oyunun kendi vektör fontlarına (`EurostileMNExtended`, `HelveticaNeueLTPro-MdEx`, `lte51250`, `Corbel` ve HUD fontu `EurosMNExt_HUD`) eksik Türkçe karakterler (`Ğ ğ İ ı Ş ş`) ve kerning çiftleri doğrudan enjekte edilmiştir.
- **Güvenli Kurulum ve Tek Tıkla Kaldırma:**
  - Kurulum öncesi değişecek tüm orijinal dosyaları **SHA-256 doğrulamasıyla** `Mount\_FM5_TR_Orijinal_Yedek\` klasörüne yedekler ve yedeklerin üzerine asla yazmaz.
  - `zipmanifest.xml` dosyasındaki arşiv dizin bilgilerini (`dirstart`, `dirsize`, `direntries`) canlı olarak günceller ve doğrular.
  - `Kurulum.exe` sıfır bağımlılıkla çalışır (Python veya ek kurulum gerekmez).

## Uyumluluk

| Bilgi | Detay |
|---|---|
| **Oyun Sürümü** | `Forza_1.0.0.20_x64__8wekyb3d8bbwe` |
| **Platform / Ortam** | Azimuth / XWine1 / WinDurango / Xbox One |
| **Oyun Dili** | İngilizce (`EN` veya `GB`) seçili olmalıdır |
| **Yama Sürümü** | `v1.0` |

## Paket İçeriği

```text
FM5_Turkce_Yama/
├── Kurulum.exe             # Grafik arayüzlü kurulum, doğrulama ve kaldırma aracı
├── Kurulum.bat             # Başlatıcı / konsol modu yedek kurulum betiği
├── BENI_OKU.txt            # Kurulum rehberi
├── patch_manifest.json     # SHA-256 bütünlük ve doğrulama bilgileri
└── Mount/
    └── media/
        ├── stringtables/
        │   ├── EN.zip
        │   └── GB.zip
        └── ui/
            ├── Fonts.zip
            └── videos/
                └── Subtitles.zip
```

## Kurulum

1. **Releases** sayfasından güncel yama arşivini indirin ve bir klasöre çıkartın.
2. `Kurulum.exe` (veya `Kurulum.bat`) dosyasını çalıştırın.
3. Oyun klasörünüz (`Mount` klasörünü içeren dizin) otomatik algılanmazsa **Klasör Seç...** ile seçin.
4. **TÜRKÇE YAMAYI KUR** butonuna tıklayın.
   - Araç önce orijinal dosyaları yedekler, ardından yamalı arşivleri kopyalar, `zipmanifest.xml` dosyasını günceller ve bütünlük doğrulaması yapar.
5. Oyunu İngilizce (`EN` veya `GB`) dilinde başlatın.

> **Önemli Not (Manuel Kopyalama Hakkında):**  
> Forza Motorsport 5 tüm `.zip` arşivlerinin boyut ve merkezi dizin ofsetlerini `Mount\media\zipmanifest.xml` üzerinden doğrular. Yalnızca `Mount` klasörünü elle oyunun üzerine kopyalamak oyunu açılışta durdurabilir. Kurulumu mutlaka `Kurulum.exe` veya `Kurulum.bat` ile yapın.

## Kaldırma (Orijinale Döndürme)

1. `Kurulum.exe` aracını açın.
2. **ORİJİNALE DÖNDÜR (KALDIR)** butonuna basın.
3. `Mount\_FM5_TR_Orijinal_Yedek\` içindeki orijinal dosyalar SHA-256 doğrulamasıyla %100 geri yüklenir.

## Yedeklenen Orijinal Dosyalar

```text
Mount\media\stringtables\EN.zip
Mount\media\stringtables\GB.zip
Mount\media\ui\Fonts.zip
Mount\media\ui\videos\Subtitles.zip
Mount\media\zipmanifest.xml
```

## Bilinen Notlar

- Yarış araları ve menü rehberinin kendi seslendirmelerinde (`VO_UI_EN.bank`) oyunun orijinalinde altyazı desteği bulunmamaktadır. Top Gear, Digital Stig ve sınıf/kariyer tanıtım videolarının tamamı Türkçe altyazılıdır.

## Geri Bildirim

Gözünüze çarpan bir çeviri hatası, taşma veya teknik sorun olursa **Issues** sekmesinden bildirebilirsiniz.

## Emeği Geçenler

- **Çeviri, Font & Kurulum Aracı:** Halil Çelik ([Halil014](https://github.com/Halil014))

---

*Forza Motorsport 5 ve ilgili tüm ticari markalar Microsoft Corporation ve Turn 10 Studios'a aittir. Bu proje hayran yapımı, kâr amacı gütmeyen bir Türkçe yerelleştirme çalışmasıdır.*
