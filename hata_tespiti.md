# Görev 2 – Yapay Zekânın Hatalarını Bulma

Bu dosyada, bir yapay zekâ aracının spam filtresi hakkında yaptığı beş değerlendirme incelenmiştir. Sayısal kontrollerde son rakam aralığı **6-7** olan veri setinin sonuçları kullanılmıştır:

| TP | FP | FN | TN | Toplam |
|---:|---:|---:|---:|---:|
| 48 | 32 | 12 | 208 | 300 |

## Özet

| No | İfadenin konusu | Karar | Sayısal kontrol |
|---:|---|---|---|
| 1 | Bütün e-postalar doğru sınıflandırıldı | Yanlış | 44 hatalı karar var |
| 2 | Recall ve Precision her zaman aynıdır | Yanlış | %80 ≠ %60 |
| 3 | %95 güven skorunda hata olmaz | Yanlış | Veri setinde güven skoru yok |
| 4 | Normal e-postanın spama gitmesi önemsizdir | Yanlış | 32 normal e-posta etkilendi |
| 5 | İnsan kontrolüne ihtiyaç yoktur | Yanlış | 44 hata fark edilmeden kalabilir |

## İfade 1

**İfade:** "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."

**Doğru / Yanlış:** Yanlış

**Neden?** Sistem hem normal e-postaları spam olarak işaretlemiş hem de bazı spamları kaçırmıştır.

**Matematiksel açıklama:** Bütün e-postaların doğru sınıflandırılması için FP ve FN değerlerinin ikisi de 0 olmalıdır. Bu veri setinde FP = 32 ve FN = 12'dir.

**Sayısal doğrulama:**

```text
Hatalı karar = FP + FN = 32 + 12 = 44
Doğru karar  = TP + TN = 48 + 208 = 256

Doğruluk oranı = 256 / 300 ≈ %85,33
Hata oranı     = 44 / 300  ≈ %14,67
```

Doğruluk oranı da tek başına yanıltıcı olabilir. Hiçbir e-postayı spam olarak işaretlemeyen bir sistem bile 240 normal e-postayı doğru bilir ve `240 / 300 = %80` doğruluğa ulaşırdı. Oysa böyle bir sistem tek bir spam bile yakalayamazdı.

**Doğru ifade:** "300 e-postanın 256'sı doğru, 44'ü yanlış sınıflandırılmıştır."

## İfade 2

**İfade:** "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."

**Doğru / Yanlış:** Yanlış

**Neden?** Birinci olasılık Recall, ikincisi Precision'dır. Bu iki olasılık farklı gruplara bakar: Recall gerçek spamlara, Precision ise spam olarak işaretlenen e-postalara bakar.

**Matematiksel açıklama:** Koşullu olasılıkta koşulun yeri değişirse sonuç da genellikle değişir. Yani `P(Tespit | Spam)` ile `P(Spam | İşaretlendi)` aynı şey değildir. İki kesrin payı TP'dir, ancak paydaları farklıdır:

```text
Recall    = TP / (TP + FN)
Precision = TP / (TP + FP)
```

TP sıfırdan büyükse bu iki değer yalnızca `FP = FN` olduğunda eşit çıkar. Bu özel bir durumdur, genel bir kural değildir.

**Sayısal doğrulama:**

```text
Recall    = 48 / (48 + 12) = 48 / 60 = %80
Precision = 48 / (48 + 32) = 48 / 80 = %60
```

Aradaki fark 20 yüzde puandır. Farkın nedeni FP (32) ile FN (12) değerlerinin eşit olmamasıdır.

**Doğru ifade:** "Bu iki olasılık farklı kavramlardır ve genellikle farklı değerler alır. Bu veri setinde Recall %80, Precision %60'tır."

## İfade 3

**İfade:** "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."

**Doğru / Yanlış:** Yanlış

**Neden?** Güven skoru modelin kendi tahminidir, doğruluk garantisi değildir. Model yüksek güvenle de yanılabilir.

**Bilimsel açıklama:** Skorlar gerçek başarıyla uyumluysa model "iyi kalibre edilmiş" sayılır. İyi kalibre edilmiş bir modelde bile %95 skor, benzer 100 karardan yaklaşık 5'inin yanlış olabileceği anlamına gelir. Kalibrasyonu kötü olan bir modelde hata daha da fazla olabilir. Model, eğitim verisinde görmediği yeni bir dolandırıcılık yöntemiyle karşılaştığında da yüksek skorla yanılabilir.

**Sayısal doğrulama:** Bu ifade eldeki verilerle kontrol **edilemez**. Veri setinde e-postaların güven skorları verilmemiştir. Yukarıdaki "100 karardan 5'i" örneği yalnızca kavramı açıklar, veri setinden elde edilmiş bir sonuç değildir.

**Doğru ifade:** "%95 güven skoru, modelin kararından oldukça emin olduğunu gösterir; ancak hata ihtimalini ortadan kaldırmaz."

## İfade 4

**İfade:** "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."

**Doğru / Yanlış:** Yanlış

**Neden?** Alıcı, spam klasörüne giden önemli bir mesajı hiç görmeyebilir. Hatanın farkına varılmadığı için sonradan düzeltilmesi de zordur.

**Açıklama:** Bu hata türü False Positive'dir. Örneğin bir sınavın saatinin değiştiğini bildiren e-posta spam klasörüne düşerse öğrenci sınavı kaçırabilir. Ders materyali, ödev teslim tarihi veya burs başvurusu duyurularında da benzer kayıplar yaşanabilir.

**Sayısal doğrulama:**

```text
FP = 32 normal e-posta

Normal e-postalar içindeki payı   = 32 / 240 ≈ %13,33
İşaretlenen e-postalar içindeki payı = 32 / 80  = %40
```

Spam klasöründeki her 10 e-postadan 4'ü aslında normaldir. Bu, önemsiz sayılamayacak bir orandır. Bu 32 e-postanın içeriği verilmediği için kaçının gerçekten önemli olduğu bilinmemektedir.

**Doğru ifade:** "Normal bir e-postanın spam klasörüne gönderilmesi, önemli bilgilerin kaçırılmasına yol açabilecek ciddi bir hatadır ve azaltılmalıdır."

## İfade 5

**İfade:** "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."

**Doğru / Yanlış:** Yanlış

**Neden?** Sistem hata yapmaktadır ve kendi hatasını her zaman fark edemez. Ayrıca kararın sonucundan yapay zekâ değil, onu kullanan kurum sorumludur.

**Açıklama:** İnsan kontrolü özellikle üç durumda gereklidir:

- **Belirsiz e-postalar:** Kanıtlar hem spam hem normal yönünü gösteriyorsa.
- **Kritik e-postalar:** Sınav, not veya kayıt gibi konularda yanlış karar büyük zarar verecekse.
- **Yüksek riskli e-postalar:** Şifre, kişisel bilgi veya ödeme isteniyorsa.

Her e-postayı bir insanın okuması ise ne hızlı ne de pratiktir. Uygun çözüm, açık durumları sisteme, şüpheli durumları insana bırakmaktır.

**Sayısal doğrulama:** İnsan kontrolü olmasaydı 44 hatalı karar (32 FP + 12 FN) düzeltilmeden kalabilirdi. Yalnızca spam klasörünü kontrol etmek de yeterli olmazdı: Bu kontrol 32 yanlış engellemeyi ortaya çıkarabilir, fakat gelen kutusuna ulaşan 12 spamı göstermez. Bu nedenle kullanıcıların kaçan spamları bildirebilmesi de gerekir.

**Doğru ifade:** "Yapay zekâ sistemleri insanın işini kolaylaştırır; belirsiz, kritik ve yüksek riskli kararlarda insan kontrolü gereklidir."

## Sonuç

Beş ifadenin beşi de yanlıştır. Ortak sorun, yapay zekânın kesin ve hatasız kabul edilmesidir. 1, 2 ve 4. ifadeler veri setiyle doğrudan çürütülmüştür. 5. ifadede hata sayıları açıklamayı desteklemektedir. 3. ifade ise veri setinde güven skoru bulunmadığı için yalnızca kavramsal olarak değerlendirilmiştir.
