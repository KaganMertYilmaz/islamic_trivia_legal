---
title: Gizlilik Politikası
---

# Islamic Trivia — Gizlilik Politikası

**Son güncelleme:** 2026-12-27

Bu belge, **Islamic Trivia** mobil uygulamasının (bundan sonra "Uygulama")
kullanıcılarından hangi verileri topladığını, neden topladığını, nasıl
sakladığını ve haklarınızı nasıl kullanabileceğinizi anlatır.

---

## 1. Veri Sorumlusu

| | |
|--|--|
| Veri sorumlusu | **Hüseyin Kıran ve Kağan Mert Yılmaz** (Islamic Trivia ekibi, bireysel geliştiriciler) |
| İletişim | **islamstrivia@gmail.com** |
| Uygulama | Islamic Trivia — Mobil İslami Öğrenme Uygulaması |

Bu belge **6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK)
Madde 10** kapsamında aydınlatma yükümlülüğünü ve AB **GDPR Madde 13**
gerekliliklerini yerine getirir.

---

## 2. Toplanan veriler

Uygulamayı kullandığınızda yalnızca aşağıdaki veriler toplanır:

### 2.1. Hesap verileri (zorunlu)
- **E-posta adresiniz**
- **Kimlik doğrulama sağlayıcı bilgisi** (Google, Apple, e-posta/şifre)
- **Firebase Authentication kullanıcı kimliği (UID)** — sadece sistemin
  iç tanıtıcısı, üçüncü taraflarca çözümlenemez
- (Google/Apple ile giriş yaparsanız) sağlayıcının verdiği görünen ad

### 2.2. Kullanım verileri (özelliklerin çalışması için)
- **Quiz ilerlemeniz**: hangi modüllerden geçtiniz, hangi soruları gördünüz,
  hangilerinde yanlış cevap verdiniz
- **Adaptif öğrenim profili**: alt başlık başına ustalık değerleriniz
- **Beğendiğiniz ayetler** ve **oluşturduğunuz playlist'ler**
- **Hadis işaretlerimiz**
- **Zikir/vird sayaç değerleriniz**
- **Quiz istatistikleri**: XP, seviye, doğru sayısı

### 2.3. Toplanmayan veriler
- Konum bilginiz, telefon numaranız, doğum tarihiniz, fotoğraflarınız
- Kişiler listesi, takvim, ses kayıtları
- Reklam tanıtıcıları (IDFA / GAID)
- Üçüncü taraf izleme verileri (analytics SDK kullanılmıyor)

---

## 3. Hangi amaçla işleniyor?

Toplanan veriler **yalnızca** şu amaçlarla işlenir:

1. **Uygulamanın çalıştırılması** — quiz akışı, ilerleme takibi,
   adaptif soru seçimi
2. **Birden fazla cihazda senkronizasyon** — telefonunuzu değiştirseniz
   bile ilerlemenizi koruma
3. **Hesap güvenliğini sağlama** — yetkisiz erişimi engelleme

Hiçbir veri reklam amacıyla, profilleme amacıyla veya ticari satış
amacıyla işlenmez.

---

## 4. Hukuki dayanak

İşleme, **KVKK Madde 5/1** (açık rıza) ve **GDPR Madde 6/1-a** (consent)
çerçevesinde, hesap oluştururken verdiğiniz açık rızaya dayanır.
Rızanızı her zaman geri çekebilirsiniz: Uygulama içinde
**Ayarlar → Hesabı Sil** ile.

---

## 5. Verileriniz kimlerle paylaşılır?

Verileriniz Google'ın bulut altyapısı **Firebase** üzerinde saklanır:

| Hizmet | Sağlayıcı | İşleme amacı |
|--------|-----------|--------------|
| Firebase Authentication | Google Ireland Ltd. | Hesap girişi + token yönetimi |
| Cloud Firestore | Google LLC | Verilerin saklanması + cihazlar arası senkron |

Bu sağlayıcılar **veri işleyen** sıfatıyla hareket eder; verileriniz
üzerinde bağımsız kullanım hakları yoktur. Firebase'in kendi gizlilik
politikası: <https://firebase.google.com/support/privacy>

Bu iki sağlayıcı dışında verileriniz **hiçbir üçüncü tarafla
paylaşılmaz** — analytics SDK, reklam ağı, pazarlama platformu gibi
araçlar kullanılmamaktadır.

---

## 6. Yurt dışı veri aktarımı

Firebase sunucuları AB ve ABD bölgelerinde bulunmaktadır. Bu, KVKK
Madde 9 ve GDPR Bölüm V kapsamında yurt dışı veri aktarımıdır. Google
LLC'nin AB-ABD Veri Koruma Çerçevesi uyumu mevcuttur:
<https://www.dataprivacyframework.gov/>

---

## 7. Veriler ne kadar saklanır?

- **Aktif hesap süresince**: tüm veriler saklanır.
- **Hesap silindiğinde**: Uygulama içinden **Ayarlar → Hesabı Sil**
  butonuna basıldığında **tüm verileriniz aynı anda kalıcı olarak
  silinir** (hesap kaydı + Firestore'daki tüm kullanıcı dökümanları +
  cihazınızdaki yerel kopyalar). Geri alınamaz. Yedek tutulmaz.
- Bağımsız bir saklama süresi politikamız yoktur — siz silmediğiniz
  sürece sınırsız saklanır, sildiğiniz an anında yok olur.

---

## 8. Haklarınız (KVKK Madde 11 + GDPR Madde 15-22)

Veri sorumlusuna başvurarak şu haklara sahipsiniz:

1. **Bilgi alma** — verilerinizin işlenip işlenmediğini öğrenme
2. **Erişim** — işlenen verilerinizin kopyasını isteme
3. **Düzeltme** — yanlış/eksik verilerin düzeltilmesini isteme
4. **Silme** — verilerinizin silinmesini isteme (Uygulama içinden
   bir tıkla yapabilirsiniz: **Ayarlar → Hesabı Sil**)
5. **İşlemeyi sınırlama** — belirli bir amaç için işlemeyi durdurma
6. **Veri taşınabilirliği** — verilerinizi makine-okunabilir formatta
   isteme
7. **İtiraz etme** — otomatik işlemeye veya profillemeye karşı çıkma
   (Uygulamada otomatik profileme yapılmıyor; adaptif öğrenim sadece
   sizin gördüğünüz cevaplara göre çalışır)
8. **Rıza geri alma** — verdiğiniz rızayı her zaman geri çekme

Bu haklarınızı kullanmak için **islamstrivia@gmail.com** adresine
e-posta gönderebilirsiniz. Talepler **en geç 30 gün içinde**
yanıtlanır.

KVKK haklarınız konusunda Kişisel Verileri Koruma Kurumu'na şikayette
bulunabilirsiniz: <https://www.kvkk.gov.tr/>

---

## 9. Çocuklar

Uygulama **13 yaş ve üzeri** kullanıcılar için tasarlanmıştır. Bilerek
13 yaş altı çocuklardan veri toplamayız. 13 yaş altı bir çocuğun
hesap açtığını fark edersek hesabını ve verilerini hemen sileriz.
Ebeveynler **islamstrivia@gmail.com** üzerinden talepte bulunabilir.

---

## 10. Güvenlik

- Tüm iletişim **HTTPS / TLS 1.2+** ile şifrelenir
- Firebase Authentication, **endüstri-standart token tabanlı kimlik
  doğrulama** kullanır
- Firestore Güvenlik Kuralları her kullanıcının **yalnızca kendi
  verisine erişebileceği** şekilde yapılandırılmıştır
- Geliştiricinin kendisi de dahil **hiç kimse şifrenizi göremez** —
  Firebase yalnızca tek yönlü hash olarak saklar

Hiçbir sistem %100 güvenli değildir; verilerinizin güvenliği için
makul tüm önlemler alınır ama mutlak garanti verilemez. Olası bir
veri ihlali durumunda KVKK Madde 12 gereği 72 saat içinde Kurum'a ve
etkilenen kullanıcılara bildirim yapılır.

---

## 11. Çerezler / izleme

Uygulama bir mobil uygulamadır, web çerezi kullanmaz. Reklam
tanıtıcısı (Apple IDFA, Google GAID) **okunmaz**. App Tracking
Transparency izni istenmez.

---

## 12. Üçüncü taraf bağlantıları

Uygulama içerisindeki bazı bağlantılar (örn. Firebase'in kendi
politikası) üçüncü taraf sitelerine yönlendirebilir. Bu sitelerin
gizlilik uygulamalarından sorumlu değiliz.

---

## 13. Politikadaki değişiklikler

Bu politikada değişiklik yapıldığında **"Son güncelleme"** tarihi en
üstte güncellenir. Önemli değişiklikler (toplanan veri türü değişimi,
yeni veri paylaşımı) Uygulama içinde bir bildirimle duyurulur.

---

## 14. İletişim

Gizlilik ile ilgili tüm soru, talep ve şikayetler için:

**Islamic Trivia ekibi** — Hüseyin Kıran, Kağan Mert Yılmaz
E-posta: **islamstrivia@gmail.com**

---

*Bu politika İngilizce çevirisini henüz içermiyor. İngilizce versiyon
ileride eklenecektir; o güne kadar Türkçe metin geçerlidir.*
