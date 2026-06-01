# 🖼️ Assets

Bu dizin, proje için demo ve görsel dosyaları barındırır.

## 📁 İçerik

| Dosya | Açıklama |
| :--- | :--- |
| 🏛️ **isu-logo.png** | İstinye Üniversitesi logosu — README.md'de kullanılır |
| 🎞️ **demo.gif** | CVE-2025-21082 UAF simülasyon demosu *(oluşturulacak)* |

## ⚠️ Logo Dosyası Hakkında

`isu-logo.png` dosyası bu klasörde **bulunmalıdır**, aksi hâlde README.md'deki logo görünmez.

İstinye Üniversitesi logosunu resmi sitesinden veya öğrenci portalından indirip `assets/isu-logo.png` adıyla bu klasöre kaydedin.

## 🎬 Demo GIF Oluşturma

### 1. Simülasyonu Başlat

```bash
py -m http.server 8000
# http://localhost:8000/simulation.html adresini aç
```

### 2. Ekran Kaydı Al

- **Windows**: [ScreenToGif](https://www.screentogif.com/) veya [LICEcap](https://www.cockos.com/licecap/)
- Simülasyonun tüm 5 sahnesini kaydet
- Önerilen boyut: **800×450px**, maksimum **10MB**

### 3. Kaydet

```
assets/demo.gif  ← buraya kaydet
```

## 🔗 İlgili Bağlantılar

- **Simülasyon** → [`../simulation.html`](../simulation.html)
- **Ana README** → [`../README.md`](../README.md)
