# design.md: Mimari ve teknik tasarım

Sahibi: Kerem · Son güncelleme: 2026-12-12

**Kritik kurallar**
- Bu dosya "nasıl?" sorusunu yanıtlar. Neden: `intent.md`. Veri yapısı: `SCHEMA.md`. Şema ayrıntıları burada tekrar edilmez.
- Onaylanmamış teknoloji kararı uygulanmaz. Karar bekleyen yerler `TODO: karar bekliyor` ile işaretlidir ve kararlar çıktıkça PR ile güncellenir. Kararların kaydı: `DECISIONS.md`.
- Ücretli servis, alternatifleri ve maliyeti sunulup kullanıcı onayı alınmadan kullanılmaz.
- Bu dosya PR ile değişir, Bilal onaylar.

## Mimari ve veri akışı

Diyagram seçilen mimariyi ve veri akışını gösterir (`DEC-009`..`DEC-013`).

```mermaid
flowchart LR
    SCH["GitHub Actions cron<br/>(DEC-010)"] -->|tetikler| COL["collector/<br/>Steam Store çağrıları"]
    STEAM["Steam Store<br/>herkese açık endpoint'ler"] -->|fiyat yanıtı| COL
    COL -->|geçerli kayıt| PIPE["pipeline/<br/>temizleme + veri kalitesi"]
    COL -->|hatalı veya eksik yanıt| ERR["ingestion_errors"]
    PIPE -->|games, price_history,<br/>collection_runs| DB[("Neon PostgreSQL<br/>(DEC-009)")]
    PIPE -->|hata| ERR
    ERR --> DB
    HIST["IsThereAnyDeal API v2<br/>(Aşama 4, DEC-011)"] -.->|tek seferlik aktarım| PIPE
    DB -->|okur| NB["notebooks/ ve analysis/<br/>Bilal"]
    NB -->|discount_scores<br/>yazma yolu: TODO| DB
    DB -->|günlük statik export| WEB["web/<br/>Statik site + Cloudflare Pages<br/>(DEC-013)"]
```

**Akış özeti:**
1. Zamanlayıcı collector'ı çalıştırır. Her çalışma için `collection_runs` satırı açılır.
2. Collector Steam Store endpoint'lerinden `TR` fiyatlarını okur.
3. Pipeline yanıtı temizler ve kalite kontrollerinden geçirir. Geçerli kayıt temiz tablolara, hatalı kayıt `ingestion_errors` tablosuna gider.
4. Bilal'in notebook'ları temiz tabloları okur, skoru `discount_scores` formatında üretir.
5. Web, temiz tabloları ve `discount_scores` tablosunu okur.

Tablo tanımları, anahtarlar ve veri kuralları: [`SCHEMA.md`](SCHEMA.md).

## Bileşenler

| Bileşen | Sahibi | Sorumluluk |
|---|---|---|
| Collector (`collector/`) | Kerem | Steam endpoint'lerine istek atar, ham yanıtı pipeline'a verir |
| Pipeline (`pipeline/`) | Kerem | Fiyat ve para birimi temizleme, veri kalitesi kontrolü, veritabanına yazma |
| Depolama (`db/`) | Kerem | Şema uygulaması, bağlantı (Neon PostgreSQL, `DEC-009`) |
| Analiz (`notebooks/`, `analysis/`) | Bilal | EDA, skor ve model. Ham veriye dokunmaz |
| Web (`web/`) | Kerem | Veriyi ve skoru gösterir (statik ön-derleme + Cloudflare Pages, `DEC-013`) |
| Zamanlayıcı | Kerem | Collector'ı düzenli çalıştırır (GitHub Actions cron, `DEC-010`) |

## Teknoloji seçimleri

| Alan | Seçim | Gerekçe | Durum |
|---|---|---|---|
| Dil | Python | Collector, pipeline ve analiz aynı dilde | Onaylandı |
| Paket yönetimi | `uv` | Ekip kararı | Onaylandı |
| Test | `pytest` | Ekip kararı | Onaylandı |
| Analiz | pandas, notebook | Bilal'in çalışma biçimi | Onaylandı |
| Loglama | Python `logging` | Standart kütüphane, ek bağımlılık yok | Onaylandı |
| Veri kaynağı | Steam Store herkese açık endpoint'leri | API anahtarı gerekmiyor, ücretsiz (`cc=tr` → MENA-USD canlı doğrulandı) | Onaylandı |
| Depolama | Neon PostgreSQL (Free) | 1 GB, kart yok, auto-sleep/wake, tam SQL (`DEC-009`) | Onaylandı (PR ile) |
| Zamanlama | GitHub Actions cron | Public repoda sınırsız, doğrudan `uv` ile çalışır (`DEC-010`) | Onaylandı (PR ile) |
| Site | Statik ön-derleme + Cloudflare Pages (Free) | Sınırsız statik trafik, uyku yok, DB'ye yük binmez (`DEC-013`) | Onaylandı (PR ile) |
| Harici tarihsel veri | IsThereAnyDeal (ITAD) API v2 | `country=TR` ve Steam (`shop=61`) canlı doğrulandı, ücretsiz (`DEC-011`) | Onaylandı (PR ile) |

**Steam endpoint bilgisi (resmî doğrulama yok, canlı gözlem: 2026-12-12):**
- Steam Store endpoint'leri (`appdetails`, `featuredcategories`) resmî olarak belgelenmemiştir, kararlılık varsayılmaz.
- 2026-12-12 canlı testinde doğrulananlar: `cc=tr` sorgusu `currency: "USD"` (MENA-USD) ve `initial`/`final` alanlarını sent cinsinden tamsayı döner; `filters=price_overview` ile birden fazla `appids` tek istekte sorgulanabilir (`1091500,1245620,292030`); `featuredcategories/?cc=tr` anahtarsız çalışır (bazı kalemler paket/bundle olabileceğinden `type` kontrolü gerekir).
- Hâlâ doğrulanmayan: yaklaşık 200 istek / 5 dakika / IP hız sınırı topluluk gözlemidir, resmî limit gibi koda sabitlenmez (TODO: doğrulanmalı).
- Kullanım koşulları ve `robots.txt` kurallarına uyulur.

Ücretsiz servis seçilirken şunlar araştırılıp `DECISIONS.md` kaydına yazılır: kullanım limiti, aylık istek veya işlem sınırı, uykuya geçme ve kota kısıtları, kart bilgisi gerekliliği, ücretlendirmeye geçme ihtimali.

## Klasör yapısı

```text
collector/     # Kerem
pipeline/      # Kerem
db/            # Kerem
web/           # Kerem
notebooks/     # Bilal
analysis/      # Bilal
data/          # Snapshot'lar, büyük dosyalar Git'e girmez
docs/
memory/
.agents/
  rules/
  skills/
```

Klasör sahipliği ve çalışma kuralları: [`AGENTS.md`](../AGENTS.md). Klasörlerin içindeki modül yapısı TODO: karar bekliyor, ilk collector PR'ında netleşir ve bu dosya güncellenir.

## Hata yönetimi

- **429 yanıtı:** Üstel geri çekilme (backoff) ve yeniden deneme sınırı uygulanır. Sınır değerleri `.agents/rules/data-engineering.md` içinde tanımlanır. Her yeniden deneme `retry_count` alanına ve `http_429_count` sayacına işlenir.
- **Hatalı veya eksik yanıt:** Temiz tablolara yazılmaz, `ingestion_errors` tablosuna ham haliyle kaydedilir. Hata türleri: [`SCHEMA.md`](SCHEMA.md).
- **Tek oyunun hatası çalışmayı durdurmaz:** Hata kaydedilir, collector sonraki oyuna geçer. Çalışma sonunda `collection_runs.status` ve sayaçlar güncellenir (`success`, `partial`, `failed`).
- **Tekrar çalıştırma:** Aynı çalışma tekrarlanırsa çift kayıt oluşmaz (idempotent yazma, kural `SCHEMA.md`'de).
- **Veri kalitesi:** Her çalışmada kontroller koşar. Kurallar ve eşikler `.agents/rules/data-engineering.md` ve roadmap Aşama 5'te.
- **Hatanın bildirilmesi:** TODO: karar bekliyor (roadmap Aşama 5).

## Loglama

- Python `logging`, konsola yazar. Log dosyası ve harici log servisi yok.
- Kalıcı hata kaydı `ingestion_errors`, çalışma özeti `collection_runs` tablosundadır.
- Loglara API anahtarı, token veya şifre yazılmaz.
- Seviye kullanımı: `INFO` çalışma başı/sonu ve özet sayılar, `WARNING` tekrar deneme ve kurtarılabilir hata, `ERROR` kaydedilen hata.

## Gizli bilgiler

Anahtar, şifre ve token yalnızca `.env` dosyasında durur, `.gitignore` içindedir. Kodda veya dokümanda yer almaz.
