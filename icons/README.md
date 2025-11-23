# 🎨 İkon Dosyaları

Bu klasöre PWA için gerekli ikon dosyalarını eklemeniz gerekiyor.

## 📋 Gerekli İkonlar

| Dosya Adı | Boyut | Açıklama |
|-----------|-------|----------|
| `icon-192x192.png` | 192x192 piksel | Standart PWA ikonu |
| `icon-512x512.png` | 512x512 piksel | Yüksek çözünürlük ikonu |

## 🎨 Tasarım Önerileri

### Manuel Oluşturma (Photoshop, GIMP, Canva):
1. **Arka plan:** Siyah (#000000)
2. **İkon:** Beyaz saat/zamanlayıcı ikonu
3. **Stil:** Minimalist, modern
4. **Format:** PNG (şeffaf olmayan)

### Online Araçlar:

#### 1. **Favicon.io** (Önerilen ⭐)
   - Link: https://favicon.io/favicon-generator/
   - Basit metin tabanlı ikon oluşturabilirsiniz
   - Örnek: "🍅" veya "⏱️" emoji kullanın
   - Tüm boyutları otomatik oluşturur

#### 2. **RealFaviconGenerator**
   - Link: https://realfavicongenerator.net/
   - Profesyonel PWA ikonları
   - Tüm platformlar için optimize eder

#### 3. **Canva** (Kolay)
   - Link: https://www.canva.com/
   - "Logo" şablonu seçin
   - 512x512 boyutunda tasarlayın
   - Siyah arka plan ekleyin
   - Beyaz saat ikonu yerleştirin
   - PNG olarak indirin
   - Online araçlarla 192x192'ye yeniden boyutlandırın

#### 4. **Font Awesome to PNG**
   - Link: https://fa2png.app/
   - Font Awesome'dan "clock" ikonu seçin
   - Siyah arka plan, beyaz ikon
   - 512x512 boyutunda indirin

## 🚀 Hızlı Çözüm: Emoji İkon

En basit yöntem emoji kullanmak:

```bash
# Bu komutu terminalde çalıştırın (ImageMagick gerekli)
# Eğer ImageMagick yoksa aşağıdaki online araçları kullanın
```

**Online Emoji to PNG:**
- https://emoji.gg/
- https://www.pngwave.com/
- "⏱️" veya "🍅" emojisini arayın ve indirin

## ✅ İkonları Ekleme Adımları

1. İkon dosyalarını oluşturun/indirin
2. Dosya adlarını tam olarak şu şekilde ayarlayın:
   - `icon-192x192.png`
   - `icon-512x512.png`
3. Bu iki dosyayı `icons/` klasörüne koyun
4. Tarayıcınızı yenileyin

## 🧪 Test Etme

PWA'nızı test etmek için:

1. Chrome DevTools açın (F12)
2. "Application" sekmesine gidin
3. "Manifest" bölümünü kontrol edin
4. İkonların görünüp görünmediğini kontrol edin

## 💡 Placeholder İkon (Geçici)

Geçici olarak aşağıdaki siteleri kullanabilirsiniz:
- https://placeholder.com/ (Otomatik ikon oluşturur)
- https://dummyimage.com/512x512/000/fff.png&text=⏱️

Örnek geçici URL:
```
https://dummyimage.com/192x192/000000/ffffff.png&text=Odak
https://dummyimage.com/512x512/000000/ffffff.png&text=Odak
```

Bu URL'leri tarayıcıda açıp "Resmi Farklı Kaydet" ile indirebilirsiniz!

