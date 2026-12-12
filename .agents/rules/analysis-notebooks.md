---
trigger: glob
globs: "notebooks/**, analysis/**"
description: "Bilal'in analiz ve notebook kuralları: ham veriye dokunmama, pandas, yöntem/varsayım/metrik raporlama, discount_scores çıktı formatı, Git ve notebook çakışmaları."
---

# analysis-notebooks.md: Analiz ve notebook kuralları

Sahibi: Bilal · Son güncelleme: 2026-12-11

**Kritik kurallar**
- Ham veriye dokunma. `games`, `price_history`, `collection_runs` ve `ingestion_errors` tablolarını yalnızca oku, hiçbirine yazma.
- Sonucun yanında her zaman yöntemi, varsayımları ve metriği yaz.
- Skor çıktısını `docs/SCHEMA.md` içindeki `discount_scores` formatında üret.
- Aynı `.ipynb` dosyasına iki kişi birden dokunmaz. `notebooks/` ve `analysis/` Bilal'indir, Kerem'in klasörlerine (`collector/`, `pipeline/`, `db/`, `web/`) dokunma.
- Şemayı onaysız değiştirme. Gerekirse PR ile öner, iki kişi onaylar.
- Emin değilsen varsayım yapma, sor.

## Veriye erişim

- Veriyi `data/` içindeki snapshot'tan mı, veritabanından mı okuyacağın: TODO: karar bekliyor (depolama kararına bağlı, bkz. `docs/DECISIONS.md`).
- `data/` içindeki snapshot ve büyük dosyalar Git'e girmez.
- Ham veriyi değiştirmen gerekirse kopyasını al ve kopyayla çalış.
- `price_history` birden fazla kaynak (`source`) içerebilir. Her analizde hangi `source` değerlerini kullandığını açıkça yaz. Farklı kaynakları karıştırıyorsan bunu varsayım olarak belirt.
- Para karşılaştırmasını yalnızca aynı `currency` içinde yap. Fiyatlar alt birim cinsinden tamsayıdır (`24999` = 249,99). Sadece gösterimde birime çevir.
- Zaman UTC'dir. Yerel saate çevirme.

## pandas ve araçlar

- Veri işleme için pandas kullan.
- Başka kütüphane (grafik, model vb.) eklemeden önce sor. Gerekçesini ve alternatifini belirt. Ekleme kararı onaylanırsa `DECISIONS.md` ve `design.md` güncellenir.
- Paketleri `uv` ile yönet. Python sürümü: TODO: karar bekliyor.
- Rastgelelik kullanıyorsan tohum (seed) sabitle, tekrar çalıştırınca aynı sonuç çıksın.

## Kod ve notebook biçimi

- Kodu sade yaz ve açıkla. Her adımın amacını kısa bir markdown hücresiyle belirt.
- Açıklamalar Türkçe, kod, değişken ve kolon adları İngilizce.
- Notebook baştan sona çalıştırılınca tekrarlanabilir olmalı. Hücre sırasına gizli bağımlılık bırakma.
- Küçük ve tek amaçlı notebook'lar tercih et.
- Tekrar kullanılan mantığı `analysis/` içinde `.py` modülüne taşı. Bu modüllerin fonksiyonları için sade pytest testleri yaz. Komut: `uv run pytest`. Notebook'ların kendisini test etme.

## Sonuç raporlama

Her sonuçta şunları yaz:
1. **Yöntem:** Ne yapıldı, hangi referans fiyat veya kural kullanıldı.
2. **Varsayımlar:** Veri ve yöntem hakkında yapılan varsayımlar.
3. **Metrik:** Sonucu neyle ölçtün. Metrik ve eşik seçimi: TODO: karar bekliyor (Bilal).
4. **Veri kapsamı:** Kullanılan veri aralığı (başlangıç ve bitiş, UTC), `source` değerleri ve oyun sayısı.
5. **Veri sürümü:** Verinin hangi sürümüyle çalıştığın (örn. hangi snapshot veya çalışma). Veri sürümünün tanımı: TODO: karar bekliyor (depolama kararına bağlı).

"İyi indirim" tanımı henüz kararlaştırılmadı (TODO: karar bekliyor, bkz. `docs/intent.md`). Tanım çıkana kadar yazdığın her skor yöntemini notebook içinde açıkça tanımla ve "deneysel" olarak işaretle.

## Skor çıktısı (`discount_scores`)

Kolon adlarını, tiplerini ve kuralları `docs/SCHEMA.md` dosyasından al, burada tekrar etme. Özet kurallar:
- Çıktı kolonları `SCHEMA.md` ile birebir aynı olmalı.
- `deal_score` 0 ile 1 arasında olmalı.
- `reference_price` ve `historical_low_gap` alt birim cinsinden tamsayıdır. `currency` kolonunu doldur.
- `predicted_next_discount` ilk sürümde boş olabilir.
- `model_version`, `data_range_start` ve `data_range_end` zorunlu.
- `UNIQUE (game_id, cc, scored_at, model_version)`. Tablo append-only: eski skorları güncelleme veya silme.
- Skoru veritabanına yazma yolu: TODO: karar bekliyor (roadmap Aşama 7). Karar çıkana kadar skoru DataFrame olarak üret, `SCHEMA.md` ile uyumunu kontrol et, yazma işlemini yapma.

## Git ve notebook çakışmaları

- Kendi branch'inde çalış (örn. `feat/analysis`). `main`'e commit atma.
- Commit'ten önce notebook çıktılarını (output hücreleri) temizle. Çıktısız `.ipynb` çakışmayı azaltır.
- Başka bir kişi bir notebook'u değiştirdiyse `pull` yapmadan o dosyayı düzenleme.
- Çakışma olursa notebook JSON'unu elle birleştirme. Kendi sürümünü ayrı bir dosyaya kaydet ve Kerem ile konuş.
- Oturum sonunda `memory/bilal.md` dosyasını güncelle.
