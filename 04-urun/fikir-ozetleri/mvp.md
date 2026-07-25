# MVP: Online Meme Parti Oyunu (Türkiye Pilot)

- **Tarih:** 2026-07-25
- **Fikir sürümü:** Revizyonlu (daraltılmış MVP, sadece TR, geçici medya)

---

## Nihai Fikir Tanımı

Oyuncuların bir durum karşısında dahili meme kütüphanesinden veya kendi galerilerinden video, GIF veya fotoğraf seçerek komik meme'ler paylaştığı, anonim oylamayla en komik olanın seçildiği, Türkçe mobil parti oyunu. Medya içerikleri oyun oturumu süresince geçici olarak paylaşılır, depolanmaz.

---

## Hedef Kullanıcı ve İlk Segment

- **Yaş:** 15-30 yaş
- **Konum:** Türkiye (ilk test: Antalya ve Isparta üniversite öğrencileri)
- **Davranış:** Arkadaş grubuyla uzaktan eğlenmek isteyen, meme kültürüne aşina gençler
- **Kullanım anı:** Parti öncesi, ders arası, arkadaş buluşması, uzaktan görüşme

---

## Doğrulama Yolu (B2C / Self-Service)

- **Doğrulama birimi:** 50-100 test kullanıcısı
- **Erişim kanalı:** WhatsApp grupları, üniversite toplulukları, birebir davet
- **Başarı ölçütü:** Kullanıcıların %40'ı 2'den fazla oyun oturumu başlatırsa talep doğrulanmış sayılır
- **Test süresi:** 2-4 hafta

---

## Çözülen Ana Problem

Arkadaş grubunun uzaktan, gerçek zamanlı, görsel ve komik içeriklerle eğlenmesini sağlamak. Mevcut çözümler (WhatsApp, Zoom) bu interaktif oyun deneyimini sunmaz. Rakipler video desteği vermez.

---

## MVP'nin Tek Çekirdek Vaadi

"Arkadaşlarınla komik durumlara video ve meme'lerle cevap ver, en komik olanı seçin."

---

## MVP Kapsamındaki Özellikler (Zorunlu)

1. **Oda sistemi + ayarlar:** Bir oyuncu oda oluşturur, 4 haneli kod üretilir, diğerleri kodla katılır. Oda oluştururken host şu ayarları belirler:
   - Tur sayısı: 3 / 5 / 7 / 10
   - Oylama süresi: 10 / 15 / 20 / 30 saniye
2. **Durum havuzu + özel durum:** 200+ hazır komik Türkçe durum, 5 kategoride (Genel, Öğrenci & Okul, İş & Çalışma, İlişkiler, Sosyal Medya). Her tur başında rastgele bir hazır durum önerilir. Host ister bunu onaylar, ister "Kendin Yaz" diyerek özel durum girer.
3. **Dahili meme kütüphanesi:** 150+ medya (klasik caps, GIF, 3-5 sn kısa video klip). Kategorilere ayrılmış. Tüm kütüphane oyuncuya açık, istenen medya seçilebilir.
4. **Medya yükleme:** Galeriden video (max 10 sn, otomatik kırpıcı ile 3-10 sn arası seçilir), GIF veya fotoğraf seçme (otomatik sıkıştırma: max 800x800px, WebP/JPEG). Süre dolan oyuncu pas geçer, o tur için medya göndermez.
5. **Geçici paylaşım:** Medya oyun oturumu boyunca sunucu belleğinde tutulur, oyun bitince silinir. Kalıcı depolama yok.
6. **Anonim gösterim + shuffle:** Her tur gönderilen medyalar rastgele karıştırılır. "1. Oyuncu", "2. Oyuncu" etiketiyle sırayla gösterilir. Sıralama her tur değiştiği için kimlik tahmin edilemez.
7. **Izgara oylama:** Tüm medyalar küçük thumbnail olarak "1. Oyuncu", "2. Oyuncu" etiketiyle yan yana dizilir. Herkes kendi hariç en komik olana oy verir.
8. **Puanlama:** En çok oyu alan kazanır. Beraberlikte eşit puan alınır. Skor tablosu her tur sonunda güncellenir.
9. **Türkçe arayüz:** Tamamen Türkçe

---

## MVP Kapsamı Dışı (v2 veya sonrası)

- Rastgele eşleşme (matchmaking)
- Kullanıcı hesabı / profil / arkadaş listesi
- Global / İngilizce yerelleştirme
- Reklam veya abonelik sistemi
- Sohbet / mesajlaşma
- Liderlik tablosu / rozetler / başarımlar
- Oyun kaydı / tekrar izleme
- Moderasyon / içerik filtreleme (ilk testte gerek yok, kapalı gruplar)

---

## İlk Test Yolu

Kapalı beta. Uygulama TestFlight (iOS) ve Google Play Internal Testing (Android) üzerinden davetli kullanıcılara dağıtılır. Herkese açık yayınlanmaz.

---

## Başarı Metrikleri

| Metrik | Eşik |
|--------|------|
| Test kullanıcısı sayısı | 50+ |
| Oyun başına ortalama oyuncu | 3+ |
| Kullanıcı başına ortalama oyun sayısı | 2+ |
| Oturum tamamlama oranı | %70+ (başlayan oyunun oylamaya kadar gitmesi) |
| Kullanıcı geri bildirimi | "Eğlenceli", "Tekrar oynarım" ağırlıklı |

---

## Doğrulama Birimine Ulaşma Planı

1. **Hafta 1-2:** Geliştirici MVP'yi hazırlar. Sen eş zamanlı olarak hedef WhatsApp gruplarına katıl, üniversite topluluklarıyla iletişime geç.
2. **Hafta 3:** 20-30 yakın arkadaşa TestFlight/Internal Testing linki gönder, ilk geri bildirimi topla.
3. **Hafta 4:** Üniversite gruplarına yay, 50+ kullanıcıya ulaş. Anket yap.

---

## En Büyük Riskler ve Test Planı

| Risk | Olasılık | Etki | Test Planı |
|------|---------|------|------------|
| P2P medya transferi yavaş / kopuyor | Orta | Yüksek | İlk testte farklı ağ koşullarında dene (WiFi vs 4G) |
| Kullanıcılar kendi medyasını yüklemekte tembel | Orta | Orta | Kütüphane alternatif olarak sunuluyor. Hangi kaynağın daha çok kullanıldığını ölç. |
| 4 haneli kod yetmiyor / çakışıyor | Düşük | Düşük | Testte gözlemle, gerekirse 6 haneye çıkar |
| Kullanıcı edinimi zor | Yüksek | Orta | Birebir davet + kampüs yüzyüze tanıtım desteği |
| Uygunsuz içerik yükleme | Düşük | Orta | Kapalı beta olduğu için ilk testte düşük risk. v2'de raporlama butonu ekle. |
