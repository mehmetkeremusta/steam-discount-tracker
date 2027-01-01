# roadmap.md: Plan

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2026-12-12

**Kritik kurallar**
- Bu dosya planı tutar, anlık durumu tutmaz. Güncel ilerleme `memory/kerem.md` ve `memory/bilal.md` dosyalarındadır.
- Bir görev bitince kutucuğu `- [x]` yap. Aşama "bitti" kriteri sağlanmadan aşamayı kapatma.
- Aşamalara tarih yazılmaz. Sıra ve bağımlılık geçerlidir.
- Bu dosya PR ile değişir, diğer kişi onaylar.
- Kalıcı kararlar `DECISIONS.md` dosyasına yazılır, burada tekrar edilmez.

## Aşama 1: Karar toplantısı ve araştırma

**Bitti kriteri:** Aşağıdaki 5 açık karar ve tarihsel veri araştırması sonuçlandı, her biri `DECISIONS.md` içinde kayıtlı ve iki kişi onayladı.

**Bağımlılık:** Yok.

- [x] "İyi indirim" tanımı (Bilal). Sonucu `intent.md` terimler bölümüne de işlenir. → Hibrit kural tanımı (`DEC-014`, `intent.md`).
- [x] Veri depolama: ücretsiz PostgreSQL mi, CSV/Parquet snapshot mı (Kerem). → Neon PostgreSQL (`DEC-009`).
- [x] Zamanlama: GitHub Actions cron mı, başka ücretsiz seçenek mi (Kerem). → GitHub Actions cron (`DEC-010`).
- [x] Takip edilecek oyun listesinin nasıl belirleneceği (Kerem, Bilal görüş verir). → İlk testte 100–200 (`DEC-012`), modelleme öncesi 1.000–2.000 / ~1.500 tür dağılımlı oyun (`DEC-015`).
- [x] Site teknolojisi ve barındırma (Kerem). → Statik ön-derleme + Cloudflare Pages (`DEC-013`).
- [x] Tarihsel fiyat verisi kaynağı araştırması (Kerem): `TR` desteği, kapsanan tarih aralığı, oyun kapsamı, API koşulları, limitler, ücretsiz kullanım şartları, kullanım izinleri. Ücretli servis gerekirse kullanıcı onayı alınır. → IsThereAnyDeal API v2 canlı doğrulandı (`DEC-011`).

## Aşama 2: Şema onayı

**Bitti kriteri:** `docs/SCHEMA.md` PR'ı iki kişinin onayıyla `main`'e girdi ve veritabanı kararına göre tipler güncellendi.

**Bağımlılık:** Aşama 1 (veri depolama kararı).

- [ ] `SCHEMA.md` içindeki tipleri seçilen veritabanına göre kesinleştir (Kerem).
- [ ] `SCHEMA.md` içindeki `TODO: doğrulanmalı` maddelerini kapat (Kerem).
- [ ] Şema PR'ını incele ve onayla (Bilal).

## Aşama 3: İlk collector ve sınırlı oyun listesi

**Bitti kriteri:** Collector, sınırlı oyun listesi için `TR` fiyatlarını toplayıp `games`, `price_history`, `collection_runs` ve `ingestion_errors` tablolarına yazıyor. Aynı çalışma tekrarlandığında çift kayıt oluşmuyor. Testler geçiyor.

**Bağımlılık:** Aşama 2.

- [ ] Repo iskeleti: `pyproject.toml`, `uv`, `pytest` (Kerem).
- [ ] `AGENTS.md` komut bölümündeki `TODO` satırlarını gerçek komutlarla güncelle, PR ile (Kerem).
- [ ] Collector: istek nezaketi, 429 geri çekilme, fiyat temizleme (Kerem).
- [ ] Unit ve entegrasyon testleri (Kerem).
- [ ] Başlangıç oyun listesini yükle (Kerem).

## Aşama 4: Tarihsel veri aktarımı

**Koşullu aşama:** Aşama 1 araştırması uygulanabilir ve ücretsiz bir kaynak gösterirse yapılır. Gösterilmezse nedeni `DECISIONS.md`'ye yazılır ve aşama kapatılır.

**Bitti kriteri:** Tarihsel veri `price_history` içine `source` kolonuyla ayrılmış şekilde aktarıldı. Aktarım tekrarlanınca çift kayıt oluşmuyor. Aktarılan tarih aralığı kayıtlı.

**Bağımlılık:** Aşama 1, 2, 3.

- [ ] Aktarım betiği (Kerem).
- [ ] `collected_at` değerinin tarihsel veri için anlamını kesinleştir, `SCHEMA.md` güncellemesi PR ile (Kerem, Bilal onaylar).
- [ ] Aktarılan verinin kapsamını kontrol et: oyun sayısı, tarih aralığı, boşluklar (Bilal).

## Aşama 5: Zamanlama ve veri kalitesi kontrolü

**Bitti kriteri:** Collector zamanlanmış çalışıyor. Her çalışmada veri kalitesi kontrolleri koşuyor ve başarısızlık görünür oluyor. Kontrol eşikleri belirlendi (TODO: karar bekliyor).

**Bağımlılık:** Aşama 3. Aşama 4 ile paralel yürüyebilir.

- [ ] Zamanlama kurulumu (Kerem).
- [ ] Her çalışmada kalite kontrolleri: fiyat boş mu, ürün sayısında ani düşüş var mı, beklenmeyen para birimi var mı (Kerem).
- [ ] Başarısız çalışmanın nasıl bildirileceğini belirle (Kerem). TODO: karar bekliyor.

## Aşama 6: EDA ve kural tabanlı "iyi fırsat" skoru

**Bitti kriteri:** Fiyat davranışı analizi tamamlandı, "iyi fırsat" tanımı `intent.md`'ye işlendi ve skor notebook'ta üretiliyor. Gerekli minimum veri birikimi TODO: karar bekliyor, Bilal Aşama 1 araştırmasından sonra belirler.

**Bağımlılık:** Aşama 1 (tanım kararı), Aşama 5. Tarihsel veri varsa Aşama 4.

- [ ] Fiyat davranışı analizi (EDA) (Bilal).
- [ ] Kural tabanlı skorun notebook'ta tasarımı, yöntem, varsayım ve metrik ile (Bilal).
- [ ] Skoru `discount_scores` formatında üret (Bilal).

## Aşama 7: Skor tablosunu veritabanına alma

**Bitti kriteri:** `discount_scores` tablosu doldurulabiliyor, `model_version` ve veri aralığı kolonları dolu, Kerem tarafı okuyabiliyor.

**Bağımlılık:** Aşama 6.

- [ ] Skor çıktısını veritabanına yazan adım (Bilal skor üretir, Kerem yazma yolunu hazırlar). TODO: yazma yolu karar bekliyor.
- [ ] Okuma tarafını doğrula (Kerem).

## Aşama 8: Site MVP

**Bitti kriteri:** Site yayında. Takip edilen oyunlar için güncel fiyat, fiyat geçmişi ve "iyi fırsat" yorumu görünüyor.

**Bağımlılık:** Aşama 7, Aşama 1 (site teknolojisi kararı).

- [ ] Backend (Kerem).
- [ ] Frontend (Kerem).
- [ ] Kullanıcıya gösterilecek içerik ve yorum metinleri (Bilal).
- [ ] Deploy (Kerem).

## Aşama 9: Gelişmiş model ve bildirim (bonus)

**Bitti kriteri:** TODO: karar bekliyor.

**Bağımlılık:** Aşama 8.

- [ ] İndirim döngüsü tahmini modeli (Bilal).
- [ ] Bildirim (Kerem). Kapsamı `intent.md`'ye göre ayrıca kararlaştırılır.

## Backlog

- [ ] README: problem, yöntem ve bulgular bölümü (Bilal).
- [ ] Takip edilen oyun sayısını artırma (Kerem).
- [ ] Birden fazla bölge desteği. `intent.md` kapsamı değişirse (ortak karar).
