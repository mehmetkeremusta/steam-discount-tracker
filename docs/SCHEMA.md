# SCHEMA.md: Veri sözleşmesi

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2026-12-11

**Kritik kurallar**
- Şema değişikliği PR ile yapılır, iki kişi onaylar.
- Kolon silinmez veya yeniden adlandırılmaz. Önce `deprecated` işaretlenir, ikinci PR'da kaldırılır.
- Fiyat ve skor tabloları **append-only**: `UPDATE` ve `DELETE` yapılmaz. Ham veri silinmez.
- Temiz tablolara hatalı veya eksik veri girmez. Bunlar `ingestion_errors` tablosunda tutulur.
- Zaman her yerde UTC.
- Para: para biriminin alt birimi cinsinden tamsayı (örn. `24999` = 249,99) + ayrı `currency` kolonu. Formatlı metin saklanmaz.

Sözleşme tabloları: `games` ve `price_history` (Kerem yazar, Bilal okur), `discount_scores` (Bilal yazar, Kerem okur). `collection_runs` ve `ingestion_errors` Kerem'in operasyon tablolarıdır, Bilal gerektiğinde okur.

Veritabanı türü kararı bekliyor (TODO: karar bekliyor, bkz. `DECISIONS.md`). Tipler aşağıda genel SQL tipleriyle yazıldı.

## Genel veri kuralları

| Kural | Değer |
|---|---|
| Saat dilimi | UTC, ISO 8601 |
| Fiyat birimi | Para biriminin alt birimi, tamsayı |
| Para birimi | API yanıtındaki `currency` alanından okunur, `cc` ile varsayılmaz |
| Bölge | `cc`, küçük harf ülke kodu (örn. `tr`). İlk aşamada yalnızca `tr` |
| Kaynak | `source` (örn. `steam`). Harici kaynak değeri TODO: karar bekliyor |

Fiyat birimi bilgisi: Steam `price_overview` içindeki `initial` ve `final` alanları tamsayı alt birim olarak dönüyor. Durum: ikincil kaynaklarla destekleniyor (üçüncü taraf dokümanlar ve örnek yanıtlar), resmî Steam dokümanıyla doğrulanmadı. TODO: doğrulanmalı. Kontrol tarihi: 2026-12-11.

## `games`

**Amaç:** Takip edilen oyunların kimlik ve durum kaydı.
**Yazar:** Kerem (collector). **Okur:** Bilal, web.
**Güncelleme:** Yeni oyun eklenince. `is_active` ve `is_free` değişebilir, diğer kolonlar değişmez.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `game_id` | INTEGER (PK, surrogate) | hayır | Teknik kimlik | `1` |
| `source` | TEXT | hayır | Oyun kimliğinin geldiği kaynak | `steam` |
| `source_app_id` | TEXT | hayır | Kaynaktaki oyun kimliği | `570` |
| `name` | TEXT | hayır | Oyun adı | `Dota 2` |
| `type` | TEXT | evet | Steam `type` değeri | `game` |
| `is_free` | BOOLEAN | hayır | Steam'in kalıcı ücretsiz işareti | `false` |
| `first_seen_at` | TIMESTAMP (UTC) | hayır | İlk görülme zamanı | `2026-12-11T09:00:00Z` |
| `is_active` | BOOLEAN | hayır | Hâlâ takip ediliyor mu | `true` |

**Anahtarlar:** PK `game_id`. **UNIQUE** `(source, source_app_id)`.

**Kurallar:**
- Kalıcı ücretsiz oyunlar (`is_free = true`) takip edilmez. İndirimle ücretsiz olan oyunlar takip edilir ve `price_history` içinde `final_price = 0`, `discount_percent = 100` olarak görünür.
- Takip edilen bir oyun kalıcı ücretsiz olursa `is_active = false` yapılır.
- `source_app_id` TEXT: harici kaynaklarda sayısal olmayan kimlik olabilir.

## `price_history`

**Amaç:** Her collector çalışmasında alınan fiyat kayıtları. Analizin ana girdisi.
**Yazar:** Kerem. **Okur:** Bilal, web.
**Güncelleme:** Her collector çalışmasında. Sıklık zamanlama kararına bağlı (TODO: karar bekliyor).

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `id` | INTEGER (PK, surrogate) | hayır | Teknik kimlik | `1` |
| `game_id` | INTEGER (FK → `games`) | hayır | Oyun | `1` |
| `source` | TEXT | hayır | Fiyatı sağlayan kaynak. Kendi collector'ımız ve harici tarihsel veri bu kolonla ayrılır | `steam` |
| `cc` | TEXT | hayır | Mağaza bölgesi | `tr` |
| `currency` | TEXT | hayır | API'den okunan para birimi | `TRY` |
| `collected_at` | TIMESTAMP (UTC) | hayır | Çalışmanın zamanı. Aynı çalışmanın tüm kayıtlarında aynıdır | `2026-12-11T09:00:00Z` |
| `initial_price` | INTEGER | hayır | İndirimsiz fiyat, alt birim | `49999` |
| `final_price` | INTEGER | hayır | Güncel fiyat, alt birim | `24999` |
| `discount_percent` | INTEGER | hayır | 0 ile 100 arası | `50` |
| `run_id` | INTEGER (FK → `collection_runs`) | hayır | Kaydı üreten çalışma | `42` |

**Anahtarlar:** PK `id`. **UNIQUE** `(game_id, source, cc, currency, collected_at)`. Tekrar eklemede `ON CONFLICT DO NOTHING` kullanılır (veritabanı kararı sonrası doğrulanmalı). `game_id`, `(source, source_app_id)` çiftine karşılık geldiği için doğal anahtar korunur.

**Kurallar:**
- Append-only. Güncelleme ve silme yok.
- Aynı çalışma iki kez tekrarlanırsa çift kayıt oluşmaz.
- Fiyat bilgisi olmayan veya hatalı yanıt `price_history`'ye yazılmaz, `ingestion_errors`'a gider.
- `final_price = 0` yalnızca `discount_percent = 100` ise geçerlidir. Aksi halde kayıt hatalıdır ve `ingestion_errors`'a gider.
- Tarihsel veri aktarımında `collected_at` değerinin ne olacağı (kaynağın fiyat tarihi mi, aktarım zamanı mı) TODO: karar bekliyor, kaynak araştırmasına bağlı.

## `collection_runs`

**Amaç:** Her çalışmanın özeti, `price_history.run_id` kaynağı.
**Yazar:** Kerem. **Okur:** Kerem, Bilal (veri kalitesi kontrolü için).
**Güncelleme:** Her çalışmada bir satır eklenir, bitişte `finished_at`, `status` ve sayaçlar bir kez tamamlanır. Bu tablo append-only kuralının tek istisnasıdır: çalışma sırasında güncellenir.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `run_id` | INTEGER (PK) | hayır | Çalışma kimliği | `42` |
| `source` | TEXT | hayır | Çalışmanın kaynağı | `steam` |
| `started_at` | TIMESTAMP (UTC) | hayır | Başlangıç. `price_history.collected_at` bu değerdir | `2026-12-11T09:00:00Z` |
| `finished_at` | TIMESTAMP (UTC) | evet | Bitiş. Çalışma sürerken boş | `2026-12-11T09:07:10Z` |
| `status` | TEXT | hayır | `running`, `success`, `partial`, `failed` | `success` |
| `rows_inserted` | INTEGER | hayır | Eklenen `price_history` satırı | `1200` |
| `error_count` | INTEGER | hayır | `ingestion_errors` satırı sayısı | `3` |
| `http_429_count` | INTEGER | hayır | 429 yanıt sayısı | `0` |

**Anahtarlar:** PK `run_id`.

## `ingestion_errors`

**Amaç:** Hatalı, eksik veya fiyatsız API yanıtlarının ham kaydı. Temiz tablolardan ayrı katman.
**Yazar:** Kerem. **Okur:** Kerem, Bilal (gerekirse).
**Güncelleme:** Her hatalı yanıtta bir satır. Append-only.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `error_id` | INTEGER (PK) | hayır | Teknik kimlik | `1` |
| `run_id` | INTEGER (FK → `collection_runs`) | evet | Hatayı üreten çalışma | `42` |
| `source` | TEXT | hayır | Kaynak | `steam` |
| `endpoint` | TEXT | hayır | Çağrılan endpoint | `appdetails` |
| `request_params` | TEXT (JSON) | hayır | İstek parametreleri, anahtar içermez | `{"appids":"570","cc":"tr"}` |
| `http_status` | INTEGER | evet | HTTP kodu. İstek hiç tamamlanmadıysa boş | `429` |
| `body` | TEXT (JSON ise JSONB) | evet | Ham yanıt gövdesi | `{...}` |
| `error_type` | TEXT | hayır | `http_429`, `http_error`, `no_price_overview`, `invalid_price`, `parse_error` | `http_429` |
| `fetched_at` | TIMESTAMP (UTC) | hayır | İstek zamanı | `2026-12-11T09:03:00Z` |
| `retry_count` | INTEGER | hayır | Yapılan yeniden deneme sayısı | `2` |

**Anahtarlar:** PK `error_id`.

**Kurallar:** `request_params` ve `body` içine API anahtarı, token veya şifre yazılmaz.

## `discount_scores`

**Amaç:** "İyi fırsat" skoru çıktısı.
**Yazar:** Bilal (notebook / analiz). **Okur:** Kerem, web.
**Güncelleme:** Append-only. Skorlama sıklığı TODO: karar bekliyor.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `game_id` | INTEGER (FK → `games`) | hayır | Oyun | `1` |
| `cc` | TEXT | hayır | Bölge | `tr` |
| `currency` | TEXT | hayır | `reference_price` birimi | `TRY` |
| `scored_at` | TIMESTAMP (UTC) | hayır | Skorun üretildiği zaman | `2026-12-11T10:00:00Z` |
| `reference_price` | INTEGER | hayır | Kullanılan referans fiyat, alt birim. Referans tanımı TODO: karar bekliyor | `19999` |
| `is_good_deal` | BOOLEAN | hayır | İyi fırsat mı. Tanım TODO: karar bekliyor | `true` |
| `deal_score` | NUMERIC | hayır | 0 ile 1 arası skor | `0.82` |
| `historical_low_gap` | INTEGER | evet | Mevcut fiyat ile tarihî en düşük fark, alt birim | `1500` |
| `predicted_next_discount` | NUMERIC | evet | İlk sürümde boş olabilir. Anlamı ve birimi TODO: karar bekliyor | `null` |
| `model_version` | TEXT | hayır | Skoru üreten yöntem sürümü | `rule_v1` |
| `data_range_start` | TIMESTAMP (UTC) | hayır | Analizde kullanılan veri başlangıcı | `2026-12-01T00:00:00Z` |
| `data_range_end` | TIMESTAMP (UTC) | hayır | Analizde kullanılan veri sonu | `2026-12-11T00:00:00Z` |

**Anahtarlar:** UNIQUE `(game_id, cc, scored_at, model_version)`.

## Değişiklik geçmişi

| Tarih | Tablo | Değişiklik | Onaylayanlar |
|---|---|---|---|
| 2026-12-11 | tümü | İlk sürüm | TODO: Kerem ve Bilal onayı PR'da |
