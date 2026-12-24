# Görev 3 – Karar Mekanizması Tasarlama

## 1. Verilen spam skorları

| E-posta | A | B | C | D | E | F |
|---|---:|---:|---:|---:|---:|---:|
| Spam skoru | %98 | %85 | %67 | %52 | %29 | %8 |

Bu e-postaların gerçekte spam olup olmadığı verilmemiştir. Bu nedenle aşağıdaki kararlar yalnızca skorlara dayanır ve sistemlerin doğruluk oranı hesaplanmamıştır.

## 2. Karar aralıkları

Eşikler ödevde verilmemiş, bu çalışmada belirlenmiştir. `s`, spam skorunu gösterir (0 ≤ s ≤ 100).

| Karar | Sistem 1 | Sistem 2 |
|---|---|---|
| **SPAM** | 50 ≤ s ≤ 100 | 85 ≤ s ≤ 100 |
| **İNSAN KONTROLÜ** | 20 ≤ s < 50 | 50 ≤ s < 85 |
| **NORMAL** | 0 ≤ s < 20 | 0 ≤ s < 50 |

**Sınır kuralı:** Bir skor tam sınırdaysa her zaman üst kategoriye girer. Örneğin Sistem 2'de 85 SPAM, 84,9 ise İNSAN KONTROLÜ'dür. Böylece aralıklar çakışmaz, arada boşluk kalmaz ve her skor tek bir karara karşılık gelir.

### Sistem 1: Daha fazla spam engellemek

- **SPAM eşiği 50:** Model bir e-postanın spam olma ihtimalini normal olma ihtimaline eşit veya daha yüksek görüyorsa e-posta engellenir.
- **NORMAL eşiği 20:** Yalnızca düşük skorlu e-postalar doğrudan geçer. Biraz şüpheli olanlar bile kontrole gider.
- **Bedeli:** Daha az spam kaçar, ancak normal e-postaların engellenme riski artar.

### Sistem 2: Normal mesajları korumak

- **SPAM eşiği 85:** Yalnızca skoru çok yüksek olan e-postalar doğrudan engellenir.
- **50-85 arası insan kontrolü:** Model spam yönünde şüpheleniyor, ancak yeterince emin değildir. Bu e-postalar silinmez, bir kişiye yönlendirilir.
- **Bedeli:** Yanlış engelleme riski azalır, ancak %50'nin altındaki bazı spamlar gelen kutusuna ulaşabilir.

## 3. Altı e-postanın karşılaştırması

| E-posta | Spam skoru | Sistem 1 kararı | Sistem 2 kararı | Karar farklılığının açıklaması |
|---|---:|---|---|---|
| A | %98 | SPAM | SPAM | Fark yok. Skor iki sistemin de spam eşiğinin üzerindedir. |
| B | %85 | SPAM | SPAM | Fark yok. Skor, Sistem 2'nin eşiğine tam eşittir ve sınır kuralı gereği SPAM olur. |
| C | %67 | SPAM | İNSAN KONTROLÜ | **Farklı.** Sistem 1 doğrudan engeller, Sistem 2 kesin karar vermez. |
| D | %52 | SPAM | İNSAN KONTROLÜ | **Farklı.** Skor ortaya çok yakındır. Sistem 1 yine de engeller, Sistem 2 insana sorar. |
| E | %29 | İNSAN KONTROLÜ | NORMAL | **Farklı.** Sistem 1 düşük şüpheyi de kontrol ettirir, Sistem 2 e-postayı geçirir. |
| F | %8 | NORMAL | NORMAL | Fark yok. Skor iki sistemde de düşüktür. |

| Karar | Sistem 1 | Sistem 2 |
|---|---:|---:|
| SPAM | 4 | 2 |
| İNSAN KONTROLÜ | 1 | 2 |
| NORMAL | 1 | 2 |

İki sistem altı e-postanın üçünde (C, D, E) farklı karar vermiştir. En belirgin fark C ve D'dir: Bu iki e-posta normal çıkarsa Sistem 1 onları haksız yere engellemiş olur, Sistem 2 ise düzeltme fırsatı verir.

## 4. Tercih edilen sistem: Sistem 2

Üniversite ortamı için **Sistem 2** tercih edilmiştir.

1. **Yanlış engellemenin zararı büyüktür.** Sınav duyurusu, ders materyali veya öğretim elemanından gelen bir mesaj engellenirse öğrenci bunu fark etmeyebilir. Gelen kutusuna düşen bir spamı ise kullanıcı görüp silebilir veya bildirebilir.
2. **Veri analizi bu tercihi destekler.** Görev 1'de incelenen filtre 32 normal e-postayı yanlışlıkla işaretlemiş, 12 spamı kaçırmıştır. İşaretlenen e-postaların %40'ı normaldir. Yani mevcut filtrenin daha sık yaptığı hata, yanlış engellemedir.
3. **Belirsiz e-postalar insana bırakılır.** %52 gibi ortadaki bir skorla otomatik engelleme yapılmaz.

### Sistem 2'nin zayıf yönleri

- Skoru %50'nin altında kalan bir kimlik avı mesajı kullanıcıya ulaşabilir. E-posta E bu gruptadır ve gerçekte spam olması mümkündür.
- İnsan kontrolü iş yükü oluşturur. Bekleyen e-postalar geç incelenirse acil bir duyuru gecikebilir.

Bu riskleri azaltmak için iki ek kural önerilir:

- Skor ne olursa olsun şifre, kart bilgisi veya çalıştırılabilir dosya içeren e-postalar en az İNSAN KONTROLÜ'ne gönderilmelidir.
- Kontrol bekleyen e-postalar için alıcıya "incelemede bir mesajınız var" bildirimi gönderilmelidir.

Tek hedef mümkün olduğunca çok spam engellemek olsaydı Sistem 1 daha uygun olurdu. Üniversitede ise önemli mesajların ulaşması önceliklidir.
