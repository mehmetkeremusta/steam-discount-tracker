---
trigger: glob
globs: "collector/**, pipeline/**, db/**"
description: "Kerem'in veri mühendisliği kuralları: collector, pipeline ve db kodu, istek nezaketi, fiyat temizleme, veri kalitesi, testler."
---

# data-engineering.md: Veri mühendisliği kuralları

Sahibi: Kerem · Son güncelleme: 2026-12-11

**Kritik kurallar**
- Tabloları ve kolonları `docs/SCHEMA.md` belirler. Şemayı onaysız değiştirme.
- Ham veriyi silme. Fiyat tablolarında `UPDATE` veya `DELETE` yapma (append-only).
- Hatalı veya eksik yanıtı temiz tablolara yazma, `ingestion_errors` tablosuna yaz.
- Steam'e nazik davran: istekler arasında bekle, 429'da geri çekil, sınırsız yeniden deneme yapma.
- API anahtarı, şifre ve token koda, loga veya veritabanına yazılmaz. Yalnızca `.env` içinde durur.
- Emin değilsen varsayım yapma, sor.

## Kod standartları

- Python, paket yönetimi `uv`. Python sürümü: TODO: karar bekliyor.
- Lint ve format için `ruff`. Yeni kodda tip ipuçları (type hints) zorunlu.
- Tek amaçlı, küçük fonksiyonlar yaz. Ağ erişimi, temizleme ve veritabanı yazma ayrı fonksiyonlarda olsun, test edilebilsin.
- Zaman her yerde UTC. Yerel saat kullanma.
- Loglama için Python `logging` kullan. Seviyeler: `INFO` çalışma başı/sonu ve özet sayılar, `WARNING` tekrar deneme ve kurtarılabilir hata, `ERROR` kaydedilen hata. Loga gizli bilgi yazma.
- Bir oyunun hatası çalışmayı durdurmaz. Hatayı kaydet, sonraki oyuna geç (bkz. `docs/design.md`).

## İstek nezaketi

- Steam Store endpoint'leri resmî olarak belgelenmemiştir, kararlılık varsayma. Kullanım koşullarına ve `robots.txt` kurallarına uy.
- Her istek arasında bekle. Bekleme süresi: TODO: karar bekliyor (ilk collector testinden sonra).
- Yaklaşık 200 istek / 5 dakika / IP sınırı iddiası doğrulanmadı. Bunu resmî limit gibi yazma veya koda sabit koyma. TODO: doğrulanmalı.
- 429 yanıtında üstel geri çekilme (backoff) uygula. Yeniden deneme sayısı üst sınırı ve bekleme süreleri: TODO: karar bekliyor.
- Sınıra ulaşınca denemeyi bırak, hatayı `ingestion_errors` tablosuna `error_type = http_429` ile yaz.
- Her yeniden denemeyi `retry_count` alanına, her 429'u `collection_runs.http_429_count` sayacına işle.
- İstek parametrelerini `ingestion_errors.request_params` içine yazarken anahtar veya token yazma.

## Fiyat ve para birimi temizleme

- `initial` ve `final` alanlarını alt birim cinsinden tamsayı olarak sakla. Formatlı metni (`final_formatted`) parse etme ve saklama.
- Para birimini yanıttaki `currency` alanından oku. Ülkeye göre varsayma, `cc` ve `currency` ayrı kolonlardır.
- Steam collector'ında `collected_at` değeri çalışmanın başlangıç zamanıdır (`collection_runs.started_at`). Aynı çalışmanın tüm kayıtlarında aynıdır. ITAD aktarımı için kural farklıdır, bkz. `docs/SCHEMA.md`.
- `price_overview` olmayan yanıt `price_history`'ye yazılmaz, `ingestion_errors`'a `no_price_overview` olarak yazılır.
- `final_price = 0` yalnızca `discount_percent = 100` ise geçerlidir. Aksi halde `invalid_price` olarak `ingestion_errors`'a yaz.
- `discount_percent` 0 ile 100 arasında olmalı.
- Kalıcı ücretsiz oyunları (`is_free = true`) takip etme. İndirimle ücretsiz olanları takip et.
- Yazma idempotent olmalı: `UNIQUE (game_id, source, cc, currency, collected_at)` ve `ON CONFLICT DO NOTHING`. Sözdizimi veritabanı kararı sonrası doğrulanmalı (TODO).
- Steam'in `initial` ve `final` alanlarının alt birim tamsayı olduğu ikincil kaynaklarla desteklendi, resmî doğrulama yok. TODO: doğrulanmalı. İlk collector testinde gerçek yanıtla kontrol et.

## Veri kalitesi kontrolü

Her çalışmada, yazma sonrasında şu kontrolleri koş:

1. **Fiyat:** Boş, negatif veya geçersiz fiyat var mı? (`final_price = 0` kuralı yukarıda.)
2. **Ürün sayısı:** Bir önceki başarılı çalışmaya göre ürün sayısında ani düşüş var mı? Eşik: TODO: karar bekliyor.
3. **Para birimi:** Beklenmeyen `currency` değeri var mı? Beklenen para birimi listesi: TODO: karar bekliyor (ilk gözlemden sonra, TR için Steam'in hangi para birimini döndürdüğü doğrulanmadı).

Başarısız kontrol sessizce geçilmez:
- `WARNING` veya `ERROR` olarak logla.
- Sonucu `collection_runs.status` ve `error_count` alanlarına yansıt.
- Başarısız kontrolün çalışma sonucunu `partial` mı `failed` mı yapacağı ve hatanın nasıl bildirileceği: TODO: karar bekliyor (roadmap Aşama 5).

## Test beklentileri

- Standart seviye: unit test, entegrasyon testi, temel veri kalitesi testleri. Gereksiz kapsamlı altyapı kurma.
- Unit testler: fiyat temizleme, para birimi okuma, `final_price = 0` kuralı, geri çekilme mantığı.
- Entegrasyon testi: aynı çalışmayı iki kez yaz, çift kayıt oluşmadığını doğrula. Hatalı yanıtın `ingestion_errors`'a gittiğini doğrula.
- Testlerde gerçek Steam endpoint'ine istek atma. Örnek yanıtlarla (mock) çalış.
- Komut: `uv run pytest`
- Başarısız testi gizleme, atlama veya silme. Çalıştırmadığın testi çalıştırılmış gibi raporlama.

## Çıktı beklentileri

- Collector çalışması: `collection_runs` satırı (başlangıç, bitiş, durum, `rows_inserted`, `error_count`, `http_429_count`), temiz tablolara kayıtlar ve gerekirse `ingestion_errors` kayıtları.
- Çalışma sonunda `INFO` seviyesinde özet logla: eklenen satır, hata sayısı, 429 sayısı.
- Oturum sonunda `memory/kerem.md` dosyasını güncelle ve test sonuçlarını açıkça belirt.
