<img src="icons/icon-192.png" alt="" width="80" align="right">

# Harçlık

Ay başı ve ay ortası gelen harçlığı bir sonrakine kadar idare etmek için bütçe uygulaması. iPhone'da
ana ekrana eklenir, internetsiz çalışır, veriler telefondan çıkmaz.

**[Uygulamayı aç](https://goktugkodakci.github.io/harclik/)** · iPhone'da Safari ile aç → Paylaş → Ana Ekrana Ekle

*Harçlık is a budgeting app for people who live from one allowance to the next. You set aside what you
have to spend, and it shows how much is left for fun. It is an offline-first PWA in plain JavaScript
with no dependencies; the interface is in Turkish.*

| Özet | Geçmiş | Hızlı giriş |
|---|---|---|
| ![Keyif için kalan para, sonraki harçlığa kalan gün ve gerekli bölümler](docs/ekran/ozet.jpg) | ![Bir dönemin harcama dağılımı ve bölümlerin durumu](docs/ekran/gecmis.jpg) | ![Tutar tuşları ve bölüm seçimiyle harcama girişi](docs/ekran/kayit.jpg) |

## Neden

Harçlık alınca asıl soru "kaç param var" değil, "yemek ve ulaşımı ayırınca bana ne kalıyor". Uygulama
gerekli harcamaları baştan ayırır ve ana ekranda tek bir sayı gösterir: keyif için kalan.

## Özellikler

- **Gerekli bölümler:** Yemek, ulaşım, telefon gibi bölümleri ve tutarlarını kendin yazarsın. Plan bir
  sonraki döneme kendiliğinden geçer. Bir bölüm planını aşarsa fark keyif parasından düşer.
- **Hızlı giriş:** + → tutar → bölüm → Kaydet. Ana ekranda bir bölüme dokunmak da o bölüme harcama ekler.
- **Harçlık günleri:** Ayda 1 ile 4 arası gün, her biri kendi tutarıyla. Günü gelince harçlık kendiliğinden
  eklenir; geç ya da farklı geldiyse Geçmiş'ten düzeltilir.
- **Devir:** Artan ya da eksiye düşen para sonraki döneme geçer. Ayarlar'dan kapatılabilir.
- **Geçmiş:** Dönem dönem gezinme, bölümlere göre dağılım, günlük liste.
- **Yedek:** Tüm veri tek dosya olarak alınır ve başka telefona yüklenir.

## Kurulum

iOS 15.4 veya üstü gerekir.

1. iPhone'da [uygulamayı](https://goktugkodakci.github.io/harclik/) **Safari** ile aç.
2. **Paylaş** → **Ana Ekrana Ekle**.

Hesap ve sunucu yok; her şey telefonun tarayıcı deposunda durur. Uygulamayı ana ekrandan silmek verileri
de siler, o yüzden arada **Ayarlar → Yedek al** ile dosyayı Dosyalar'a ya da iCloud Drive'a kaydet.

## Geliştirme

Node 20 veya üstü yeterli. Bağımlılık olmadığı için `npm install` gerekmez.

```bash
git clone https://github.com/goktugkodakci/harclik.git
cd harclik
npm start                  # http://localhost:8080
npm test                   # birim testleri
node tools/make-icons.js   # simgeleri yeniden üretir
```

`npm start` aynı Wi-Fi'deki telefonun açabileceği adresi de yazar. O adreste çevrimdışı mod çalışmaz,
çünkü service worker HTTPS ister.

| Klasör | |
|---|---|
| `js/core/` | hesaplamalar, tarih ve para işlemleri, kayıt; arayüzden bağımsız |
| `js/ui/` | ekranlar ve bileşenler |
| `tests/` | `js/core/`, yerel sunucu ve PWA dosya listesi için testler |
| `docs/` | [ilk tasarım](docs/tasarim.md) ve [keyif parasının hesabı](docs/keyif-parasi.md) |

Yayın GitHub Pages'ten, `main` dalının kökünden yapılır. Bir dosya değişince `sw.js` içindeki `VERSION`
artırılmalı, yoksa telefonlar eski kopyayı açar. Yeni dosyalar `ASSETS` listesine de eklenmeli; testler
eksik kalanı yakalar.
