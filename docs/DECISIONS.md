# DECISIONS.md: Karar günlüğü

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2026-12-12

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

## DEC-009: Veri depolama olarak Neon PostgreSQL (Free)

- **Tarih:** 2026-12-12
- **Bağlam:** `games`, `price_history`, `collection_runs`, `ingestion_errors` ve `discount_scores` tabloları için ücretsiz, idempotent yazmayı (`ON CONFLICT DO NOTHING`) destekleyen ve iki kişinin kolayca erişebileceği bir depolama gerekiyor.
- **Değerlendirilen seçenekler:** Neon PostgreSQL (Free), Supabase PostgreSQL (Free — 500 MB, 7 gün düşük aktivitede manuel `pause`), Render PostgreSQL (Free — 30 gün sonra otomatik silinir, elendi), yalnızca CSV/Parquet snapshot.
- **Karar ve gerekçe:** Neon PostgreSQL (Free). Tam PostgreSQL desteği (`JSONB`, `UNIQUE`, `ON CONFLICT DO NOTHING`) sağlar ve Bilal için salt-okunur (read-only) kullanıcı açılabilir. Servis kısıtları (kontrol: 2026-12-12): 1 GB depolama/proje, 100 CU-saat/ay (~400 saat @ 0.25 CU), 5 GB/ay egress; 5 dk boşta kalınca otomatik *scale-to-zero* (yeni sorguda yüzlerce ms içinde otomatik uyanır, manuel açma gerekmez); kart bilgisi gerekmez; kota aşımında sürpriz fatura çıkmaz, bağlantı/yazma durur (Pro plan $19+/ay).
- **Ödünler:** İlk istekte birkaç yüz ms uyanma (cold start) gecikmesi yaşanır. Kota izlenmelidir.
- **Durum:** Kabul edildi

## DEC-010: Zamanlama olarak GitHub Actions cron

- **Tarih:** 2026-12-12
- **Bağlam:** Collector'ın günlük düzenli çalışması gerekiyor. Repo Public olarak açıldı (`mehmetkeremusta/steam-discount-tracker`).
- **Değerlendirilen seçenekler:** GitHub Actions `schedule` (cron), Cloudflare Workers Cron (10 ms CPU limiti ve Python collector çalıştıramama nedeniyle uygun değil), harici HTTP cron (cron-job.org — yalnızca tetikleyici).
- **Karar ve gerekçe:** GitHub Actions `schedule` (cron). Python collector `uv` ile doğrudan çalıştırılır ve çalışma logları saklanır. Servis kısıtları (kontrol: 2026-12-12): Public repoda standart runner'larda dakika limiti yok (ücretsiz); kart bilgisi gerekmez; ücretlendirme riski yok (repo Public kaldığı sürece). Saat başı yoğunluğundan kaçınmak için küsuratlı bir UTC saati seçilir.
- **Ödünler:** Public repoda 60 gün boyunca kod commit'i atılmazsa GitHub zamanlanmış workflow'ları otomatik kapatır; proje durgunlaşırsa harici ücretsiz tetikleyici (`workflow_dispatch`) eklenebilir. Cron 5–30 dk gecikmeli tetiklenebilir.
- **Durum:** Kabul edildi

## DEC-011: Tarihsel fiyat verisi kaynağı olarak IsThereAnyDeal (ITAD) API v2

- **Tarih:** 2026-12-12
- **Bağlam:** Steam Store API'nin fiyat geçmişi sağlamadığı doğrulandı (`DEC-008`). Aşama 4 için `TR` destekli, yasal ve ücretsiz bir harici kaynak araştırıldı.
- **Değerlendirilen seçenekler:** IsThereAnyDeal (ITAD) API v2, SteamDB (public API yok, otomatik scraping ToS ile yasak — elendi), CheapShark (TR/MENA fiyatlandırması yok ve affiliate linki zorunlu, `intent.md` ile çelişir — elendi).
- **Karar ve gerekçe:** IsThereAnyDeal API v2 (`source = 'itad'`). 2026-12-12 tarihinde `country=TR` ve `shops=61` (Steam) ile 2 oyun (`1091500`, `292030`) üzerinde canlı doğrulandı: 21 Kasım 2023 sonrası 64–65 fiyat değişim kaydı döndü, `USD` (MENA-USD) fiyatları Steam Store API ile birebir eşleşti ve alt birim tamsayı (`amountInt`) verdi. Servis kısıtları: ücretsiz, kart bilgisi gerekmez, ücretsiz API anahtarı `.env` içinde saklanır; hız limiti 3 günlük pencerede sezgisel takip edilir, kaynak atfı (attribution) beklenir. Aşama 4 uygulanacaktır.
- **Ödünler:** ITAD günlük snapshot yerine yalnızca fiyat değişim olaylarını (event log) döner ve `timestamp` UTC dışındaki saat dilimiyle (`+01:00`) gelir (aktarımda UTC'ye çevrilir). 21 Kasım 2023 öncesi `TRY`, sonrası `USD` döner; analizde farklı para birimleri karıştırılmamalı ve event-log ile günlük snapshot farkı gözetilmelidir.
- **Durum:** Kabul edildi

## DEC-012: Başlangıç oyun listesi için hibrit strateji (100–200 oyun)

- **Tarih:** 2026-12-12
- **Bağlam:** `DEC-006` gereği ilk aşamada sınırlı oyun listesi ile başlanacak. API anahtarı gerektirmeyen, Türkiye'deki oyuncular için anlamlı ve indirim çeşitliliği yüksek bir liste gerekiyor.
- **Değerlendirilen seçenekler:** Yalnızca manuel liste, yalnızca SteamSpy top 100, Steam Web API `ISteamChartsService` (API key gerektirir), hibrit kaynak (Steam `featuredcategories` + SteamSpy + manuel seed).
- **Karar ve gerekçe:** 100–200 oyunluk hibrit başlangıç listesi: (1) Steam Store `featuredcategories/?cc=tr` (`top_sellers` ve `specials`, anahtarsız; 2026-12-12'de doğrulandı), (2) SteamSpy `top100in2weeks` ve `top100forever` (anahtarsız), (3) Kerem ve Bilal'in seçtiği 30–50 oyunluk çekirdek seed listesi. Kalıcı ücretsiz oyunlar (`is_free = true`) `DEC-005` gereği filtrelenir; paket/bundle (`type != game`) kayıtları ayıklanır.
- **Ödünler:** Başlangıçta tüm Steam kataloğu kapsanmaz; oyun sayısı Backlog'da artırılır. Bilal'in analiz çeşitliliği görüşü doğrultusunda seed listesi genişletilebilir.
- **Durum:** Kabul edildi

## DEC-013: Site mimarisi ve barındırma olarak statik ön-derleme + Cloudflare Pages (Free)

- **Tarih:** 2026-12-12
- **Bağlam:** Aşama 8'de fiyat geçmişini ve "iyi fırsat" skorlarını gösteren ücretsiz bir web sitesi yayınlanacak. Kullanıcı hesabı veya yazma işlemi kapsam dışıdır (`intent.md`), veriler günde bir kez güncellenir.
- **Değerlendirilen seçenekler:** Statik ön-derleme (JSON/SSG) + Cloudflare Pages (Free), GitHub Pages (Free — 100 GB/ay, ticari kullanım yasak), Vercel Hobby (100 GB/ay, yalnızca kişisel/ticari olmayan), Render Free Web Service (FastAPI — 15 dk boşta kalınca uyur, 30–60 sn uyanma gecikmesi).
- **Karar ve gerekçe:** Statik ön-derleme + Cloudflare Pages (Free). Günlük collector ve skor çalışmasının ardından site verisi statik JSON/sayfa olarak üretilip yayınlanır; böylece ziyaretçi trafiği Neon veritabanının 100 CU-saat ve 5 GB egress kotasını tüketmez ve backend uyku gecikmesi yaşanmaz. Servis kısıtları (kontrol: 2026-12-12): statik varlıklarda sınırsız bant genişliği ve istek, 500 build/ay, 20.000 dosya/deploy; uyku yok; kart bilgisi gerekmez; ticari kullanım serbest; ücretlendirme riski düşük.
- **Ödünler:** Site gerçek zamanlı değil, son günlük çalışma kadar günceldir. Frontend çerçeve/araç seçimi Aşama 8'de netleştirilir.
- **Durum:** Kabul edildi

## DEC-014: "İyi indirim" (gerçek fırsat) tanımı olarak hibrit kural yaklaşımı

- **Tarih:** 2026-12-12
- **Bağlam:** Projenin temel sorusunu ("şimdi alınmaya değer mi?") yanıtlamak ve Aşama 6'daki `discount_scores` skoruna zemin hazırlamak için "iyi indirim" tanımı gerekiyor (roadmap Aşama 1).
- **Değerlendirilen seçenekler:** (1) Yalnızca tarihî en düşük fiyata yakınlık, (2) Yalnızca son aylardaki medyan/tipik indirimli fiyata göre durum, (3) İkisinin birleşimi, (4) İndirim döngüsü tahmini.
- **Karar ve gerekçe:** Tarihî en düşüğe yakınlık ile son aylardaki tipik/medyan fiyata göre iyileşmenin birleşimi (Bilal kararı). Bir indirimin gerçek fırsat sayılması için güncel fiyat hem tarihî en düşüğe yakın olmalı hem de yakın dönemdeki tipik indirimlerden daha avantajlı olmalıdır. İlk sürümde kural tabanlı uygulanır; sayısal eşikler ve pencere süresi Aşama 6 EDA sonrasında veriyle kalibre edilir. İndirim döngüsü tahmini bonus aşamaya (`Aşama 9`) bırakılmıştır. Terim tanımı: [`intent.md`](intent.md).
- **Ödünler:** İki şart birlikte arandığı için eşikler dikkatli ayarlanmazsa "iyi fırsat" sayısı düşük kalabilir; kalibrasyon Aşama 6'da yapılacaktır.
- **Durum:** Kabul edildi

## DEC-015: Modelleme öncesi oyun listesinin tür dağılımlı 1.000–2.000 oyuna ölçeklenmesi

- **Tarih:** 2026-12-12
- **Bağlam:** `DEC-012` kapsamında seçilen 100–200 oyunluk liste Aşama 3'teki boru hattı kurulumu ve Steam/ITAD API limit testleri için uygundur, ancak analiz ve model eğitimi için yetersizdir (Bilal değerlendirmesi).
- **Değerlendirilen seçenekler:** Tüm aşamaları 100–200 oyunla sürdürme, başlangıçtan itibaren 1.500 oyunla başlama, aşamalı geçiş (Aşama 3 testinde 100–200, modelleme aşaması öncesi 1.000–2.000 oyun).
- **Karar ve gerekçe:** Aşamalı ölçekleme. Aşama 3'te boru hattı ve API limitleri `DEC-012` kapsamındaki 100–200 oyunla doğrulanır; modelleme ve kapsamlı analiz aşamasına geçilmeden önce liste 1.000–2.000 oyuna çıkarılır. Bilal'in önerdiği hedef ~1.500 oyunluk tür dağılımı: popüler oyunlar arasından 250 korku, 250 aksiyon/macera, 200 RPG, 200 simülasyon/strateji, 200 indie/platform/bulmaca, 100 yarış/spor, 100 görsel roman/anime, 100 çok oyunculu ve 100 rastgele + ekip seçimi.
- **Ödünler:** 1.500 oyunun günlük toplama süresi, Steam/ITAD hız limitleri ve Neon PostgreSQL 1 GB depolama kotası üzerindeki etkisi Aşama 3 testlerinden sonra Kerem tarafından doğrulanmalıdır.
- **Durum:** Kabul edildi

## DEC-016: Tarihsel analizde USD/TRY ayrımı ve event-log serisinin günlükleştirilmesi

- **Tarih:** 2026-12-12
- **Bağlam:** `DEC-011` canlı testlerinde ITAD verisinin 21-11-2023 öncesi `TRY`, sonrası `USD` döndüğü ve yalnızca fiyat değişim olaylarını (*event log*) kaydettiği; kendi collector'ımızın ise günlük *snapshot* üreteceği belirlendi.
- **Değerlendirilen seçenekler:** Para birimi için yalnızca `USD` dönemi vs `TRY` döneminin yüzdeler için kullanımı; event-log için kaynakları ayırma vs analizde günlük seriye genişletme.
- **Karar ve gerekçe:** (1) Fiyat tutarı hesaplarında (tarihî en düşük fiyat, referans fiyat, farklar) yalnızca **21 Kasım 2023 sonrası `USD` (MENA-USD)** dönemi kullanılır. Eski `TRY` dönemindeki kayıtlar yalnızca indirim yüzdesi (`discount_percent`) ve indirim zamanlaması analizlerine dahil edilebilir. (2) Analiz katmanında (`notebooks/`, `analysis/`) ITAD event-log kayıtları bir sonraki fiyat değişimine kadar sabit varsayılarak günlük seriye doldurulur (forward-fill); böylece günlük snapshot verisiyle zaman ağırlıklı tutarlılık sağlanır. Veritabanındaki ham veri (`price_history`) değiştirilmez.
- **Ödünler:** 2023 öncesi kur/enflasyon farkı nedeniyle eski fiyat tutarları doğrudan kullanılmaz; analiz kodunda dönem ve kaynak dönüşümü açıkça uygulanmalıdır.
- **Durum:** Kabul edildi

## DEC-017: Analiz için veri erişim biçimi (Parquet export + read-only SQL)

- **Tarih:** 2026-12-12
- **Bağlam:** Neon PostgreSQL (`DEC-009`) üzerinde tutulacak verilerin Bilal tarafından `notebooks/` ve `analysis/` çalışmalarında nasıl okunacağı belirlenmelidir.
- **Değerlendirilen seçenekler:** Yalnızca salt-okunur (`read-only`) SQL bağlantısı, yalnızca Parquet dışa aktarım, ikisinin birlikte sağlanması.
- **Karar ve gerekçe:** Hibrit erişim (Parquet export + read-only SQL). Düzenli EDA ve modelleme çalışmaları hız, tekrarlanabilirlik ve Neon CU-saat/egress kotasını korumak için periyodik Parquet dışa aktarımı üzerinden yürütülür; anlık veya güncel tablo kontrolleri gerektiğinde Neon üzerinde salt-okunur (`read-only`) SQL erişimi de sağlanır.
- **Ödünler:** Kerem tarafında salt-okunur veritabanı kullanıcısının ve Parquet dışa aktarım akışının hazırlanması gerekir.
- **Durum:** Kabul edildi
