<div align="center">

<img src="logo.png" alt="bDilekçe" width="220" />

# ✨ bDilekçe

### *İhtiyacını anlat, dilekçen hazır olsun.*

**Türkiye için yapay zekâ destekli, yeni nesil akıllı dilekçe hazırlama platformu.**

<br/>

[[Batuhan Bayatlı](https://img.shields.io/badge/Geliştirici-Batuhan%20Bayatlı-1E3A5F?style=for-the-badge&logo=github)](https://www.linkedin.com/in/batuhanbayatlı)
[[MIT](https://img.shields.io/badge/Lisans-MIT-2563EB?style=for-the-badge)](LICENSE)
[[Türkçe](https://img.shields.io/badge/Dil-Türkçe-E11D48?style=for-the-badge)](README.md)
[[Şablon](https://img.shields.io/badge/Şablon-60%2B-0EA5E9?style=for-the-badge)](#-şablon-kütüphanesi)

<br/>

[🚀 Hızlı Başlangıç](#-hızlı-başlangıç) • [✨ Özellikler](#-neler-var) • [📸 Görünüm](#-görünüm) • [🗂️ Yapı](#️-proje-yapısı) • [🤝 Katkı](#-katkıda-bulun)

</div>

---

<div align="center">

> **Hukuk bilmeden, resmî dil bilmeden, dilekçe yazma derdi olmadan.**
>
> Derdini günlük dille anlat → bDilekçe analiz etsin → soruları cevapla → dilekçen hazır.

</div>

---

## 🎬 Nasıl Çalışır?

```mermaid
graph LR
    A[🗣️ Derdini Anlat] --> B[🤖 Akıllı Analiz]
    B --> C[🧙 Soru-Cevap]
    C --> D[📄 Belge Editörü]
    D --> E[⬇️ İndir & Gönder]
```

| Adım | Ne Yapıyorsun? | Ne Oluyor? |
|:---:|---|---|
| **1** | Derdini yazıyorsun | *“Telefonum bozuk çıktı, paramı geri istiyorum”* |
| **2** | Öneriyi onaylıyorsun | Sistem **Tüketici Hakları → Para İadesi** şablonunu buluyor |
| **3** | 5 soruyu cevaplıyorsun | Plaka / tarih / tutar / kurum gibi |
| **4** | Önizlemede düzenliyorsun | Sayfa 1 / 2 / 3, imza, ekler |
| **5** | İndiriyorsun | DOCX / TXT → CİMER, UYAP, e-Devlet’ten kendin sunuyorsun |

---

## ✨ Neler Var?

<div align="center">

| 🤖 Akıllı Analiz | 🧙 Sihirbaz | 📄 Gerçek Sayfalama |
|:---:|:---:|:---:|
| Puanlama algoritması ile **nokta atışı** kategori bulur | Her şablona özel sorular, gereksiz soru yok | Dilekçe uzarsa **Sayfa 1 / 2 / 3** olur, imza son sayfada kalır |
| En iyi 3 öneri + güven % + *“Neden bu?”* | Cevapları her adımda değiştirebilirsin | Kenar boşluğu / punto değişince sayfalama yeniden hesaplanır |

| 📚 60+ Şablon | 💾 Akıllı Taslaklar | 🎨 Yeni Nesil UI |
|:---:|:---:|:---:|
| 10 kategori, arama + filtre + favori | Otomatik kaydet, klonla, sürüm geçmişi | Koyu / Açık mod, Hızlı Ara, Asistan baloncuğu |
| Her şablonda örnek metin + süre uyarısı | Son tarih hatırlatıcısı + Profilim otomatik doldurma | Açılış ekranı, iskelet yükleme, yumuşak geçişler |

</div>

---

## 📸 Görünüm

<div align="center">

| Ana Sayfa | Belge Editörü |
|:---:|:---:|
| *Hero + Hızlı Ara + Son Taslaklar* | *Canlı A4 + Sayfa Gezinme + Puan* |
| **Kütüphane** | **Belge Sayfası** |
| *Detay çekmecesi + Popüler rozeti* | *Beyaz zeminli, büyük logo, temiz belge* |

> 📷 Ekran görüntüsü eklemek için `screenshots/` klasörüne `anasayfa.png` ve `editor.png` koy, buraya otomatik düşer.

</div>

---

## 🗂️ Şablon Kütüphanesi

<div align="center">

| Kategori | Örnek Şablonlar |
|:---|---|
| 🏛️ **Kamu** | Belediye İmar, Valilik İzin, Kaymakamlık Yardım |
| ⚖️ **Şikâyet & İtiraz** | Trafik Cezası, İdari Para Cezası, Fatura İtirazı |
| 📖 **Bilgi Edinme** | 4982 Bilgi Edinme, Belge Talebi |
| 📩 **CİMER** | Şikâyet, İstek, Öneri, Bilgi Edinme |
| 🎓 **Eğitim** | Sınav İtirazı, Not İtirazı, Mazeret, Yatay Geçiş |
| 💼 **İş Hayatı** | İzin Talebi, Ücret Alacağı, Mobbing Şikâyeti |
| 🛍️ **Tüketici** | Ayıplı Mal, Para İadesi, Hakem Heyeti |
| 👨‍⚖️ **Adli** | Suç Duyurusu, Dolandırıcılık, İcra İtirazı |
| 🔒 **KVKK** | Veri Silme, Veri Düzeltme, Bilgi Talebi |
| ✨ **Diğer** | Genel Talep, Randevu, Düzeltme |

</div>

---

## 🚀 Hızlı Başlangıç

```bash
# 1. Klonla
git clone https://github.com/batuhanbayatli/bdilekce.git
cd bdilekce

# 2. Kur
npm install

# 3. Çalıştır
npm run dev
# → http://localhost:5173
```

### 🎨 Kendi logonu kullan

```bash
bdilekce/
├── logo.png   # ← logonu buraya at
├── index.html
└── src/
```

> `logo.png` yoksa uygulama varsayılan simgeyle çalışır, **asla hata vermez**.
> Logo her yerde beyaz zeminli, büyük ve net görünür — loading dahil.

---

## 🗂️ Proje Yapısı

```text
bdilekce/
├── logo.png
├── README.md
├── index.html
└── src/
    ├── App.tsx                 # Görünüm yönetimi
    ├── data/
    │   ├── categories.ts       # 10 kategori (tek kaynak)
    │   └── templates.ts        # 60+ şablon (tek kaynak)
    ├── components/
    │   ├── Header.tsx          # Logo + Navigasyon + Koyu mod
    │   ├── Footer.tsx          # Şık footer + Geliştirici kartı
    │   ├── Wizard.tsx          # Soru-cevap sihirbazı
    │   ├── Editor.tsx          # Belge editörü + sayfalama
    │   └── Library.tsx         # Kütüphane + detay çekmecesi
    └── utils/
        ├── analyze.ts          # Nokta atışı analiz motoru
        └── export.ts           # DOCX / TXT üretimi
```

> **Yeni şablon eklemek =** `templates.ts` içine 1 obje eklemek. Kodun tamamını değiştirmene gerek yok.

---

## 🔗 Resmî Bağlantılar

<div align="center">

| Platform | Link |
|:---|:---|
| UYAP Vatandaş Portal | [vatandas.uyap.gov.tr](https://vatandas.uyap.gov.tr/) |
| CİMER | [cimer.gov.tr](https://www.cimer.gov.tr/) |
| e-Devlet | [turkiye.gov.tr](https://www.turkiye.gov.tr/) |
| Resmî Gazete | [resmigazete.gov.tr](https://www.resmigazete.gov.tr/) |
| Mevzuat | [mevzuat.gov.tr](https://www.mevzuat.gov.tr/) |

</div>

> ⚠️ **bDilekçe resmî sistemlerin yerine geçmez.** Dilekçeni indirip ilgili kanaldan kendin sunarsın.
> ⚖️ Bu platform **hukuki danışmanlık / avukatlık hizmeti vermez.**

---

## 🔒 Gizlilik

- ❌ T.C. kimlik numarası **istenmez**, zorunlu değildir
- ❌ Hassas bilgi varsayılan olarak istenmez
- ✅ Veriler sadece tarayıcında saklanır, sunucuya gitmez
- ✅ Taslaklarını istediğin an silebilirsin

---

## 🤝 Katkıda Bulun

```bash
git checkout -b ozellik/yeni-sablon
# ... değişikliğini yap ...
git commit -m "Yeni şablon: Burs Başvurusu"
git push origin ozellik/yeni-sablon
```

Fikrin varsa **Issues** aç, çekinme!

---

<div align="center">

## 👨‍💻 Geliştirici

<img src="https://img.shields.io/badge/BB-Batuhan%20Bayatlı-1E3A5F?style=for-the-badge&labelColor=1E3A5F" />

### **Batuhan Bayatlı**

**bDilekçe — Akıllı Dilekçe Hazırlama Platformu**

[[LinkedIn](https://img.shields.io/badge/LinkedIn-Bağlan-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/batuhanbayatlı)

<br/>

⭐ **Beğendiysen yıldız vermeyi unutma!**

<br/>

*© 2026 bDilekçe — Türkiye • Türkçe*

</div>
