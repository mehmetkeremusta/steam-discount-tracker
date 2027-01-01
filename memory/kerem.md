# memory/kerem.md

Sahibi: Kerem · Son güncelleme: 01-01-2027

**Kritik kurallar**
- Bu dosyaya yalnızca Kerem'in ajanı yazar. Bilal'in dosyasını (`memory/bilal.md`) sadece oku.
- Kalıcı kararlar buraya değil, `docs/DECISIONS.md` dosyasına yazılır.
- Dosyayı yarım sayfa civarında tut. İki haftadan eski kayıtları sil veya tek satırda özetle.
- API anahtarı, şifre veya token yazma.
- Tarih biçimi: `GG-AA-YYYY` (örn. 11-12-2026).

## Şu anki durum

Aşama 1 kapandı: PR #2 (`DEC-014`..`DEC-017`) onaylandı ve `main`'e birleştirildi. Aşama 2 sürüyor: şema `docs/stage-2-schema` branch'inde PostgreSQL'e göre güncellendi, Bilal'in onayı gerekiyor. Kod henüz yok.

## Son oturumda yapılanlar

- **01-01-2027:** PR #2 incelendi, `DEC-014` hakkında yorum yazıldı, birleştirildi. `SCHEMA.md`: PostgreSQL tipleri, `CHECK` kuralları, `itad` kaynağı, `collected_at` anlamı ve yeni `game_tags` tablosu. SQL gerçek PostgreSQL'de henüz denenmedi (Aşama 3). `uv` kuruldu.
- **12-12-2026:** Repo kuruldu, Aşama 1 araştırmaları ve `DEC-009`..`DEC-013` tamamlandı.

## Bilinen sorunlar

- Windows Git `schannel` TLS hatası (`SEC_E_UNTRUSTED_ROOT`) nedeniyle bu repoda `http.sslBackend=openssl` kullanılıyor.
- ITAD API anahtarı sohbete sızmıştı, 01-01-2027'de yenilendi (çözüldü). Anahtar yalnızca `.env` içinde durur.

## Sıradaki adım

1. Şema PR'ı (PR #3) açıldı, Bilal onaylayınca `main`'e birleştir.
2. Aşama 3 (04-01-2027 haftasında başlanacak): repo iskeleti (`pyproject.toml`, `uv`, `pytest`), Neon'da tablolar, ilk collector.

## Diğerine notlar

- **01-01-2027 (Bilal'e):** Şemada özellikle şunlara bak: (1) `game_tags`: tür dağılımın (`DEC-015`) için yeni tablo, (2) `collected_at`: ITAD satırlarında fiyat değişim zamanı, Steam satırlarında çalışma zamanı.
- **01-01-2027 (Bilal'e):** `DEC-014` sorusu PR #2 yorumunda: her indirimde aynı dip fiyata inen oyun iyi fırsat sayılmalı mı?
