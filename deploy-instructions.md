# Mimar Portfolyo Sitesi - Deployment Talimatları

## Proje Hazır!

Mimar portfolyo siteniz başarıyla oluşturuldu. İşte projenizi canlıya almak için adımlar:

## 1. GitHub'a Yükleme

1. GitHub'da yeni bir repository oluşturun
2. Bu klasördeki tüm dosyaları repository'ye yükleyin
3. Repository'yi public yapın

## 2. Vercel ile Deployment (Önerilen)

1. [Vercel.com](https://vercel.com) adresine gidin
2. GitHub hesabınızla giriş yapın
3. "New Project" butonuna tıklayın
4. GitHub repository'nizi seçin
5. Framework Preset olarak "Vite" seçin
6. "Deploy" butonuna tıklayın

Vercel otomatik olarak:
- Projenizi build edecek
- Canlı URL verecek
- Her GitHub push'unuzda otomatik güncelleyecek

## 3. Netlify ile Deployment

1. [Netlify.com](https://netlify.com) adresine gidin
2. GitHub hesabınızla giriş yapın
3. "New site from Git" seçin
4. Repository'nizi seçin
5. Build command: `npm run build`
6. Publish directory: `dist`
7. "Deploy site" butonuna tıklayın

## 4. Manuel Deployment

Eğer Node.js yüklüyse:

```bash
# Bağımlılıkları yükleyin
npm install

# Projeyi build edin
npm run build

# dist klasörünü web sunucunuza yükleyin
```

## Proje Özellikleri

✅ **Tamamlanan Özellikler:**
- Responsive tasarım
- Modern UI/UX (modulusrender.com benzeri)
- Proje galerisi ve filtreleme
- Eğitim programları ve kayıt sistemi
- İletişim formu
- CV indirme butonu
- Randevu alma sistemi
- SEO optimizasyonu

✅ **Sayfalar:**
- Ana Sayfa (Hero + Projeler)
- Hakkımda (Kişisel bilgiler + Yetenekler)
- Hizmetler (Detaylı hizmet açıklamaları)
- Projeler (Galeri + Filtreleme)
- Eğitimler (Kurslar + Kayıt)
- İletişim (Form + Bilgiler)

✅ **Teknolojiler:**
- React 18 + TypeScript
- Tailwind CSS
- React Router
- Lucide Icons
- Vite Build Tool

## Özelleştirme

### İçerik Güncelleme
Her sayfa dosyasındaki statik verileri kendi içeriğinizle değiştirin:
- `src/pages/About.tsx` - Kişisel bilgiler
- `src/pages/Projects.tsx` - Proje galerisi
- `src/pages/Services.tsx` - Hizmetler
- `src/pages/Trainings.tsx` - Eğitimler
- `src/pages/Contact.tsx` - İletişim bilgileri

### Resimler
Unsplash'ten alınan örnek resimleri kendi proje resimlerinizle değiştirin.

### Renkler
`tailwind.config.js` dosyasındaki renk paletini özelleştirin.

## Canlı Demo

Projenizi deploy ettikten sonra canlı URL'nizi paylaşabilirsiniz. Site tamamen fonksiyonel olacak ve tüm özellikler çalışacaktır.

## Destek

Herhangi bir sorunuz olursa veya özelleştirme yardımına ihtiyacınız varsa, lütfen iletişime geçin. 