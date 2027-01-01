# SCHEMA.md: Veri sözleşmesi

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2027-01-01

**Kritik kurallar**
- Şema değişikliği PR ile yapılır, iki kişi onaylar.
- Kolon silinmez veya yeniden adlandırılmaz. Önce `deprecated` işaretlenir, ikinci PR'da kaldırılır.
- Fiyat ve skor tabloları **append-only** (yalnızca ekleme): `UPDATE` ve `DELETE` yapılmaz. Ham veri silinmez.
- Temiz tablolara hatalı veya eksik veri girmez. Bunlar `ingestion_errors` tablosunda tutulur.
- Zaman her yerde UTC.
- Para: para biriminin alt birimi cinsinden tamsayı (örn. `1499` = 14,99) + ayrı `currency` kolonu. Formatlı metin saklanmaz.

Sözleşme tabloları: `games`, `game_tags` ve `price_history` (Kerem yazar, Bilal okur), `discount_scores` (Bilal yazar, Kerem okur). `collection_runs` ve `ingestion_errors` Kerem'in operasyon tablolarıdır, Bilal gerektiğinde okur.

Veritabanı: Neon PostgreSQL (`DEC-009`). Tipler PostgreSQL tipleridir. Tabloları oluşturan SQL, Aşama 3'te `db/` altında bu dosyaya göre yazılır ve gerçek veritabanında denenir.

## Genel veri kuralları

| Kural | Değer |
|---|---|
| Zaman | `TIMESTAMPTZ`, UTC olarak yazılır ve okunur |
| Teknik kimlik | `GENERATED ALWAYS AS IDENTITY`, numarayı veritabanı verir |
| Fiyat birimi | Para biriminin alt birimi, tamsayı |
| Para birimi | API yanıtındaki `currency` alanından okunur, `cc` ile varsayılmaz |
| Bölge | `cc`, küçük harf ülke kodu (örn. `tr`). İlk aşamada yalnızca `tr` |
| Kaynak | `steam` (kendi collector'ımız) veya `itad` (IsThereAnyDeal tarihsel verisi, `DEC-011`). `game_tags` için ayrıca `steamspy` |

Fiyat birimi bilgisi: Steam `price_overview` içindeki `initial` ve `final` alanları tamsayı alt birim (sent) döner. 2026-12-12'de `cc=tr` ile canlı doğrulandı, `currency` değeri `USD` (MENA-USD). Resmî Steam dokümanı yoktur, bu yüzden her çalışmada kalite kontrolü yapılır.

## `games`

**Amaç:** Takip edilen oyunların kimlik ve durum kaydı.
**Yazar:** Kerem (collector). **Okur:** Bilal, web.
**Güncelleme:** Yeni oyun eklenince. `is_active` ve `is_free` değişebilir, diğer kolonlar değişmez.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `game_id` | INTEGER IDENTITY (PK) | hayır | Teknik kimlik | `1` |
| `source` | TEXT | hayır | Oyun kimliğinin geldiği kaynak | `steam` |
| `source_app_id` | TEXT | hayır | Kaynaktaki oyun kimliği | `570` |
| `name` | TEXT | hayır | Oyun adı | `Dota 2` |
| `type` | TEXT | evet | Steam `type` değeri | `game` |
| `is_free` | BOOLEAN | hayır | Steam'in kalıcı ücretsiz işareti | `false` |
| `first_seen_at` | TIMESTAMPTZ | hayır | İlk görülme zamanı | `2026-12-11T09:00:00Z` |
| `is_active` | BOOLEAN | hayır | Hâlâ takip ediliyor mu | `true` |

**Anahtarlar:** PK `game_id`. **UNIQUE** `(source, source_app_id)`.

**Kurallar:**
- Kalıcı ücretsiz oyunlar (`is_free = true`) takip edilmez. İndirimle ücretsiz olan oyunlar takip edilir ve `price_history` içinde `final_price = 0`, `discount_percent = 100` olarak görünür.
- Takip edilen bir oyun kalıcı ücretsiz olursa `is_active = false` yapılır.
- `source_app_id` TEXT: harici kaynaklarda sayısal olmayan kimlik olabilir.

## `game_tags`

**Amaç:** Oyunların tür ve etiketleri. Tür dağılımlı oyun listesi (`DEC-015`) ve türe göre analiz için.
**Yazar:** Kerem. **Okur:** Bilal, web.
**Güncelleme:** Oyun eklenince. Yeni etiket eklenebilir, mevcut satır değişmez.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `game_id` | INTEGER (FK → `games`) | hayır | Oyun | `1` |
| `source` | TEXT | hayır | `steam` (resmî tür) veya `steamspy` (kullanıcı etiketi) | `steamspy` |
| `tag` | TEXT | hayır | Tür veya etiket adı, kaynaktaki haliyle | `Horror` |
| `first_seen_at` | TIMESTAMPTZ | hayır | İlk görülme zamanı | `2027-01-01T09:00:00Z` |

**Anahtarlar:** PK `(game_id, source, tag)`.

**Kurallar:**
- Bir oyunun birden fazla etiketi olabilir, her etiket ayrı satırdır.
- Etiketin hangi listede sayılacağı (örn. korku kotası) burada tutulmaz, liste seçiminde belirlenir.

## `price_history`

**Amaç:** Her collector çalışmasında alınan fiyat kayıtları. Analizin ana girdisi.
**Yazar:** Kerem. **Okur:** Bilal, web.
**Güncelleme:** Günde bir collector çalışması (`DEC-010`) ve Aşama 4'teki tarihsel aktarım.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `id` | BIGINT IDENTITY (PK) | hayır | Teknik kimlik | `1` |
| `game_id` | INTEGER (FK → `games`) | hayır | Oyun | `1` |
| `source` | TEXT | hayır | Fiyatı sağlayan kaynak. Kendi collector'ımız ve harici tarihsel veri bu kolonla ayrılır | `steam` |
| `cc` | TEXT | hayır | Mağaza bölgesi | `tr` |
| `currency` | TEXT | hayır | API'den okunan para birimi. ITAD'da 21-11-2023 öncesi `TRY` olabilir | `USD` |
| `collected_at` | TIMESTAMPTZ | hayır | Fiyatın geçerli olduğu an. Anlamı kaynağa göre değişir, aşağıdaki kurala bak | `2026-12-11T09:00:00Z` |
| `initial_price` | INTEGER | hayır | İndirimsiz fiyat, alt birim | `2999` |
| `final_price` | INTEGER | hayır | Güncel fiyat, alt birim | `1499` |
| `discount_percent` | INTEGER | hayır | 0 ile 100 arası | `50` |
| `run_id` | INTEGER (FK → `collection_runs`) | hayır | Kaydı üreten çalışma | `42` |

**Anahtarlar:** PK `id`. **UNIQUE** `(game_id, source, cc, currency, collected_at)`. Tekrar eklemede `ON CONFLICT DO NOTHING` kullanılır. `game_id`, `(source, source_app_id)` çiftine karşılık geldiği için doğal anahtar korunur.

**Kurallar:**
- Append-only. Güncelleme ve silme yok.
- Aynı çalışmanın verisi iki kez yazılırsa çift kayıt oluşmaz. Aynı gün ayrı bir çalışma başlatılırsa `collected_at` farklı olur ve bu ikinci bir gözlemdir, çift kayıt değildir.
- `CHECK`: `initial_price >= 0`, `final_price >= 0`, `final_price <= initial_price`, `discount_percent` 0 ile 100 arası, `final_price > 0 OR discount_percent = 100`.
- Fiyat bilgisi olmayan veya hatalı yanıt `price_history`'ye yazılmaz, `ingestion_errors`'a gider.
- `final_price = 0` yalnızca `discount_percent = 100` ise geçerlidir. Aksi halde kayıt hatalıdır ve `ingestion_errors`'a gider.
- `collected_at` kaynağa göre:

  | `source` | `collected_at` | Satırın anlamı |
  |---|---|---|
  | `steam` | Çalışmanın başlangıcı (`collection_runs.started_at`), o çalışmanın tüm satırlarında aynı | Günlük gözlem (*snapshot*) |
  | `itad` | Kaynaktaki fiyat değişim zamanı, UTC'ye çevrilmiş | Fiyat değişimi (*event*), sonraki değişime kadar geçerli |

  ITAD verisinin ne zaman aktarıldığı `run_id` üzerinden `collection_runs.started_at` ile bulunur. Günlük seriye çevirme analiz katmanında yapılır (`DEC-016`).

## `collection_runs`

**Amaç:** Her çalışmanın özeti, `price_history.run_id` kaynağı.
**Yazar:** Kerem. **Okur:** Kerem, Bilal (veri kalitesi kontrolü için).
**Güncelleme:** Her çalışmada bir satır eklenir, bitişte `finished_at`, `status` ve sayaçlar bir kez tamamlanır. Bu tablo append-only kuralının tek istisnasıdır: çalışma sırasında güncellenir.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `run_id` | INTEGER IDENTITY (PK) | hayır | Çalışma kimliği | `42` |
| `source` | TEXT | hayır | Çalışmanın kaynağı | `steam` |
| `started_at` | TIMESTAMPTZ | hayır | Başlangıç. `source = steam` satırlarında `price_history.collected_at` bu değerdir | `2026-12-11T09:00:00Z` |
| `finished_at` | TIMESTAMPTZ | evet | Bitiş. Çalışma sürerken boş | `2026-12-11T09:07:10Z` |
| `status` | TEXT | hayır | `running`, `success`, `partial`, `failed` | `success` |
| `rows_inserted` | INTEGER | hayır | Eklenen `price_history` satırı | `1200` |
| `error_count` | INTEGER | hayır | `ingestion_errors` satırı sayısı | `3` |
| `http_429_count` | INTEGER | hayır | 429 yanıt sayısı | `0` |

**Anahtarlar:** PK `run_id`.

**Kurallar:** `CHECK`: `status` yalnızca tablodaki dört değerden biri olabilir, sayaçlar negatif olamaz.

## `ingestion_errors`

**Amaç:** Hatalı, eksik veya fiyatsız API yanıtlarının ham kaydı. Temiz tablolardan ayrı katman.
**Yazar:** Kerem. **Okur:** Kerem, Bilal (gerekirse).
**Güncelleme:** Her hatalı yanıtta bir satır. Append-only.

| ad | tip | boş olabilir mi | açıklama | örnek |
|---|---|---|---|---|
| `error_id` | BIGINT IDENTITY (PK) | hayır | Teknik kimlik | `1` |
| `run_id` | INTEGER (FK → `collection_runs`) | evet | Hatayı üreten çalışma | `42` |
| `source` | TEXT | hayır | Kaynak | `steam` |
| `endpoint` | TEXT | hayır | Çağrılan endpoint | `appdetails` |
| `request_params` | JSONB | hayır | İstek parametreleri, anahtar içermez | `{"appids":"570","cc":"tr"}` |
| `http_status` | INTEGER | evet | HTTP kodu. İstek hiç tamamlanmadıysa boş | `429` |
| `body` | TEXT | evet | Ham yanıt gövdesi, geldiği gibi. Hatalı yanıt geçerli JSON olmayabilir (örn. HTML hata sayfası) | `{...}` |
| `error_type` | TEXT | hayır | `http_429`, `http_error`, `no_price_overview`, `invalid_price`, `parse_error` | `http_429` |
| `fetched_at` | TIMESTAMPTZ | hayır | İstek zamanı | `2026-12-11T09:03:00Z` |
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
| `currency` | TEXT | hayır | `reference_price` birimi | `USD` |
| `scored_at` | TIMESTAMPTZ | hayır | Skorun üretildiği zaman | `2026-12-11T10:00:00Z` |
| `reference_price` | INTEGER | hayır | Kullanılan referans fiyat, alt birim. Kesin hesabı Aşama 6'da belirlenir (`DEC-014`) | `1799` |
| `is_good_deal` | BOOLEAN | hayır | İyi fırsat mı. Tanım `DEC-014`, eşikler Aşama 6'da belirlenir | `true` |
| `deal_score` | NUMERIC(4,3) | hayır | 0 ile 1 arası skor | `0.82` |
| `historical_low_gap` | INTEGER | evet | Mevcut fiyat ile tarihî en düşük fark, alt birim | `150` |
| `predicted_next_discount` | NUMERIC | evet | İlk sürümde boş olabilir. Anlamı ve birimi TODO: karar bekliyor | `null` |
| `model_version` | TEXT | hayır | Skoru üreten yöntem sürümü | `rule_v1` |
| `data_range_start` | TIMESTAMPTZ | hayır | Analizde kullanılan veri başlangıcı | `2026-12-01T00:00:00Z` |
| `data_range_end` | TIMESTAMPTZ | hayır | Analizde kullanılan veri sonu | `2026-12-11T00:00:00Z` |

**Anahtarlar:** PK `(game_id, cc, scored_at, model_version)`.

**Kurallar:** `CHECK`: `deal_score` 0 ile 1 arası, `data_range_start <= data_range_end`.

## Değişiklik geçmişi

| Tarih | Tablo | Değişiklik | Onaylayanlar |
|---|---|---|---|
| 2026-12-11 | tümü | İlk sürüm | TODO: Kerem ve Bilal onayı PR'da |
| 2027-01-01 | tümü | Tipler PostgreSQL'e göre kesinleşti, `CHECK` kuralları eklendi, örnekler `USD` oldu | TODO: Bilal onayı PR'da |
| 2027-01-01 | `price_history` | `itad` kaynağı ve kaynağa göre `collected_at` anlamı eklendi | TODO: Bilal onayı PR'da |
| 2027-01-01 | `game_tags` | Yeni tablo | TODO: Bilal onayı PR'da |
| 2027-01-01 | `discount_scores` | `UNIQUE` anahtar `PRIMARY KEY` oldu | TODO: Bilal onayı PR'da |
