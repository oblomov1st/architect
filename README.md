# Mimar Portfolyo Sitesi

Modern mimari portfolyo ve eğitim sitesi. React, TypeScript ve Tailwind CSS kullanılarak geliştirilmiştir.

## Özellikler

- **Responsive Tasarım**: Tüm cihazlarda mükemmel görünüm
- **Modern UI/UX**: Minimalist ve modern tasarım
- **Proje Galerisi**: Filtrelenebilir proje showcase
- **Eğitim Programları**: Eğitim kursları ve kayıt sistemi
- **İletişim Formu**: Mesaj gönderme ve randevu alma
- **CV İndirme**: Özgeçmiş indirme özelliği
- **SEO Optimizasyonu**: Arama motoru dostu yapı

## Teknolojiler

- **Frontend**: React 18, TypeScript
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **Build Tool**: Vite

## Kurulum

1. Projeyi klonlayın:
```bash
git clone <repository-url>
cd architect-portfolio
```

2. Bağımlılıkları yükleyin:
```bash
npm install
```

3. Geliştirme sunucusunu başlatın:
```bash
npm run dev
```

4. Tarayıcınızda `http://localhost:5173` adresini açın.

## Sayfalar

### Ana Sayfa (/)
- Hero section
- Öne çıkan projeler
- Hizmetler önizlemesi

### Hakkımda (/about)
- Kişisel bilgiler
- Yetenekler ve deneyim
- CV indirme

### Hizmetler (/services)
- Detaylı hizmet açıklamaları
- Çalışma süreci
- İletişim CTA

### Projeler (/projects)
- Proje galerisi
- Kategori filtreleme
- İstatistikler

### Eğitimler (/trainings)
- Eğitim programları
- Kayıt sistemi
- Modal ile onay

### İletişim (/contact)
- İletişim formu
- İletişim bilgileri
- Randevu alma
- Harita bölümü

## Renk Paleti

- **Primary**: Gri tonları (modulusrender.com benzeri)
- **Accent**: Mavi tonları
- **Background**: Beyaz ve açık gri tonları

## Özelleştirme

### Renkleri Değiştirme
`tailwind.config.js` dosyasındaki `colors` bölümünü düzenleyin.

### İçerik Güncelleme
Her sayfa dosyasındaki statik verileri kendi içeriğinizle değiştirin.

### Resimler
Unsplash'ten alınan örnek resimleri kendi proje resimlerinizle değiştirin.

## Deployment

### Vercel
```bash
npm run build
vercel --prod
```

### Netlify
```bash
npm run build
# dist klasörünü Netlify'a yükleyin
```

## Lisans

MIT License

## İletişim

Proje hakkında sorularınız için: info@mimar.com 