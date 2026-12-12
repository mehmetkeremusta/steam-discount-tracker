---
name: oturum-basla
description: Çalışma oturumunu başlatır. Branch'i main ile günceller, intent, roadmap, DECISIONS ve memory dosyalarını okur, diğer kişinin notlarını kontrol eder, durumu 5 satırda özetler ve sıradaki adımı önerir. Kullanıcı oturumu başlatmak istediğinde veya /oturum-basla yazdığında kullan.
---

# oturum-basla: Oturum başlatma

Sahibi: ortak (Kerem + Bilal) · Son güncelleme: 2026-12-11

**Kritik kurallar**
- Kullanıcı onayı olmadan görev kapsamını genişletme.
- Onay almadan branch açma, silme, force push veya geri dönüşü zor işlem yapma.
- Çakışma çıkarsa kendi başına çözme, dur ve kullanıcıya bildir.
- Emin değilsen varsayım yapma, sor.

## Kullanım

Kullanıcı mesaj kutusuna `/oturum-basla` yazarak çağırabilir. Aşağıdaki adımları sırayla uygula.

## Adımlar

### 1. Branch'i güncelle

1. `git status` çalıştır. Çalışma dizininde commit edilmemiş değişiklik varsa güncelleme yapma, kullanıcıya bildir ve ne yapacağını sor.
2. `git branch --show-current` ile mevcut branch'i öğren.
3. **Branch `main` ise:** Kullanıcıyı uyar, `main`'e doğrudan commit atılmaz. Yeni bir branch açmayı öner (örn. `feat/...`). Onay almadan branch açma. Bu durumda `main` yalnızca `git pull` ile güncellenir, değişiklik yapılmaz.
4. **Branch `main` değilse:** `git fetch origin` çalıştır, ardından `main` değişikliklerini merge ile branch'e al: `git merge origin/main`. Rebase kullanma.
5. Merge çakışması çıkarsa dur. Çakışan dosyaları listele, çözmeden kullanıcıya bildir. `.ipynb` dosyalarının JSON'unu elle birleştirme.

### 2. Dosyaları oku

Şu sırayla oku:

1. `docs/intent.md`
2. `docs/roadmap.md`
3. `docs/DECISIONS.md`
4. `memory/kerem.md`
5. `memory/bilal.md`

Dosya yoksa atla ve eksik olduğunu belirt. İçerik uydurma.

### 3. Diğer kişinin notlarını kontrol et

Kullanıcının Kerem mi Bilal mi olduğunu bilmiyorsan sor. Sonra diğer kişinin memory dosyasındaki **"Diğerine notlar"** bölümünü oku. Kullanıcıya yönelik, çözülmemiş notları ayrıca listele.

### 4. Durumu 5 satırda özetle

Okuduklarına dayanarak şunları 5 satırı geçmeyecek şekilde yaz:
- Aktif roadmap aşaması.
- Kullanıcının son oturumda yaptığı iş.
- Bilinen sorunlar.
- Diğer kişiden gelen notlar.
- Bekleyen kararlar (`TODO: karar bekliyor`).

### 5. Sıradaki adımı öner

Kullanıcının memory dosyasındaki "Sıradaki adım" bölümünü ve roadmap'teki açık görevleri temel al. Bir adım öner, birden fazla seçenek varsa kısa listele.

### 6. Onay bekle

Önerdiğin adıma başlamadan önce kullanıcının onayını bekle. Onay gelmeden kapsamı genişletme, ek görev başlatma veya başka klasörde değişiklik yapma.
