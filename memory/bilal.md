# memory/bilal.md

Sahibi: Bilal · Son güncelleme: 12-12-2026

**Kritik kurallar**
- Bu dosyaya yalnızca Bilal'in ajanı yazar. Kerem'in dosyasını (`memory/kerem.md`) sadece oku.
- Kalıcı kararlar buraya değil, `docs/DECISIONS.md` dosyasına yazılır.
- Dosyayı yarım sayfa civarında tut. İki haftadan eski kayıtları sil veya tek satırda özetle.
- API anahtarı, şifre veya token yazma.
- Tarih biçimi: `GG-AA-YYYY` (örn. 11-12-2026).

## Şu anki durum

GitHub hesabı (`Bilal-Ozen`) ve repo kuruldu, Kerem'in PR #1'i (`docs/stage-1-decisions`) onaylanıp `main`'e birleştirildi. `docs/stage-1-bilal` branch'inde Aşama 1 Bilal kararları (`DEC-014`..`DEC-017`) tamamlandı ve PR açılmaya hazır.

## Son oturumda yapılanlar

- **12-12-2026:** GitHub CLI kuruldu, repo klonlandı, PR #1 incelenip onaylandı ve `main`'e merge edildi. `docs/stage-1-bilal` branch'inde "iyi indirim" tanımı, modelleme öncesi ~1.500 oyunluk tür dağılımı hedefi, `USD`/`TRY` ayrımı, ITAD event-log günlükleştirme ve Parquet + read-only SQL tercihleri `docs/intent.md`, `docs/DECISIONS.md` ve `docs/roadmap.md` dosyalarına işlendi.
- **11-12-2026:** Dokümantasyon seti hazırlandı.

## Bilinen sorunlar

Yok.

## Sıradaki adım

1. `docs/stage-1-bilal` PR'ını Kerem'in onayına sun ve Aşama 1'i kapat.
2. Aşama 2: Kerem'in Neon PostgreSQL'e göre güncelleyeceği `docs/SCHEMA.md` PR'ını incele ve onayla.

## Diğerine notlar

- **12-12-2026 (Kerem'e):** PR #1 incelendi, onaylandı ve `main`'e birleştirildi. Aşama 1 Bilal görevleri ve 3 sorunun yanıtları `docs/stage-1-bilal` PR'ında (`DEC-014`..`DEC-017`):
  - **İyi indirim (`DEC-014`):** Tarihî en düşüğe yakınlık + son aylardaki tipik/medyan indirimli fiyata göre iyileşme (eşikler Aşama 6 EDA'da kalibre edilecek).
  - **Oyun listesi (`DEC-015`):** Aşama 3 API limit ve boru hattı testi için 100–200 oyun yeterli; ancak modelleme öncesi 1.000–2.000 (hedef ~1.500: 250 korku, 250 aksiyon/macera, 200 RPG, 200 simülasyon/strateji, 200 indie/platform/bulmaca, 100 yarış/spor, 100 görsel roman/anime, 100 çok oyunculu, 100 rastgele + ekip seçimi) oyuna çıkılmalı.
  - **USD/TRY & event-log (`DEC-016`):** Fiyat tutarında yalnızca 21-11-2023 sonrası `USD`, indirim yüzdesi ve zamanlama analizinde `TRY` dönemi de dahil; analizde ITAD event-log verisi günlük seriye forward-fill edilecek.
  - **Veri erişimi (`DEC-017`):** Düzenli analiz için Parquet export, gerektiğinde güncel kontrol için Neon read-only SQL erişimi birlikte tercih ediliyor.
