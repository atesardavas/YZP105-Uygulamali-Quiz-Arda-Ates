# Akıllı E-Posta Filtreleme ve Karar Analizi

- **Ders:** YZP105 – Yapay Zekâya Giriş
- **Kurum:** Bartın Üniversitesi, Bartın Meslek Yüksekokulu
- **Çalışma türü:** Bireysel uygulamalı quiz

## Projenin amacı

Bu projenin amacı, bir üniversitenin kullandığı yapay zekâ destekli spam filtresini incelemek, filtrenin hatalarını sayılarla göstermek ve daha güvenilir bir karar mekanizması tasarlamaktır.

## Ödev hakkında kısa açıklama

Senaryoda üniversitenin spam filtresi zaman zaman hatalı karar vermektedir. Çalışmada önce filtrenin başarısı olasılıklarla hesaplanmış, sonra filtre hakkındaki yanlış yorumlar düzeltilmiştir. Ardından iki farklı karar sistemi tasarlanmış ve üç farklı prompt gerçek bir yapay zekâ modeli üzerinde denenmiştir.

## Kullanılan veri seti

Son rakam aralığı **6-7** olan veri seti kullanılmıştır.

| Toplam e-posta | Gerçek spam | Spam olarak işaretlenen | Tespit edilemeyen gerçek spam |
|---:|---:|---:|---:|
| 300 | 60 | 80 | 12 |

## İncelenen temel kavramlar

- **Karmaşıklık matrisi:** Doğru ve yanlış kararların TP, FP, FN ve TN olarak ayrılması
- **Koşullu olasılık:** Bir olayın, başka bir olay bilindiğinde gerçekleşme olasılığı
- **Precision (kesinlik):** Spam olarak işaretlenenlerin ne kadarının gerçekten spam olduğu
- **Recall (duyarlılık):** Gerçek spamların ne kadarının yakalandığı
- **Karar eşiği:** Bir skorun hangi karara dönüşeceğini belirleyen sınır
- **İnsan kontrolü:** Belirsiz veya riskli kararların bir kişiye bırakılması
- **Prompt tasarımı:** Yapay zekâya verilen talimatın sonucu nasıl etkilediği

## Görevler

| Görev | Puan | Dosya | İçerik |
|---|---:|---|---|
| 1. Veri analizi ve olasılık | 25 | [veri_analizi.md](veri_analizi.md) | Dört sınıflandırma sonucu ve dört olasılık |
| 2. Yapay zekânın hatalarını bulma | 20 | [hata_tespiti.md](hata_tespiti.md) | Beş ifadenin incelenmesi ve düzeltilmesi |
| 3. Karar mekanizması tasarlama | 20 | [karar_mekanizmasi.md](karar_mekanizmasi.md) | İki sistemin eşikleri ve karşılaştırması |
| 4. Prompt deneyi | 25 | [prompt_deneyleri.md](prompt_deneyleri.md) | Üç prompt, üç e-posta, yedi gerçek model yanıtı |
| 5. Bireysel değerlendirme | 10 | [bireysel_degerlendirme.md](bireysel_degerlendirme.md) | Çalışmaya dayalı kişisel yanıtlar |

## Dosya yapısı

```text
YZP105-Uygulamali-Quiz/
├── README.md
├── veri_analizi.md
├── hata_tespiti.md
├── karar_mekanizmasi.md
├── prompt_deneyleri.md
└── bireysel_degerlendirme.md
```

## Sonuç ve genel değerlendirme

- Filtre 300 e-postanın 256'sını doğru, 44'ünü yanlış sınıflandırmıştır.
- Gerçek spamların %80'i yakalanmıştır. Buna karşılık spam olarak işaretlenen e-postaların yalnızca %60'ı gerçekten spamdır.
- Üniversite ortamında önemli bir duyurunun engellenmesi ciddi sonuç doğurabilir. Bu nedenle şüpheli mesajları insan kontrolüne yönlendiren Sistem 2 tercih edilmiştir.
- Prompt deneylerinde iki seçenekli basit prompt, belirsiz e-postaya "Normal" demiştir. "İnsan kontrolü" seçeneği sunan promptlar ise belirsizliği kabul etmiştir.

Ortak sonuç şudur: Yapay zekâ karar vermeyi hızlandırır, ancak belirsiz durumlarda son kararı bir insan vermelidir.

## Yapay zekâ kullanımı

Bu çalışmanın hazırlanmasında ve prompt deneylerinin çalıştırılmasında yapay zekâ aracı (Claude) kullanılmıştır. Ödev yönergesi yapay zekâ araçlarının kullanımına izin vermektedir.
