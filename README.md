# Borc

Kredi, kredi kartı, KYK ve elden borçları ay ay takip etmek için sade bir web uygulaması.

**Uygulama:** https://yuruyerekuzaklara.github.io/borc/

## Neler yapar

- Kalan borcu ve en yakın ödemeyi gösterir
- Ödemeleri aylara göre grafikte ve listede sıralar
- Ödenen taksitleri işaretler, kalan borcu günceller
- Borçları bankaya göre filtreler
- Yedek indirir ve geri yükler

## Veriler nerede durur

Borçlar yalnızca kullanan kişinin tarayıcısında (localStorage) durur. Hiçbir sunucuya gönderilmez, bu depoda da kimsenin borç bilgisi yoktur. Tarayıcı verileri silinirse kayıtlar da silinir, bu yüzden ara sıra yedek al.

Yazı tipi Google Fonts üzerinden yüklenir.

## Çalıştırma

Kurulum gerekmez. `index.html` dosyasını tarayıcıda aç.
