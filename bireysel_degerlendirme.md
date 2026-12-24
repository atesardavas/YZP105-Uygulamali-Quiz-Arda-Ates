# Görev 5 – Bireysel Değerlendirme

## 1. Hesaplamalar sırasında hangi sonuca ulaşmak beni şaşırttı?

Beni en çok şaşırtan, spam olarak işaretlenen e-postaların yalnızca %60'ının gerçekten spam olmasıydı. Sistem spamların %80'ini yakaladığı için ilk bakışta başarılı görünüyor. Fakat işaretlenen 80 e-postanın 32'si normal çıktı.

Normal e-postaların yanlış işaretlenme olasılığı yaklaşık %13,33. Bu oran düşük görünüyor, ama 240 normal e-posta olduğu için 32 hataya karşılık geliyor. Buradan, bir yüzdeyi yorumlarken hangi gruba bölündüğüne de bakmam gerektiğini anladım.

## 2. Yapay zekânın ürettiği hangi cevabı yetersiz buldum?

Basit promptun belirsiz e-postaya (E-posta 3) verdiği cevabı yetersiz buldum. Yapay zekâ e-postayı "Normal" olarak sınıflandırdı, ama aynı cevapta "gönderenin gerçekliği doğrulanamaz" dedi. Yalnızca ilk satırı okuyan biri formu güvenle doldurabilirdi.

Bunda promptun da payı vardı, çünkü yalnızca "spam veya normal" seçeneklerini sunuyordu. "İNSAN KONTROLÜ" seçeneği olan ikinci ve üçüncü promptlarda cevap daha temkinliydi. İkinci promptun cevabı da kusursuz değildi: Karar uygundu, fakat cevap çok uzundu ve yanlış kararın sonuçlarını karşılaştırmıyordu.

## 3. İnsan kontrolünün gerekli olduğu bir durum

Üçüncü e-posta buna iyi bir örnek. Mesaj, telefon ve adres bilgilerinin bir form üzerinden kontrol edilmesini istiyor. Dili düzgün, tehdit yok ve şifre istemiyor. Ancak gönderenin gerçekten üniversiteye ait olup olmadığı metinden anlaşılmıyor.

E-posta gerçekse engellenmesi, öğrencilerin duyuruyu kaçırmasına neden olur. Sahteyse geçirilmesi, kişisel bilgilerin kötü niyetli kişilere ulaşmasına yol açabilir. Bir görevli, ilgili birimi resmî telefon numarasından arayarak bunu öğrenebilir. Metne bakan yapay zekâ ise bu doğrulamayı kendi başına yapamaz.

Karar mekanizmasındaki C (%67) ve D (%52) e-postaları da benzer durumda. Bu yüzden Sistem 2'de ikisini de insan kontrolüne yönlendirdim.

## 4. Sistemi geliştirme imkânım olsaydı ilk olarak neyi değiştirirdim?

İlk olarak sistemin iki seçenekli karar yapısını değiştirir, araya insan kontrolü aşamasını eklerdim. Mevcut sistemde en sık görülen hata, normal e-postaların engellenmesi: 32 yanlış engellemeye karşılık 12 kaçırılmış spam var.

Sistem 2'deki gibi yalnızca %85 ve üzeri skorları doğrudan engeller, %50 ile %85 arasını bir görevliye gönderirdim. Bu değişikliğin 32 hatayı ne kadar azaltacağını şu an söyleyemem, çünkü veri setindeki e-postaların skorları verilmedi. Bu nedenle eşikleri kullanmadan önce gerçek sonucu bilinen e-postalarla denerdim. Precision değerinin %60'tan yükselip yükselmediğine, Recall değerinin de %80'in çok altına düşüp düşmediğine bakardım.
