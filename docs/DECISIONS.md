# DECISIONS.md: Karar günlüğü

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2026-12-11

**Kritik kurallar**
- Kayıtlar silinmez. Değişen karar için eski kayıt korunur, durumu `Değiştirildi` yapılır ve yeni kayda bağlantı verilir.
- Yeni kayıt dosyanın sonuna eklenir, numarası bir artar (`DEC-009`, `DEC-010`...).
- Yalnızca kesinleşmiş kararlar yazılır. Açık kararlar `roadmap.md` Aşama 1'de görev olarak izlenir, karar çıkınca buraya kaydedilir.
- Teknik ayrıntı burada tekrar edilmez, ilgili dosyaya bağlantı verilir.
- Bu dosya PR ile değişir, diğer kişi onaylar.

**Kayıt şablonu**

```text
## DEC-NNN: Başlık
- Tarih:
- Bağlam:
- Değerlendirilen seçenekler:
- Karar ve gerekçe:
- Ödünler:
- Durum: Kabul edildi | Değiştirildi (DEC-NNN) | Geçersiz
```

## DEC-001: Python, uv ve pytest

- **Tarih:** 2026-12-11
- **Bağlam:** Collector, pipeline ve analiz için ortak dil ve araç seti gerekiyor. Ekip Windows kullanıyor.
- **Değerlendirilen seçenekler:** Paket yönetimi için `pip + venv`, `uv`, `poetry` (ekibe soruldu).
- **Karar ve gerekçe:** Python, paket yönetimi `uv`, test `pytest`. Gerekçe: ekip tercihi, ayrıntılı gerekçe verilmedi.
- **Ödünler:** Kaydedilmedi.
- **Durum:** Kabul edildi

## DEC-002: Fiyat saklama biçimi

- **Tarih:** 2026-12-11
- **Bağlam:** Fiyatlar farklı para birimlerinde geliyor, formatlı metin analizde sorun çıkarır.
- **Değerlendirilen seçenekler:** Alt birim cinsinden tamsayı, uygun bir `numeric` tipi.
- **Karar ve gerekçe:** Alt birim cinsinden tamsayı, yanında ayrı `currency` kolonu. Formatlı metin saklanmaz. Para birimi API yanıtından okunur, ülkeden varsayılmaz. Kolon tanımları: [`SCHEMA.md`](SCHEMA.md).
- **Ödünler:** Gösterimde alt birimden dönüşüm gerekir.
- **Durum:** Kabul edildi

## DEC-003: Hatalı yanıtlar ayrı katmanda tutulur

- **Tarih:** 2026-12-11
- **Bağlam:** Eksik, fiyatsız veya hatalı API yanıtları analiz tablolarını kirletmemeli, ama kaybolmamalı.
- **Değerlendirilen seçenekler:** Ayrı `ingestion_errors` tablosu, `raw_responses` tablosunda `status` alanı.
- **Karar ve gerekçe:** Ayrı `ingestion_errors` tablosu. Temiz tablolara hatalı veri hiç girmez. Alan listesi: [`SCHEMA.md`](SCHEMA.md).
- **Ödünler:** Ek tablo ve ham gövde için ek depolama alanı.
- **Durum:** Kabul edildi

## DEC-004: Tek fiyat tablosu, append-only, idempotent yazma

- **Tarih:** 2026-12-11
- **Bağlam:** Kendi collector verisi ve olası harici tarihsel veri aynı analizde kullanılacak. Fiyat geçmişi model eğitimi için gerekli.
- **Değerlendirilen seçenekler:** Kaynak başına ayrı tablo, tek tablo ve `source` kolonu.
- **Karar ve gerekçe:** Tek temiz tablo (`price_history`), kaynak `source` kolonuyla ayrılır. Fiyat ve skor tabloları append-only, güncelleme yapılmaz. Doğal anahtar `UNIQUE` olarak tanımlanır, tekrar yazma `ON CONFLICT DO NOTHING` ile çift kayıt üretmez. Anahtar tanımı: [`SCHEMA.md`](SCHEMA.md).
- **Ödünler:** Kaynağa göre filtre her sorguda gerekir. Düzeltme yeni kayıtla yapılır, tablo büyür.
- **Durum:** Kabul edildi

## DEC-005: Kalıcı ücretsiz oyunlar takip dışı

- **Tarih:** 2026-12-11
- **Bağlam:** Proje indirim fırsatını analiz ediyor, kalıcı ücretsiz oyunların fiyat hareketi yok.
- **Değerlendirilen seçenekler:** Tüm oyunları takip etmek, kalıcı ücretsizleri dışarıda bırakmak.
- **Karar ve gerekçe:** Kalıcı ücretsiz oyunlar takip edilmez. İndirimle ücretsiz olan oyunlar takip edilir ve `final_price = 0`, `discount_percent = 100` ile kaydedilir.
- **Ödünler:** Takip edilen oyun daha sonra kalıcı ücretsiz olursa `is_active = false` yapılır, geçmiş kayıtlar korunur.
- **Durum:** Kabul edildi

## DEC-006: İlk aşamada tek bölge ve sınırlı oyun listesi

- **Tarih:** 2026-12-11
- **Bağlam:** Hedef kullanıcı Türkiye'deki oyuncu. Steam istek limitleri doğrulanmış değil.
- **Değerlendirilen seçenekler:** Çok bölgeli ve geniş liste, tek bölge ve sınırlı liste.
- **Karar ve gerekçe:** Yalnızca `TR` ve sınırlı oyun listesi. Oyun sayısı sonradan artırılır. Bölge ayrımı için `cc` kolonu şemada hazır.
- **Ödünler:** Diğer bölgeler kapsam dışı (`intent.md`).
- **Durum:** Kabul edildi

## DEC-007: Sade loglama

- **Tarih:** 2026-12-11
- **Bağlam:** Ekip iki kişi, ücretsiz araç önceliği var.
- **Değerlendirilen seçenekler:** Log dosyası veya harici log servisi, yalnızca Python `logging` ve veritabanı kayıtları.
- **Karar ve gerekçe:** Python `logging` konsola yazar. Kalıcı kayıt `ingestion_errors` ve `collection_runs` tablolarındadır. Log dosyası ve harici servis yok. Ayrıntı: [`design.md`](design.md).
- **Ödünler:** Konsol çıktısı çalışma bittikten sonra kalıcı değildir, kalıcı bilgi tablolarda aranır.
- **Durum:** Kabul edildi

## DEC-008: Tarihsel veri aktarımı koşullu aşama

- **Tarih:** 2026-12-11
- **Bağlam:** Steam Store API fiyat geçmişi sağlamıyor olabilir (doğrulanmadı), harici kaynak (örn. IsThereAnyDeal) araştırılmadı.
- **Değerlendirilen seçenekler:** Yalnızca kendi toplanan veri, harici tarihsel veriyle destekleme.
- **Karar ve gerekçe:** Harici kaynak araştırması roadmap Aşama 1'de yapılır, uygulanabilir ve ücretsiz bir kaynak çıkarsa aktarım Aşama 4'te yapılır. Çıkmazsa neden buraya yeni bir kayıt olarak yazılır. Ücretli servis kullanıcı onayı olmadan seçilmez.
- **Ödünler:** Araştırma sonucuna kadar Aşama 6 için gerekli veri birikimi belirsiz.
- **Durum:** Kabul edildi
