# 📚 Kitap Gezginleri

**Kitap Gezginleri**, roman, şiir ve tiyatro eserlerini tanıtan statik bir kitap tanıtım web sitesidir. HTML, CSS ve Bootstrap 4 ile hazırlanmıştır; mobil, tablet ve masaüstü ekranlara uyumlu (responsive) bir tasarıma sahiptir.

🔗 **Canlı site:** https://zeynep-kucukyilmaz.github.io/Web-Proje/

## ✨ Özellikler

- **Ana sayfa:** Bootstrap carousel ile resim galerisi ve kategori kartları (bilim kurgu, tragedya, dünya klasikleri, psikoloji, sosyoloji, edebiyat)
- **Duyarlı menü:** Küçük ekranlarda açılır hale gelen navbar ve "Türler" açılır menüsü
- **Tür sayfaları:** Romanlar, Şiirler ve Tiyatrolar listeleri
- **Eser detay sayfaları:** Her kitap için ayrı tanıtım sayfası
- **Giriş Yap / Üye Ol formları:** Bootstrap form bileşenleriyle hazırlanmış arayüz (arka uç bağlantısı yoktur, yalnızca tasarımdır)
- **Hakkımızda** sayfası ve sosyal medya bağlantılı alt bilgi (footer)

## 📖 Yer Alan Eserler

**Romanlar**

| Eser | Yazar |
|---|---|
| 1984 | George Orwell |
| Hayvan Çiftliği | George Orwell |
| Deli Fişek | Jose Mauro de Vasconcelos |
| Güneşi Uyandıralım | Jose Mauro de Vasconcelos |
| Şeker Portakalı | Jose Mauro de Vasconcelos |
| Fahrenheit 451 | Ray Bradbury |
| Kim Jiyeong, Doğum: 1982 | Cho Nam-joo |
| Martin Eden | Jack London |
| Simyacı | Paulo Coelho |
| Sineklerin Tanrısı | William Golding |
| Sophie'nin Dünyası | Jostein Gaarder |
| Suç ve Ceza | Fyodor Mihayloviç Dostoyevski |

**Şiirler**

| Eser | Şair |
|---|---|
| Bütün Şiirleri - 1 | Şükrü Erbaş |
| Henüz Vakit Varken Gülüm | Nazım Hikmet |
| Otuz Beş Yaş | Cahit Sıtkı Tarancı |
| Pulbiber Mahallesi | Didem Madak |
| Sevda Sözleri | Cemal Süreya |
| Yalnızlık Paylaşılmaz | Özdemir Asaf |

**Tiyatrolar**

| Eser | Yazar |
|---|---|
| Antigone | Sophokles |
| Kral Oidipus | Sophokles |
| Othello | William Shakespeare |
| Venedik Taciri | William Shakespeare |
| Vatan Yahut Silistre | Namık Kemal |
| Vişne Bahçesi | Anton Çehov |

## 🛠️ Kullanılan Teknolojiler

- HTML5
- CSS3 (`css/style.css`)
- [Bootstrap 4.6](https://getbootstrap.com/docs/4.6/) (CDN)
- [Font Awesome](https://fontawesome.com/) ikonları (CDN)

## 📁 Proje Yapısı

```
PROJE/
├── assets/
│   ├── Navbar/              # Ana sayfalar
│   │   ├── index.html       # Ana sayfa
│   │   ├── romanlar.html
│   │   ├── siirler.html
│   │   ├── tiyatro.html
│   │   ├── hakkimizda.html
│   │   ├── giris.html
│   │   └── uyeol.html
│   ├── romanlarHakkinda/    # Roman detay sayfaları
│   ├── siirlerHakkinda/     # Şiir kitabı detay sayfaları
│   └── tiyatroHakkinda/     # Tiyatro eseri detay sayfaları
├── css/
│   └── style.css            # Özel stiller
└── images/                  # Kapak görselleri, arka plan ve ikonlar
```

## 🚀 Çalıştırma

Herhangi bir kurulum gerekmez.

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/zeynep-kucukyilmaz/Web-Proje.git
   ```
2. `PROJE/assets/Navbar/index.html` dosyasını tarayıcıda açın.

> Bootstrap ve Font Awesome CDN üzerinden yüklendiği için sayfaların düzgün görünmesi için internet bağlantısı gereklidir.
