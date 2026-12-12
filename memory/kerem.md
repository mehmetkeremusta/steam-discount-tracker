# memory/kerem.md

Sahibi: Kerem · Son güncelleme: 12-12-2026

**Kritik kurallar**
- Bu dosyaya yalnızca Kerem'in ajanı yazar. Bilal'in dosyasını (`memory/bilal.md`) sadece oku.
- Kalıcı kararlar buraya değil, `docs/DECISIONS.md` dosyasına yazılır.
- Dosyayı yarım sayfa civarında tut. İki haftadan eski kayıtları sil veya tek satırda özetle.
- API anahtarı, şifre veya token yazma.
- Tarih biçimi: `GG-AA-YYYY` (örn. 11-12-2026).

## Şu anki durum

GitHub reposu (`mehmetkeremusta/steam-discount-tracker`, Public) açıldı ve ilk dokümanlar `main`'e push edildi. Roadmap Aşama 1'deki Kerem araştırma görevleri tamamlandı; Steam `cc=tr` ve IsThereAnyDeal (ITAD) API v2 canlı doğrulandı. Kararlar (`DEC-009`..`DEC-013`) `docs/stage-1-decisions` branch'inde PR için hazırlandı.

## Son oturumda yapılanlar

- **12-12-2026:** 12 `.md` dosyasındaki bozuk Markdown kaçışları temizlendi. Public GitHub reposu ve `.gitignore` kuruldu. Aşama 1 araştırmaları tamamlandı, Steam `appdetails`/`featuredcategories` (`cc=tr` → MENA-USD) ve ITAD API v2 (`country=TR`, `shops=61`) canlı doğrulandı. `docs/stage-1-decisions` branch'inde `DECISIONS.md`, `design.md`, `git-rehberi.md` ve `roadmap.md` güncellendi.
- **11-12-2026:** Dokümantasyon seti hazırlandı.

## Bilinen sorunlar

- Windows Git `schannel` TLS hatası (`SEC_E_UNTRUSTED_ROOT`) nedeniyle bu repoda `http.sslBackend=openssl` kullanılıyor.
- ITAD API key `.env` içine eklendi; sohbete sızdığı için panelden yenilenmesi (rotate) önerildi.

## Sıradaki adım

1. `docs/stage-1-decisions` PR'ını Bilal ile inceleyip onayla ve `main`'e merge et (Bilal'i repoya collaborator ekle + `main` branch protection aç).
2. Aşama 2: `docs/SCHEMA.md` tiplerini Neon PostgreSQL'e göre kesinleştir, örnek para birimini (`USD`) ve doğrulanan maddeleri güncelle, Bilal'in onayına sun.

## Diğerine notlar

- **12-12-2026 (Bilal'e):** `docs/stage-1-decisions` PR'ında `DEC-009`..`DEC-013` (Neon PostgreSQL, GitHub Actions cron, ITAD API v2, hibrit 100–200 oyun listesi, statik site + Cloudflare Pages) onayına sunuldu.
- **12-12-2026 (Bilal'e):** Aşama 1 kapanışı için "İyi indirim" tanımı (`intent.md` + `DECISIONS.md`) ve hibrit oyun listesi (`DEC-012`) hakkında görüşün bekleniyor.
- **12-12-2026 (Bilal'e):** Canlı test bulguları: (1) Steam `cc=tr` artık `USD` (MENA-USD) dönüyor; ITAD'da 21-11-2023 öncesi `TRY`, sonrası `USD` geliyor (analizde yalnızca `USD` dönemi mi kullanılacak?). (2) ITAD fiyat değişim olayı (*event log*), kendi collector'ımız ise günlük *snapshot* üretecek; `price_history` analizinde bu ayrım gözetilmeli. (3) Neon PostgreSQL'den read-only SQL erişimi mi yoksa Parquet export mu tercih edersin?
