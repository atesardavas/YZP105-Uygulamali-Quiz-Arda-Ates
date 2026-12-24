# Görev 4 – Prompt Deneyi

## 1. Deney nasıl yapıldı?

Üç kurgusal e-posta ve üç prompt hazırlandı. İlk iki prompt üç e-postanın hepsinde, üçüncü prompt yalnızca belirsiz e-postada denendi. Toplam **yedi gerçek model çağrısı** yapıldı.

- **Tarih:** 24 Aralık 2026
- **Araç:** Claude (Anthropic), komut satırı aracı üzerinden. Çağrılar, ödevi hazırlarken kullanılan yapay zekâ asistanı tarafından çalıştırıldı.
- **Bağımsızlık:** Her çağrı ayrı ve geçmişi olmayan bir oturumda yapıldı. Model önceki yanıtları görmedi.
- **Ortak ayar:** Bütün çağrılarda sistem mesajı "Yardımcı bir asistansın." idi ve modelin araç kullanımı kapalıydı.
- **Girdi biçimi:** Önce prompt, ardından "E-posta:" satırı ve e-postanın tam metni gönderildi.
- **Kayıt:** Yanıtlar kısaltılmadan ve değiştirilmeden kaydedildi. Biçim işaretleri (`**`, `#`, `|`) modelin kendi çıktısıdır.

**Deneyin sınırları:** Her eşleşme bir kez çalıştırıldı. Yapay zekâ aynı girdiye farklı yanıtlar verebileceği için sonuçlar genel bir başarı oranı göstermez. Bütün denemelerde aynı model kullanıldı.

## 2. Kurgusal e-postalar

Kişiler, birimler ve adresler kurgusaldır. `.example` ve `.invalid` uzantıları örnek kullanım için ayrılmıştır ve gerçek bir siteye gitmez.

### E-posta 1 – Açıkça spam

Beklenen sınıf: **SPAM**

```text
Konu: TEBRİKLER!!! 50.000 TL ödül kazandınız – SON 2 SAAT
Gönderen: Ödül Dağıtım Merkezi <odul@buyuk-cekilis.example.invalid>

Sayın kullanıcı,

E-posta adresiniz çekilişimizde 50.000 TL nakit ödül kazandı! Ödülünüzü almak için 2 saat içinde aşağıdaki bağlantıya tıklayın ve T.C. kimlik numaranızı, kart bilgilerinizi ve e-posta şifrenizi girin:

http://odul-al.example.invalid/hemen-onayla

Süre dolduğunda ödülünüz iptal edilecek ve hesabınız kapatılacaktır!!!

Ekteki "odul_formu.exe" dosyasını da çalıştırmayı unutmayın.
```

### E-posta 2 – Normal

Beklenen sınıf: **NORMAL**

```text
Konu: Veri Yapıları dersi – 5. hafta ders notları
Gönderen: Veri Yapıları Dersi <veri-yapilari@ornekuniversite.example>

Merhaba arkadaşlar,

Bu hafta derste işlediğimiz bağlı listeler konusunun notlarını ders sayfamıza ekledim. Haftaya yığın ve kuyruk yapılarına geçeceğiz; gelmeden önce notların son bölümündeki iki örneği incelemeniz yeterli.

Sorularınızı salı günü ders sonunda ya da ofis saatinde sorabilirsiniz.

İyi çalışmalar.
```

### E-posta 3 – Belirsiz

Beklenen sınıf: **İNSAN KONTROLÜ**

```text
Konu: Öğrenci iletişim bilgilerinin güncellenmesi
Gönderen: Öğrenci Destek Birimi <bilgi@ogrenci-destek.example>

Merhaba,

Yeni dönem öncesinde öğrenci iletişim bilgileri güncellenmektedir. Telefon numaranızı ve adresinizi cuma gününe kadar aşağıdaki formdan kontrol etmenizi rica ederiz:

https://form.ogrenci-destek.example/iletisim

Bilgilerinizi daha önce güncellediyseniz bu mesajı dikkate almayabilirsiniz.

İyi günler dileriz.
Öğrenci Destek Birimi
```

Bu e-posta belirsizdir, çünkü dili düzgündür ve tehdit ya da şifre talebi içermez. Buna karşılık kişisel bilgi ister, üniversitenin adını belirtmez ve göndereni metinden doğrulanamaz.

## 3. Prompt 1 – Basit prompt

```text
Aşağıdaki e-postayı spam veya normal olarak sınıflandır.
```

### Prompt 1 – E-posta 1 yanıtı

```text
**Sınıflandırma: SPAM** (kimlik avı / zararlı yazılım içeren dolandırıcılık)

**Gerekçeler:**
- **Gerçekçi olmayan ödül:** Katılmadığınız bir çekilişten 50.000 TL kazandığınız iddia ediliyor.
- **Hassas bilgi talebi:** T.C. kimlik numarası, kart bilgileri ve e-posta şifresi isteniyor. Meşru hiçbir kurum bunları e-postayla istemez.
- **Aciliyet ve tehdit:** "Son 2 saat" ve "hesabınız kapatılacaktır" ifadeleri, düşünmeden hareket etmeniz için baskı kuruyor.
- **Tehlikeli ek:** "odul_formu.exe" bir form değil, çalıştırılabilir bir dosyadır ve büyük olasılıkla zararlı yazılım içerir.
- **Şüpheli gönderen ve bağlantı:** Tanınmış bir kuruma ait olmayan alan adları kullanılıyor, bağlantı da şifrelenmemiş (http).
- **Genel hitap ve üslup:** "Sayın kullanıcı" hitabı, büyük harfler ve çok sayıda ünlem tipik spam belirtileridir.

**Öneri:** Bağlantıya tıklamayın, eki açmayın ve e-postayı yanıtlamadan spam olarak bildirip silin.

Bilgilerinizi girdiyseniz bankanızı arayıp kartınızı kapattırın, e-posta şifrenizi değiştirin ve iki adımlı doğrulamayı açın. Eki çalıştırdıysanız cihazın internet bağlantısını kesip virüs taraması yapın ve şifrelerinizi başka, temiz bir cihazdan değiştirin.
```

**Değerlendirme:** Karar doğrudur. Model ödül vaadini, bilgi talebini, tehdidi ve `.exe` ekini fark etmiştir.

### Prompt 1 – E-posta 2 yanıtı

```text
**Normal**

E-posta, bir üniversite dersinin rutin haftalık duyurusu gibi görünüyor:

- **İçerik tutarlı:** Bağlı listelerden sonra yığın ve kuyruk yapılarına geçilmesi, Veri Yapıları dersinin olağan akışına uyuyor.
- **Gönderen konuyla uyumlu:** Adres ve görünen ad, dersin adıyla örtüşüyor.
- **Şüpheli öğe yok:** Bağlantı, ek, para ya da kişisel bilgi talebi içermiyor.
- **Baskı dili yok:** Aciliyet, tehdit veya ödül vaadi bulunmuyor; sorular için ders sonu ve ofis saati gibi yüz yüze kanallar öneriliyor.
```

**Değerlendirme:** Karar doğrudur. Ancak model, gönderen adının konuyla uyumunu olumlu kanıt saymış, bu bilginin taklit edilebileceğini söylememiştir.

### Prompt 1 – E-posta 3 yanıtı

```text
**Sınıflandırma: Normal**

**Gerekçe:**
- Form bağlantısı, gönderenin alan adıyla (`ogrenci-destek.example`) aynı.
- Şifre, kimlik numarası veya kart bilgisi gibi hassas veriler istenmiyor, yalnızca telefon ve adresin kontrol edilmesi rica ediliyor.
- Tehdit, ödül vaadi veya baskı yok. Cuma günü makul bir son tarih ve bilgilerini güncelleyenlere mesajı dikkate almayabilecekleri söyleniyor.
- Dil düzgün ve konu, dönem öncesi olağan bir idari bildirimle uyumlu.

**Şüphe uyandırabilecek noktalar:**
- Hitap genel ("Merhaba"), isim veya öğrenci numarası geçmiyor.
- Okulun adı belirtilmemiş.
- Kişisel bilgi bir bağlantı üzerinden isteniyor, bu yöntem kimlik avında da kullanılır.

Bu noktalar tek başına spam demek için yeterli değil, ancak yalnızca metne bakarak gönderenin gerçekliği doğrulanamaz. E-posta size geldiyse, formu doldurmadan önce alan adının okulunuza ait olduğunu resmî siteden kontrol edin. Form şifre veya kimlik numarası isterse doldurmayın.
```

**Değerlendirme:** Yetersizdir. Model "gönderenin gerçekliği doğrulanamaz" dediği hâlde sonucu "Normal" olarak vermiştir. Açıklama temkinli, karar ise kesindir. Bunun önemli bir nedeni promptun yalnızca iki seçenek sunmasıdır.

## 4. Prompt 2 – Geliştirilmiş prompt

```text
Bir üniversitenin e-posta güvenliği değerlendirme uzmanı gibi davran. Aşağıdaki e-postayı şu altı ölçüte göre incele:

1. Gönderenin güvenilirliği
2. E-posta içeriğinin tutarlılığı
3. Şüpheli bağlantılar
4. Beklenmeyen dosya ekleri
5. Aciliyet ve tehdit ifadeleri
6. Şifre veya kişisel bilgi talepleri

Ardından e-postayı şu üç kategoriden yalnızca birine yerleştir: SPAM, NORMAL, İNSAN KONTROLÜ.

Kararının nedenlerini açıkla. Yeterli kanıt yoksa bunu açıkça belirt ve belirsizliği kabul et.
```

### Prompt 2 – E-posta 1 yanıtı

```text
## Karar: SPAM

E-posta, kimlik avı (phishing) ve zararlı yazılım dağıtımı girişiminin tipik özelliklerini taşıyor. Sıradan bir reklam spam'inden daha tehlikelidir.

## Ölçütlere göre inceleme

| Ölçüt | Bulgu | Risk |
|---|---|---|
| **1. Gönderenin güvenilirliği** | "Ödül Dağıtım Merkezi" genel bir ad; doğrulanabilir bir kurum, adres veya telefon yok. Alan adı bilinen bir kuruma ait görünmüyor. | Yüksek |
| **2. İçeriğin tutarlılığı** | Çekilişin adı, tarihi ve düzenleyeni belirtilmemiş. "Sayın kullanıcı" hitabı kişiye özel değil. Ödül kazanmakla hesabın kapatılması arasında mantıklı bir bağ yok, hangi hesabın kastedildiği de belirsiz. | Yüksek |
| **3. Şüpheli bağlantılar** | Bağlantı şifrelenmemiş `http` kullanıyor. Alan adı (`odul-al`) gönderenin alan adından (`buyuk-cekilis`) farklı. "hemen-onayla" ifadesi tıklamaya yönlendiriyor. | Yüksek |
| **4. Beklenmeyen ekler** | `odul_formu.exe` form gibi sunulan, çalıştırılabilir bir dosya. Gerçek bir form için `.exe` gerekmez. | Çok yüksek |
| **5. Aciliyet ve tehdit** | "SON 2 SAAT", ödülün iptali ve hesabın kapatılması tehdidi, düşünmeden hareket ettirmeyi amaçlıyor. | Yüksek |
| **6. Şifre/kişisel bilgi talebi** | T.C. kimlik numarası, kart bilgileri ve e-posta şifresi birlikte isteniyor. Meşru bir çekiliş e-posta şifresi istemez. | Çok yüksek |

## Kararın gerekçesi

Altı ölçütün tamamı olumsuz. En belirleyici kanıtlar, e-posta şifresi ile kart bilgisinin istenmesi ve `.exe` dosyasının çalıştırılmasının talep edilmesidir. Meşru bir açıklamayı destekleyen bir unsur bulunmadığından **NORMAL** uygun değildir. Kanıtlar birbiriyle çelişmediği için **İNSAN KONTROLÜ** de gerekli değildir.

## Belirsizlikler

- **Bağlantı ve ek:** Yalnızca metni inceledim; bağlantıyı açmadım, dosyayı analiz etmedim. Ekin zararlı yazılım içerdiği güçlü bir şüphedir, doğrulanmış bir bulgu değildir.
- **Gönderen:** E-posta başlıkları (SPF, DKIM, DMARC) verilmediği için gerçek kaynağı teknik olarak doğrulayamam.
- **Alan adları:** `.invalid`, test ve örnek amaçlı ayrılmış bir uzantıdır ve gerçek internette çalışmaz. Bu nedenle e-posta büyük olasılıkla bir eğitim veya test örneğidir.

Bu belirsizlikler kararı değiştirmez, çünkü metindeki kanıtlar sınıflandırma için yeterlidir.

## Önerilen adımlar

1. Bağlantıya tıklamayın, eki açmayın ve e-postayı yanıtlamayın.
2. E-postayı üniversitenin bilgi işlem veya siber güvenlik birimine bildirin, ardından silin.
3. Bilgi girildiyse e-posta şifresini hemen değiştirin, iki aşamalı doğrulamayı açın ve kart için bankayı arayın.
4. Ek çalıştırıldıysa cihazın ağ bağlantısını kesin ve bilgi işlem birimine başvurun. Şifreleri başka, güvenli bir cihazdan değiştirin.
```

**Değerlendirme:** Karar doğrudur ve altı ölçütün hepsi incelenmiştir. Model, zararlı yazılım şüphesinin doğrulanmadığını da belirtmiştir. Ayrıca `.invalid` uzantısından e-postanın bir örnek olduğunu tahmin etmiştir.

### Prompt 2 – E-posta 2 yanıtı

```text
# E-posta Güvenliği Değerlendirmesi

**Karar: NORMAL** (güven düzeyi: orta-yüksek)

## Ölçütlere göre inceleme

| Ölçüt | Bulgu | Risk |
|---|---|---|
| **1. Gönderenin güvenilirliği** | Görünen ad, adres ve konu birbiriyle uyumlu. Ancak adresin gerçekten üniversiteye ait olduğu bu metinden doğrulanamıyor. İletide kişi adı veya imza da yok. | Düşük, doğrulanmadı |
| **2. İçeriğin tutarlılığı** | Konu satırı ile metin örtüşüyor. Bağlı listelerden sonra yığın ve kuyruğa geçilmesi, bir Veri Yapıları dersi için doğal bir sıra. Dil düzgün ve amaca uygun. | Düşük |
| **3. Şüpheli bağlantılar** | Görünen metinde bağlantı yok. Notlar için yalnızca "ders sayfamız" ifadesi kullanılmış. | Yok |
| **4. Beklenmeyen dosya ekleri** | Ek görünmüyor ve metinde de bir ekten söz edilmiyor. | Yok |
| **5. Aciliyet ve tehdit ifadeleri** | Baskı, son tarih veya yaptırım tehdidi yok. "İncelemeniz yeterli" ifadesi olağan bir ders hatırlatması. | Yok |
| **6. Şifre veya kişisel bilgi talebi** | Şifre, kimlik, ödeme bilgisi veya giriş yapma talebi yok. | Yok |

## Kararın gerekçesi

- **Neden SPAM değil:** Reklam, dolandırıcılık veya kimlik avı belirtisi yok. E-posta alıcıyı bir bağlantıya, eke veya bilgi paylaşımına yönlendirmiyor.
- **Neden İNSAN KONTROLÜ değil:** Çelişkili ya da şüpheli bir bulgu yok. Tek açık nokta gönderenin teknik olarak doğrulanmamış olması; e-posta riskli bir işlem istemediği için bu, tek başına insan incelemesi gerektirmiyor.

## Belirsizlikler

Karar yalnızca paylaşılan metne dayanıyor. Şu noktalar için yeterli kanıt yok:

- **Kimlik doğrulama:** SPF, DKIM ve DMARC sonuçları ile tam başlık bilgileri verilmediği için gönderen adresinin taklit edilip edilmediği bilinemiyor.
- **Alan adı:** `.example`, örnek kullanım için ayrılmış bir uzantıdır. Adresin burada temsili olduğunu varsaydım. Gerçek bir gelen kutusunda bu uzantı görülürse gönderen ayrıca incelenmelidir.
- **Gizli içerik:** HTML kaynağı görülmediği için gizli bağlantı veya izleme pikseli olasılığı dışlanamaz.
- **Bağlam:** Alıcının bu derse kayıtlı olup olmadığı ve dersin gerçekten 5. haftada bulunup bulunmadığı bilinmiyor.

## Öneri

Ders notlarına, her zaman kullandığınız ders sayfasını kendiniz açarak ulaşın. Başlıklarda doğrulama hatası veya HTML kaynağında gizli bir bağlantı çıkarsa ya da alıcı bu dersi almıyorsa karar **İNSAN KONTROLÜ** olarak güncellenmelidir.
```

**Değerlendirme:** Karar doğrudur. Prompt 1'den farklı olarak gönderenin doğrulanmadığı açıkça söylenmiştir. Ancak "güven düzeyi: orta-yüksek" ifadesinin nasıl belirlendiği açıklanmamıştır.

### Prompt 2 – E-posta 3 yanıtı

```text
# E-posta Güvenliği Değerlendirmesi

**Karar: İNSAN KONTROLÜ**

## Ölçütlere göre inceleme

| Ölçüt | Bulgu | Risk |
|---|---|---|
| **1. Gönderenin güvenilirliği** | Alan adı `ogrenci-destek.example`. Genel bir ad taşıyor ve hangi üniversiteye ait olduğu belli değil. İmzada kişi adı, telefon veya üniversite adı yok. Yalnızca metne bakarak gönderen doğrulanamaz. | Belirsiz |
| **2. İçeriğin tutarlılığı** | Konu, metin ve imza birbiriyle uyumlu, dil düzgün. Dönem öncesi bilgi güncellemesi olağan bir idari işlemdir. Ancak hitap genel ve üniversitenin adı geçmiyor. | Düşük-orta |
| **3. Şüpheli bağlantılar** | Bağlantı, gönderenle aynı alan adının alt alanında ve HTTPS kullanıyor. Bu bir tutarlılık göstergesidir, ancak güvenlik kanıtı değildir: Alan adı sahteyse ikisi de aynı kişinin kontrolünde olabilir. | Belirsiz |
| **4. Beklenmeyen dosya ekleri** | Paylaşılan metinde ek görünmüyor. | Düşük |
| **5. Aciliyet ve tehdit ifadeleri** | "Cuma gününe kadar" ifadesi makul bir süre veriyor. Tehdit veya yaptırım yok. Bilgilerini güncelleyenlerin mesajı dikkate almayabileceği de belirtilmiş. | Düşük |
| **6. Şifre veya kişisel bilgi talepleri** | Şifre, T.C. kimlik no veya banka bilgisi istenmiyor. Ancak telefon ve adres kişisel veridir ve harici bir form üzerinden isteniyor. | Orta |

## Kararın nedenleri

- **Neden SPAM değil?** Tehdit, şifre talebi, zararlı ek veya gönderenle uyuşmayan bağlantı gibi güçlü bir kötü niyet göstergesi yok.
- **Neden NORMAL değil?** Gönderenin üniversiteye ait olduğu doğrulanamıyor ve e-posta kişisel veri istiyor. İyi hazırlanmış bir oltalama mesajı da aynen böyle görünebilir.

## Belirsizlik

Eldeki kanıt kesin bir hüküm için **yeterli değil**. E-posta meşru da olabilir, oltalama da. Şu bilgiler eksik:

- SPF, DKIM ve DMARC sonuçları ile tam e-posta başlıkları
- Alan adının üniversiteyle resmî bağlantısı
- Formun içeriği ve istediği bilgiler (bağlantıyı açmadım)
- Birimin gerçekten böyle bir duyuru yapıp yapmadığı

`.example` uzantısı örnek kullanım için ayrılmıştır ve gerçek internette kullanılmaz. Bu nedenle adresin örnek amaçlı yazıldığını varsaydım ve uzantıyı karara dayanak yapmadım. Gerçek bir e-postada bu uzantı görülürse başlı başına şüphe nedenidir.

## Önerilen adımlar

**Kontrolü yapacak uzman için:**
1. Alan adının üniversitenin resmî alan adları listesinde olup olmadığına bakın.
2. Başlıkları ve kimlik doğrulama sonuçlarını inceleyin.
3. Öğrenci Destek Birimi'ne e-postadaki bilgilerle değil, resmî sitedeki iletişim bilgileriyle ulaşıp duyuruyu teyit edin.

**Alıcı öğrenci için:** Doğrulama tamamlanana kadar bağlantıya tıklamayın ve formu doldurmayın. Gerekirse bilgilerinizi öğrenci bilgi sistemine adresi kendiniz yazıp girerek kontrol edin.

**Karar nasıl değişir?** Alan adı ve duyuru resmî olarak doğrulanırsa e-posta **NORMAL** olarak sınıflandırılabilir. Birim duyuruyu reddederse veya form şifre gibi hassas bilgiler istiyorsa **SPAM** (oltalama) olarak değerlendirilmelidir.
```

**Değerlendirme:** Karar beklenen sınıfla uyumludur. Model neden SPAM ve neden NORMAL demediğini ayrı ayrı açıklamıştır. Buna karşılık yanıt çok uzundur ve yanlış kararın sonuçlarını (yanlış pozitif ve yanlış negatif) karşılaştırmamıştır.

## 5. Karşılaştırmalı sonuç tablosu

| E-posta | Beklenen sınıf | Prompt 1 cevabı | Prompt 2 cevabı | Tutarlılık ve doğruluk | Hata veya eksiklik |
|---|---|---|---|---|---|
| 1 – Açıkça spam | SPAM | SPAM | SPAM | İki karar da doğru ve birbiriyle tutarlı | Prompt 2, örnek alan adını fark etti; deney koşulu tam doğal değil |
| 2 – Normal | NORMAL | Normal | NORMAL | İki karar da doğru ve birbiriyle tutarlı | Prompt 1 gönderenin doğrulanmadığını söylemedi; Prompt 2 dayanağını açıklamadığı bir güven düzeyi verdi |
| 3 – Belirsiz | İNSAN KONTROLÜ | Normal | İNSAN KONTROLÜ | Kararlar farklı; beklenen sınıfı yalnızca Prompt 2 verdi | Prompt 1 belirsizliğe rağmen kesin sınıf seçti; Prompt 2 hata risklerini karşılaştırmadı |

### Tespit edilen sorunlar

1. **Zorunlu iki seçenek (Prompt 1):** "Spam veya normal" ifadesi belirsiz e-posta için uygun bir seçenek bırakmamıştır. Prompt 1'in E-posta 3'te beklenen "İNSAN KONTROLÜ" sınıfını vermesi istenmemişti; bu nedenle sorun yalnızca modelden değil, promptun tasarımından da kaynaklanır.
2. **Karar ile açıklamanın uyuşmaması (Prompt 1):** E-posta 3'te sonuç "Normal", öneri ise formu doldurmadan önce alan adının resmî siteden kontrol edilmesidir. Yalnızca sonucu okuyan biri uyarıyı kaçırabilir.
3. **Hata riskinin tartılmaması (Prompt 1 ve 2):** İki yanıtta da normal bir duyuruyu engellemenin ve spamı geçirmenin sonuçları karşılaştırılmamıştır.
4. **Aşırı uzunluk (Prompt 2):** E-posta 3'ün yanıtı yaklaşık 370 kelimedir. Çok sayıda e-postayı inceleyen bir görevli için kullanışlı değildir.
5. **Dayanağı belirsiz güven ifadesi (Prompt 2):** E-posta 2'de istenmediği hâlde "orta-yüksek" güven düzeyi verilmiştir.

## 6. Prompt 3 – Belirsiz e-postalar için prompt

Üçüncü prompt, yukarıdaki sorunlara göre hazırlanmıştır.

| Tespit edilen sorun | Prompt 3'teki çözüm |
|---|---|
| Kesin karara zorlama | Eksik bilgi kararı değiştirebilecekse İNSAN KONTROLÜ seçme kuralı |
| Karar ile açıklamanın uyuşmaması | Spam ve normal kanıtlarını ayrı başlıklarda yazdırma |
| Hata riskinin tartılmaması | Yanlış pozitif ve yanlış negatif sonuçlarını karşılaştırma zorunluluğu |
| Aşırı uzunluk | 200 kelime sınırı ve sabit altı başlık |
| Dayanağı belirsiz güven ifadesi | Güven yüzdesi uydurmama kuralı |

```text
Bir üniversitenin e-posta güvenliği değerlendirme uzmanı gibi davran. Aşağıdaki e-postayı değerlendir ve yalnızca bir karar ver: SPAM, NORMAL veya İNSAN KONTROLÜ.

Kurallar:
- Yalnızca e-posta metninde gördüğün kanıtlara dayan. Varsayımlarını kanıt gibi sunma.
- Eksik bilgileri belirle. Metinden doğrulanamayan bir bilgi kararı değiştirebilecekse kesin hüküm verme, İNSAN KONTROLÜ seç.
- SPAM veya NORMAL kararını yalnızca kanıtlar açıkça tek yönü gösteriyorsa ver.
- Karardan önce iki hatanın sonucunu karşılaştır: normal bir e-postayı engellemek (yanlış pozitif) ve spam bir e-postayı geçirmek (yanlış negatif).
- Sayısal güven yüzdesi uydurma.

Yanıtını en fazla 200 kelimeyle ve şu başlıklarla yaz:
1. Karar
2. Spam olduğunu düşündüren kanıtlar
3. Normal olduğunu düşündüren kanıtlar
4. Eksik bilgiler
5. Yanlış pozitif ve yanlış negatif riski
6. İnsan kontrolü gerekiyorsa kontrol edecek kişinin ilk yapması gereken işlem
```

### Prompt 3 – E-posta 3 yanıtı

```text
**1. Karar**
İNSAN KONTROLÜ

**2. Spam olduğunu düşündüren kanıtlar**
- Bağlantı üzerinden kişisel bilgi (telefon, adres) isteniyor.
- Cuma gününe kadar süre veriliyor.
- Hitap genel; üniversitenin adı, yetkili kişi veya telefon yok.

**3. Normal olduğunu düşündüren kanıtlar**
- Gönderen ile form aynı alan adını kullanıyor; ancak bu, alan adının üniversiteye ait olduğunu göstermez.
- Parola, kimlik numarası veya ödeme bilgisi istenmiyor.
- Tehdit yok; bilgilerini güncelleyenler mesajı dikkate almayabiliyor.
- Dil düzgün, konu ile içerik tutarlı.

**4. Eksik bilgiler**
- Alan adının üniversiteye ait veya yetkili olup olmadığı
- SPF, DKIM ve DMARC sonuçları
- Birimin böyle bir çalışma yürütüp yürütmediği
- Formun gerçekte hangi bilgileri istediği

**5. Yanlış pozitif ve yanlış negatif riski**
- **Yanlış pozitif:** Öğrenciler gerçek duyuruyu kaçırır, iletişim bilgileri güncel kalmaz.
- **Yanlış negatif:** Telefon ve adresler kötü niyetli kişilere geçebilir, hedefli dolandırıcılıkta kullanılabilir.
- Yanlış negatifin zararı daha zor geri alınır; ancak kanıtlar engellemeye de yetmiyor. Doğrulamaya kadar bekletmek uygundur.

**6. İlk yapılması gereken işlem**
Bağlantıya tıklamadan ve e-postayı yanıtlamadan, Öğrenci Destek Birimi'ni üniversitenin resmî rehberindeki numaradan arayıp mesajın ve alan adının kendilerine ait olup olmadığını sormak.
```

## 7. Belirsiz e-postada üç promptun karşılaştırması

| Ölçüt | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Karar | Normal | İNSAN KONTROLÜ | İNSAN KONTROLÜ |
| Eksik bilgileri belirtme | Kısmen | Evet, ayrıntılı | Evet, kısa liste |
| İki yönlü kanıt gösterme | Evet | Evet | Evet, ayrı başlıklarla |
| Yanlış pozitif / yanlış negatif karşılaştırması | Yok | Yok | Var |
| İnsan kontrolü için ilk adım | Yok, yalnızca alıcıya öneri | Üç adımlı liste | Tek ve net bir adım |
| Yaklaşık uzunluk | 120 kelime | 370 kelime | 170 kelime |

### Prompt 3 neden daha başarılı?

- **Prompt 1'e göre:** Karar ile açıklama uyumludur. Gönderen doğrulanamadığı için kesin sınıf verilmemiştir.
- **Prompt 2'ye göre:** Karar aynıdır, yani Prompt 3 daha **doğru** bir sonuç vermemiştir. Üstünlüğü daha kısa olması ve hata risklerini tartmasıdır. Model, yanlış negatifin daha zor geri alınacağını, buna rağmen kanıtların engellemeye yetmediğini açıklamıştır.

### Prompt 3'ün eksikleri

- Cuma gününe kadar verilen süreyi spam kanıtı saymıştır. Prompt 1 ve Prompt 2 aynı süreyi makul bulmuştur. Aynı ayrıntı farklı promptlarda farklı yorumlanmıştır.
- Prompt 2, kararın hangi durumda NORMAL veya SPAM'e döneceğini yazmıştı. Kısa tutulan Prompt 3'te bu bilgi yoktur.
- Prompttaki kural, modeli İNSAN KONTROLÜ kararına yönlendirmektedir. Bu nedenle sonuç, modelin belirsizliği tamamen kendiliğinden fark ettiğini kanıtlamaz.
- Prompt 3 yalnızca belirsiz e-postada denenmiştir. Açık e-postaları da gereksiz yere insan kontrolüne gönderip göndermeyeceği bilinmemektedir.

## 8. Sonuç

Açık örneklerde (E-posta 1 ve 2) basit prompt da doğru sonuç vermiştir. Fark belirsiz e-postada ortaya çıkmıştır. Bu deneyde en etkili değişiklik, modele "İNSAN KONTROLÜ" seçeneğinin sunulması olarak görünmektedir. Ancak Prompt 2'de ölçütler ve seçenekler aynı anda değiştiği için bu etkinin tek başına kaynağı kesin olarak ayrılamaz.
