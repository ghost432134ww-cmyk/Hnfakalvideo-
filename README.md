# HNFAK AI — Video Studio (ilk prototip)

Bu klasör, HNFAK AI için mobil uyumlu statik arayüz prototipidir.

## Çalıştırma
- `index.html` dosyasını tarayıcıda açın.
- Video fikri, süre, oran ve görsel tarz seçilebilir.
- Üretim istemi hazırlanabilir ve kopyalanabilir.
- Referans görsel yerel olarak önizlenebilir.

## Mevcut sınır
Bu sürüm gerçek video üretmez. Gerçek üretim için bir video modeli/API'si ve API anahtarını güvenli tutacak sunucu tarafı entegrasyonu gerekir. API anahtarını HTML/JavaScript içine koymayın.

## Önerilen ücretsiz başlangıç mimarisi
- Statik arayüz: GitHub Pages veya Cloudflare Pages.
- Küçük API katmanı: Cloudflare Workers Free (kullanım limitleri geçerlidir).
- Video üretimi: ayrı bir model sağlayıcısı veya erişim izni olan açık kaynak model. Ücretsiz ve sınırsız GPU video üretimi varsayılmamalıdır.
