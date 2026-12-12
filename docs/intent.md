# intent.md: Proje amacı

Sahibi: Bilal · Son güncelleme: 2026-12-12

**Kritik kurallar**
- Bu dosyada teknik çözüm yazılmaz. Teknik tercihler için `design.md`, veri yapısı için `SCHEMA.md` dosyasına bak.
- Bu dosya PR ile değişir, diğer kişi onaylar.
- Bilinmeyen bilgi uydurulmaz, `TODO` olarak kalır.

## Problem

Steam'de oyunlar sık sık indirime girer. Oyuncu, gördüğü indirimin gerçekten iyi bir fırsat olup olmadığını ve daha iyi bir indirimin gelip gelmeyeceğini bilmez. Steam mağazası yalnızca güncel fiyatı ve indirim yüzdesini gösterir, fiyatın geçmiş davranışını göstermez.

Proje şu soruya cevap verir: **"Bu indirim şimdi alınmaya değer mi, yoksa beklemeli miyim?"**

## Hedef kullanıcı

Türkiye'deki indirim avcısı oyuncu. Türkiye mağazası (`TR`) fiyatlarına bakar, indirimleri takip eder ve satın alma zamanını fiyat verisine dayanarak seçmek ister.

## Başarı kriterleri

Sayısal hedefler henüz belirlenmedi. Aşağıdakiler hedef yönünü gösterir.

- Site, takip edilen oyunlar için "iyi fırsat" yorumunu gösterir. İlk API/boru hattı testi için 100–200 oyun, modelleme ve analiz aşamasına geçerken 1.000–2.000 (hedef ~1.500) tür dağılımlı oyun hedeflenir (`DEC-012`, `DEC-015`).
- Fiyat toplama düzenli çalışır ve veri birikir. TODO: karar bekliyor (hedef başarı oranı ve süre).
- "İyi fırsat" skoru, geçmiş veri üzerinde ölçülür. TODO: karar bekliyor (metrik ve eşik, Bilal belirleyecek).
- Proje uçtan uca çalışır halde yayına alınır. TODO: karar bekliyor (tarih).

## Kapsam dışı

- Satın alma yönlendirmesi veya affiliate linki.
- Kullanıcı hesabı ve kişiselleştirme.
- Steam dışı mağazalar.
- İlk aşamada birden fazla bölge (yalnızca `TR`).
- Gerçek zamanlı bildirim (bonus aşamada değerlendirilir, bkz. `roadmap.md`).

## Terimler

- **İndirim:** Steam'in bir oyun için taban fiyatın altında sunduğu geçici fiyat.
- **Takip edilen oyun:** Fiyatı düzenli toplanan oyun. İlk boru hattı ve API testi için 100–200 oyun (`DEC-012`), modelleme aşamasına geçerken 1.000–2.000 (hedef ~1.500) tür dağılımlı oyun (`DEC-015`).
- **İyi indirim (gerçek fırsat):** Mevcut indirimli fiyatın hem oyunun tarihî en düşük fiyatına yakın olması hem de son aylardaki tipik (medyan/ortalama) indirimli fiyatlara göre belirgin biçimde daha iyi olması (`DEC-014`).

  Uygulama notları:
  - İlk sürümde kural tabanlı skor (`discount_scores`) ile ölçülür; kesin sayısal eşikler ve pencere uzunluğu Aşama 6 EDA sonrasında veri üzerinde kalibre edilir.
  - Fiyat tutarı karşılaştırmaları yalnızca `USD` dönemi (21 Kasım 2023 sonrası) üzerinde yapılır; indirim yüzdesi ve zamanlama analizlerinde `TRY` dönemi de değerlendirilebilir (`DEC-016`).
  - İndirim döngüsü tahmini ("bir sonraki indirim ne zaman, ne kadar?") sonraki bonus aşamaya (`Aşama 9`) bırakılmıştır.

  Not: Steam taban fiyatı kendi belirlediği için klasik "şişirilmiş eski fiyat" tespiti sınırlıdır. Asıl değer "şimdi mi alayım, beklemeli miyim?" sorusudur.

## Kısıtlar

- Ücretsiz araçlar önceliklidir. Ücretli servis, alternatifleri ve maliyeti sunulup kullanıcı onayı alınmadan kullanılmaz.
- Ekip iki kişidir. Roller `AGENTS.md` ve görev dağılımında sabittir.
- Steam Store API'nin fiyat geçmişi sağlamadığı doğrulandı; geçmiş veri toplayarak biriktirilir ve ücretsiz harici kaynak (`ITAD`, `DEC-011`) ile desteklenir. Bkz. `design.md`.
- Süre kısıtı: TODO: karar bekliyor.
