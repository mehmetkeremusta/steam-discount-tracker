# intent.md: Proje amacı

Sahibi: Bilal · Son güncelleme: 2026-12-11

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

- Site, takip edilen oyunlar için "iyi fırsat" yorumunu gösterir. TODO: karar bekliyor (hedef oyun sayısı).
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
- **Takip edilen oyun:** Fiyatı düzenli toplanan oyun. Liste kararı bekliyor. TODO: karar bekliyor.
- **İyi indirim (gerçek fırsat):** TODO: karar bekliyor (Bilal).

  Aday yaklaşımlar:
  - Mevcut fiyatın tarihî en düşük fiyata yakınlığı.
  - Mevcut fiyatın son N günlük medyana göre durumu.
  - İndirim döngüsü tahmini ("bir sonraki indirim ne zaman, ne kadar?").

  Not: Steam taban fiyatı kendi belirlediği için klasik "şişirilmiş eski fiyat" tespiti sınırlıdır. Asıl değer "şimdi mi alayım, beklemeli miyim?" sorusudur.

## Kısıtlar

- Ücretsiz araçlar önceliklidir. Ücretli servis, alternatifleri ve maliyeti sunulup kullanıcı onayı alınmadan kullanılmaz.
- Ekip iki kişidir. Roller `AGENTS.md` ve görev dağılımında sabittir.
- Steam Store API'nin fiyat geçmişi sağlamadığı varsayılıyor. TODO: doğrulanmalı. Doğruysa geçmiş veri toplayarak biriktirilir ve mümkünse harici kaynakla desteklenir. Bkz. `design.md`.
- Süre kısıtı: TODO: karar bekliyor.
