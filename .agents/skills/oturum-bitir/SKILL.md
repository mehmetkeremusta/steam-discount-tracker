---
name: oturum-bitir
description: Çalışma oturumunu bitirir. Yapılan işi özetler, ilgili testleri çalıştırıp sonucu açıkça bildirir, kişinin kendi memory dosyasını günceller, commit mesajı önerir ve onay alarak push yapar. Kullanıcı oturumu bitirmek istediğinde veya /oturum-bitir yazdığında kullan.
---

# oturum-bitir: Oturum bitirme

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2026-12-11

**Kritik kurallar**
- Push, PR hazırlığı, force push, silme ve geri dönüşü zor işlemlerden önce kullanıcıdan açık onay al.
- `main` branch'ine commit atma veya push yapma.
- Force push yapma. Push reddedilirse dur ve kullanıcıya bildir.
- Testleri çalıştırmadıysan çalıştırılmış gibi raporlama. Başarısız testi gizleme.
- Yalnızca kendi memory dosyanı yaz, diğer kişinin dosyasına dokunma.
- Emin değilsen varsayım yapma, sor.

## Kullanım

Kullanıcı mesaj kutusuna `/oturum-bitir` yazarak çağırabilir. Aşağıdaki adımları sırayla uygula.

## Adımlar

### 1. Yapılan işi özetle

Bu oturumda yapılan işi kısa maddelerle yaz. Değişen dosyaları `git status` ve `git diff` ile kontrol et, özete yalnızca gerçekten yapılanları koy.

### 2. İlgili testleri çalıştır

- Kullanıcının kendi alanındaki testleri çalıştır:
  - Kerem: `collector/`, `pipeline/`, `db/` testleri.
  - Bilal: `analysis/` içindeki `.py` modüllerinin testleri. Notebook'ları test etme.
- Komut: `uv run pytest <ilgili test yolu>`. Test klasörü yapısı: TODO: karar bekliyor (ilk collector PR'ında netleşir).
- Test yoksa veya çalıştırılamadıysa bunu açıkça yaz ve nedenini belirt.

### 3. Test sonuçlarını açıkça belirt

- Çalıştırılan komutu, geçen ve başarısız test sayısını yaz.
- Başarısız test varsa adlarını ve hata özetini göster. Gizleme, atlama veya silme.
- Başarısız test varsa kullanıcıya devam edip etmeyeceğini sor.

### 4. Kendi memory dosyanı güncelle

Dosya: `memory/kerem.md` veya `memory/bilal.md` (kullanıcıya göre). Kim olduğunu bilmiyorsan sor. Şu bölümleri güncelle:
- **Şu anki durum.**
- **Son oturumda yapılanlar:** tarihli (YYYY-MM-DD) yeni kayıt, en üstte.
- **Bilinen sorunlar.**
- **Sıradaki adım.**
- **Diğerine notlar:** tarihli. İşlenmiş notları sil veya "çözüldü" işaretle.

Kurallar:
- Dosya yarım sayfa civarında kalsın. İki haftadan eski kayıtları sil veya tek satırda özetle.
- Kalıcı kararları buraya değil `docs/DECISIONS.md` dosyasına yazmayı kullanıcıya öner.
- Anlık durum `roadmap.md` dosyasına yazılmaz.
- API anahtarı, şifre veya token yazma.

### 5. Commit öncesi kontrol ve commit mesajı

1. `git status` ve `git diff --staged` ile kontrol et. `.env`, gizli bilgi, `data/` altındaki snapshot veya büyük dosya commit'e giriyorsa dur ve kullanıcıya bildir.
2. Ortak dosyalar (`AGENTS.md`, `docs/SCHEMA.md`, `docs/intent.md`, `docs/design.md`, `docs/roadmap.md`) değiştiyse kullanıcıya bildir. Bu dosyalar PR ile gider ve diğer kişi onaylar.
3. Commit mesajı öner: kısa, İngilizce, Conventional Commits önekiyle (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`). Örnek: `feat: add price cleaning for collector`.
4. Kullanıcı mesajı onaylarsa commit at.

### 6. Push

1. Branch `main` ise dur. Push yapma, kullanıcıyı uyar.
2. Kullanıcıdan push için açık onay iste.
3. Onay gelirse `git push origin <branch>` çalıştır. Branch ilk kez gönderiliyorsa `git push -u origin <branch>` kullan.
4. Push reddedilirse (örn. uzak branch ilerlemişse) dur, nedenini yaz, force push yapma. Önce kullanıcıya sor.

### 7. PR hazırlığı

PR'ı ajan açmaz, GitHub web arayüzünden kullanıcı açar. Ajan şunları hazırlar:
- PR başlığı (commit özetine uygun).
- Kısa açıklama: ne değişti, test sonuçları, şema veya ortak dosya değişikliği var mı.
- Diğer kişinin onayı gereken dosyalar varsa belirt.

### 8. Onay gerektiren işlemler

Şu işlemlerden önce her seferinde ayrıca onay al:
- Force push, branch silme, dosya silme, `git reset --hard` gibi geri dönüşü zor işlemler.
- `main` dışında başka branch'e push.
- Kendi klasörün dışındaki dosyaları değiştirme.
