# Görev 1 – Veri Analizi ve Olasılık

## 1. Kullanılan veri seti

Son rakam aralığı **6-7** olan veri seti kullanılmıştır.

| Veri | Değer |
|---|---:|
| Toplam e-posta | 300 |
| Gerçek spam | 60 |
| Spam olarak işaretlenen | 80 |
| Tespit edilemeyen gerçek spam | 12 |

Normal e-posta sayısı: `300 - 60 = 240`

## 2. Dört sınıflandırma sonucu

| Kısaltma | Anlamı |
|---|---|
| **TP** (True Positive) | Gerçekten spam olan ve spam olarak işaretlenen e-posta |
| **FP** (False Positive) | Normal olduğu hâlde spam olarak işaretlenen e-posta |
| **FN** (False Negative) | Gerçekten spam olduğu hâlde tespit edilemeyen e-posta |
| **TN** (True Negative) | Normal olan ve normal olarak sınıflandırılan e-posta |

**FN** veri setinde doğrudan verilmiştir: `FN = 12`

**TP – doğru tespit edilen spam**

```text
TP = Gerçek spam - FN
TP = 60 - 12
TP = 48
```

**FP – yanlışlıkla spam olarak işaretlenen normal e-posta**

```text
FP = Spam olarak işaretlenen - TP
FP = 80 - 48
FP = 32
```

**TN – doğru sınıflandırılan normal e-posta**

```text
TN = Toplam e-posta - TP - FP - FN
TN = 300 - 48 - 32 - 12
TN = 208
```

## 3. Karmaşıklık matrisi

| | Sistem: Spam | Sistem: Normal | Toplam |
|---|---:|---:|---:|
| **Gerçekte spam** | TP = 48 | FN = 12 | 60 |
| **Gerçekte normal** | FP = 32 | TN = 208 | 240 |
| **Toplam** | 80 | 220 | 300 |

**Sağlama**

- `TP + FP + FN + TN = 48 + 32 + 12 + 208 = 300` → toplam e-posta sayısına eşittir.
- `FP + TN = 32 + 208 = 240` → normal e-posta sayısına eşittir.

## 4. Olasılık hesaplamaları

### 4.1. Bir e-postanın gerçekten spam olma olasılığı

```text
P(Spam) = Gerçek spam / Toplam e-posta
P(Spam) = 60 / 300
P(Spam) = 0,20 = %20
```

**Anlamı:** Rastgele seçilen her 5 e-postadan 1'i spamdır. Gelen e-postaların çoğu normaldir.

### 4.2. Gerçek bir spamın tespit edilme olasılığı

```text
P(Tespit | Spam) = TP / (TP + FN)
P(Tespit | Spam) = 48 / (48 + 12)
P(Tespit | Spam) = 48 / 60
P(Tespit | Spam) = 0,80 = %80
```

**Anlamı:** Sistem her 100 gerçek spamdan yaklaşık 80'ini yakalar, 20'sini kaçırır. Paydada yalnızca **gerçek spamlar** vardır.

### 4.3. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

```text
P(Spam | İşaretlendi) = TP / (TP + FP)
P(Spam | İşaretlendi) = 48 / (48 + 32)
P(Spam | İşaretlendi) = 48 / 80
P(Spam | İşaretlendi) = 0,60 = %60
```

**Anlamı:** Spam klasörüne giden 80 e-postanın 48'i gerçekten spamdır. Kalan 32'si, yani %40'ı normal e-postadır. Bu nedenle spam klasörü kontrol edilmeden silinmemelidir. Paydada yalnızca **işaretlenen e-postalar** vardır.

### 4.4. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

```text
P(Spam işareti | Normal) = FP / (FP + TN)
P(Spam işareti | Normal) = 32 / (32 + 208)
P(Spam işareti | Normal) = 32 / 240
P(Spam işareti | Normal) = 0,1333... ≈ %13,33
```

**Anlamı:** Yaklaşık her 7-8 normal e-postadan 1'i yanlışlıkla spam olarak işaretlenir. Paydada yalnızca **normal e-postalar** vardır.

### 4.5. Sonuçların özeti

| Olasılık | İşlem | Sonuç |
|---|---:|---:|
| P(Spam) | 60 / 300 | %20 |
| P(Tespit \| Spam) – Recall | 48 / 60 | %80 |
| P(Spam \| İşaretlendi) – Precision | 48 / 80 | %60 |
| P(Spam işareti \| Normal) | 32 / 240 | ≈ %13,33 |

## 5. Precision ve Recall farkı

İki ölçünün payı aynıdır (TP = 48), ancak paydaları farklıdır.

| | Recall (duyarlılık) | Precision (kesinlik) |
|---|---|---|
| Sorduğu soru | Gerçek spamların ne kadarını yakaladım? | Spam dediklerimin ne kadarı gerçekten spam? |
| Formül | TP / (TP + FN) | TP / (TP + FP) |
| Düşüren hata | Kaçırılan spam (FN) | Yanlışlıkla engellenen normal e-posta (FP) |
| Sonuç | 48 / 60 = %80 | 48 / 80 = %60 |

Recall kaçırılan spamları, Precision ise haksız yere engellenen e-postaları gösterir. Bir sistem çok sayıda e-postayı spam olarak işaretlerse Recall yükselebilir, fakat normal e-postalar da engelleneceği için Precision düşebilir. Bu yüzden tek bir ölçüye bakmak yeterli değildir.

### %13,33 düşük görünürken Precision neden yalnızca %60?

Normal e-posta sayısı (240), spam sayısının (60) dört katıdır. Normal e-postaların %13,33'ü bile 32 e-posta eder. Spamların %80'i ise 48 e-postadır. Böylece işaretlenen 80 e-postanın 32'si hatalı olur.

Precision, bulunan diğer üç olasılıkla ayrı bir yoldan (Bayes teoremi) kontrol edildiğinde aynı sonuç çıkar:

```text
P(Spam | İşaretlendi) = (0,20 × 0,80) / (0,20 × 0,80 + 0,80 × 32/240)
                      = 0,16 / (0,16 + 0,10667)
                      = 0,16 / 0,26667
                      = 0,60 = %60
```

## 6. Sonuç

Sistem spamların çoğunu yakalamaktadır, ancak 32 normal e-postayı haksız yere engellemiştir. Yanlışlıkla engellenen e-posta sayısı (32), kaçırılan spam sayısından (12) fazladır. Üniversite için önce azaltılması gereken hata budur.
