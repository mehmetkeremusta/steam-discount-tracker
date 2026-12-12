# git-rehberi.md: Projeye özel Git rehberi

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 12-12-2026

**Kritik kurallar**
- `main`'e doğrudan commit veya push yok. Herkes kendi branch'inde çalışır, iş bitince PR açar.
- Force push, `git reset --hard`, `git clean -fd` ve `git branch -D` komutlarını onay almadan çalıştırma.
- `.env`, API anahtarı ve `data/` içindeki snapshot'lar commit'e girmez.
- Aynı `.ipynb` dosyasına iki kişi birden dokunmaz.
- Temel Git kavramları anlatılmaz. Bu rehber yalnızca bu projedeki akışı ve komutları verir.

Komutlar Windows PowerShell'de çalışır. Oturum başı ve sonu adımları `.agents/skills/oturum-basla` ve `.agents/skills/oturum-bitir` içinde. Commit mesajı biçimi de orada. Burada tekrar edilmez.

## İlk kurulum

```powershell
git clone https://github.com/mehmetkeremusta/steam-discount-tracker.git
cd steam-discount-tracker
git config user.name "Ad Soyad"
git config user.email "mail@ornek.com"
```

`.env` dosyası repoda yoktur. Kendi makinende elle oluştur, içeriğini ortak kanaldan al, commit'leme. `.gitignore` içinde olduğunu kontrol et.

## Günlük akış

**1. Branch aç (ilk kez):**
```powershell
git switch main
git pull origin main
git switch -c feat/collector      # Bilal için örn. feat/analysis
```

**2. Çalışmaya başlarken `main`'deki değişiklikleri al (merge):**
```powershell
git fetch origin
git merge origin/main
```
Çalışma dizininde commit edilmemiş değişiklik varsa önce commit et veya ajana bildir.

**3. Commit:**
```powershell
git status
git add <dosya-veya-klasör>
git commit -m "feat: add price cleaning for collector"
```

**4. Push:**
```powershell
git push -u origin feat/collector   # ilk kez
git push                            # sonraki seferler
```

**5. PR:** GitHub web arayüzünden aç. Başlık ve açıklamayı ajan hazırlar (ne değişti, test sonuçları, şema veya ortak dosya değişikliği var mı). Ortak dosyalar (`AGENTS.md`, `docs/SCHEMA.md`, `docs/intent.md`, `docs/design.md`, `docs/roadmap.md`) değiştiyse PR'ı diğer kişiye onaya ata.

**6. PR merge edildikten sonra:**
```powershell
git switch main
git pull origin main
```
Eski branch'i silmek istersen önce onay al.

## Branch adları

`feat/<konu>` biçimi kullanılır (örn. `feat/collector`, `feat/analysis`). Düzeltme ve doküman için `fix/<konu>` ve `docs/<konu>` kullanılabilir.

## Çakışma çözümü

Merge sırasında çakışma çıkarsa:

```powershell
git status                 # çakışan dosyaları gösterir
```
1. Çakışan metin dosyasını aç, `<<<<<<<`, `=======`, `>>>>>>>` işaretlerini bulup doğru sürümü bırak, işaretleri sil.
2. `git add <dosya>` ve ardından `git commit` (merge commit'i).
3. Emin değilsen veya karışırsa: `git merge --abort`. Merge başlamadan önceki duruma döner.

Çakışma kendi klasörünün dışındaki bir dosyadaysa, o dosyanın sahibine sor.

**Notebook (`.ipynb`) çakışması:** JSON'u elle birleştirme. Kural ve adımlar `.agents/rules/analysis-notebooks.md` içinde.

## Geri alma

```powershell
git restore <dosya>                 # commit edilmemiş değişikliği geri al (değişiklik kaybolur)
git restore --staged <dosya>        # git add'i geri al
git revert <commit>                 # push edilmiş bir commit'i yeni commit ile geri al
```
Push edilmemiş son commit'i değiştirmek için `git commit --amend` kullanabilirsin. Push edilmiş commit'te kullanma.

## Sorun giderme

- **Push reddedildi:** Uzak branch ilerlemiş. `git fetch origin`, ardından `git merge origin/<branch>`. Force push yapma.
- **Yanlışlıkla `main`'desin:** Commit atmadan `git switch -c feat/<konu>` ile yeni branch'e geç. Değişiklikler yeni branch'e taşınır.
- **Gizli bilgi commit'lendi:** Push etme, ajana ve Kerem'e bildir. Push edildiyse anahtarı hemen yenile ve onay almadan geçmişi yeniden yazma.
