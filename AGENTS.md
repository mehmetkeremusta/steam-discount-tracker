# AGENTS.md

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2026-12-11

Steam oyun fiyatlarını günlük toplayıp geçmişini biriktiriyoruz. Analiz ederek "bu indirim gerçekten iyi mi, beklemeli miyim?" sorusuna cevap veren bir site yapıyoruz. Proje ücretsiz araçlarla, uçtan uca çalışacak şekilde geliştirilir.

## Başlamadan önce oku (bu sırayla)

1. `docs/intent.md`
2. `docs/design.md`
3. `docs/SCHEMA.md`
4. `docs/roadmap.md`
5. `docs/DECISIONS.md`
6. `memory/kerem.md` ve `memory/bilal.md`

Oturum başında `/oturum-basla`, bitirirken `/oturum-bitir` çalıştır.

## Kritik kurallar

- Emin değilsen varsayım yapma, sor.
- `main` branch'ine commit atma. Kendi branch'inde çalış, PR aç.
- `docs/SCHEMA.md` içindeki şemayı onaysız değiştirme.
- `.env` dosyasına dokunma. API anahtarı, şifre veya token hiçbir dosyaya yazılmaz.
- Ham veriyi silme.
- `docs/DECISIONS.md` içinde onaylanmamış mimari kararları uygulama.
- Ücretli servisi kullanıcı onayı olmadan ekleme.
- İş bitince kendi memory dosyanı güncelle.

## Teknoloji özeti

Python, paket yönetimi `uv`, test `pytest`. Veri depolama, zamanlama ve site teknolojisi: TODO: karar bekliyor (bkz. `docs/DECISIONS.md`).

## Komutlar (Windows PowerShell)

Repo ve `pyproject.toml` henüz yok. Aşağıdaki komutlar proje kurulunca geçerli olacak.

```powershell
# Kurulum
uv sync                      # TODO: pyproject.toml oluşunca doğrula

# Test
uv run pytest                # TODO: ilk testler yazılınca doğrula

# Collector çalıştırma
# TODO: karar bekliyor (collector giriş noktası belli değil)

# Veri kalitesi kontrolü
# TODO: karar bekliyor
```

## Klasör yapısı ve sahipleri

| Klasör | Sahibi | Not |
|---|---|---|
| `collector/` | Kerem | Veri toplama |
| `pipeline/` | Kerem | Temizleme, kalite kontrolü |
| `db/` | Kerem | Veritabanı |
| `web/` | Kerem | Backend + frontend |
| `notebooks/` | Bilal | Aynı `.ipynb` dosyasına iki kişi dokunmaz |
| `analysis/` | Bilal | EDA ve model |
| `data/` | ortak | Snapshot'lar ve büyük dosyalar Git'e girmez |
| `docs/` | ortak | Dosya sahipleri ilgili dosyanın başında yazar |
| `memory/` | kişisel | Yalnızca kendi dosyana yaz, diğerinin dosyasını sadece oku |
| `.agents/` | ortak | `rules/` ve `skills/` |

Başkasının klasöründe değişiklik gerekiyorsa değiştirme. İlgili kişinin memory dosyasına değil, kendi memory dosyandaki "Diğerine notlar" bölümüne yaz.

## Ortak dosyalar

`AGENTS.md`, `docs/SCHEMA.md`, `docs/intent.md`, `docs/design.md`, `docs/roadmap.md` sadece PR ile değişir. Diğer kişi onaylar.

## Kurallar ve skill'ler

- Rule dosyaları: `.agents/rules/data-engineering.md` (Kerem), `.agents/rules/analysis-notebooks.md` (Bilal).
- Skill'ler: `.agents/skills/oturum-basla/SKILL.md`, `.agents/skills/oturum-bitir/SKILL.md`.