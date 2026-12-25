<img src="icons/icon-192.png" alt="" width="80" align="right">

# Harçlık

Harçlığı bir sonrakine kadar yetirmek için küçük bir bütçe uygulaması. iPhone'da ana ekrana ekliyorsun,
internetsiz çalışıyor, yazdıkların telefondan çıkmıyor.

**[Uygulamayı aç](https://goktugkodakci.github.io/harclik/)** · iPhone'da Safari ile aç → Paylaş → Ana Ekrana Ekle

*Harçlık is a small budgeting app for making your allowance last until the next one. You set aside what you
have to spend and it shows what's left for fun. It works offline, has no dependencies and is written in
plain JavaScript. The interface is in Turkish.*

| Özet | Geçmiş | Hızlı giriş |
|---|---|---|
| ![Keyif için kalan para, sonraki harçlığa kalan gün ve gerekli bölümler](docs/ekran/ozet.jpg) | ![Bir dönemin harcama dağılımı ve bölümlerin durumu](docs/ekran/gecmis.jpg) | ![Tutar tuşları ve bölüm seçimiyle harcama girişi](docs/ekran/kayit.jpg) |

## Neden

Harçlık yatınca insanın merak ettiği şey yemek ve yol parasını ayırınca geriye ne kaldığı. Uygulama
gerekli harcamaları baştan ayırıyor ve ana ekranda tek bir sayı gösteriyor: keyif için kalan para.

## Neler yapıyor

- Yemek, ulaşım, telefon gibi gerekli bölümleri ve tutarlarını sen yazıyorsun. Plan sonraki döneme
  kendiliğinden geçiyor. Bir bölümde planı aşarsan fark keyif parasından düşüyor.
- Harcama girmek kısa sürüyor: +, tutar, bölüm, Kaydet. Ana ekranda bir bölüme dokunarak da girebiliyorsun.
- Harçlık ayda 1 ile 4 kez gelebilir ve her birinin tutarı ayrı olabilir. Günü gelince kendiliğinden
  ekleniyor. Geç ya da farklı geldiyse Geçmiş'ten düzeltiyorsun.
- Artan para sonraki döneme geçiyor, eksiye düştüysen o da geçiyor. İstemezsen Ayarlar'dan kapat.
- Geçmiş'te eski dönemlere dönüp paranın hangi bölüme gittiğine gün gün bakabiliyorsun.
- Bütün veriyi tek dosya olarak yedekleyip başka telefona yükleyebiliyorsun.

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
