# PRD: Online Meme Parti Oyunu (Türkiye Pilot MVP)

- **Tarih:** 2026-07-25
- **Platform:** iOS + Android (React Native veya Flutter önerilir)
- **Dil:** Türkçe
- **Temel:** `04-urun/fikir-ozetleri/mvp.md`

---

## 1. Ürün Özeti

Oyuncuların belirlenen komik bir duruma karşılık dahili meme kütüphanesinden veya kendi galerilerinden video (max 15sn), GIF veya fotoğraf seçip anonim oylamayla en komik olanı seçtiği, Türkçe mobil parti oyunu. Medyalar oyun oturumu boyunca geçici transfer edilir, depolanmaz.

---

## 2. Kullanıcı Akışı

### 2.1 Oyun Başlatma

1. **Ev sahibi** uygulamayı açar, "Oyun Başlat" butonuna basar
2. **Oda ayarları** ekranı açılır:
   - Tur sayısı: 3 / 5 / 7 / 10 (varsayılan: 5)
   - Oylama süresi: 10 / 15 / 20 / 30 saniye (varsayılan: 15)
   - Host "Odayı Oluştur" der
3. Sistem 4 haneli oda kodu üretir (örnek: `4829`)
4. Ev sahibi kodu arkadaşlarına WhatsApp / mesaj ile paylaşır
5. **Diğer oyuncular** uygulamayı açar, "Oyuna Katıl" butonuna basar, kodu girer
6. Lobide oyuncu listesi canlı güncellenir (isim veya rumuz), ayarlar gösterilir
7. Ev sahibi "Başlat" dediğinde oyun başlar

### 2.2 Tur Akışı (her tur)

1. **Durum gösterilir / yazılır:** Her tur başında rastgele bir hazır durum metni önerilir (örn: "Sınavdan 1 alınca ben"). Host 10 saniye içinde "Onayla" derse oyun bu durumla başlar, "Kendin Yaz" derse kendi durum metnini girer. Host yazdığında diğer oyuncular 3 saniye durumu okur.
2. **Medya seçme:** Her oyuncuya 30 saniye verilir. İki kaynaktan seçim yapabilir:
   - **Kütüphane:** Uygulama içi hazır meme havuzundan video, GIF veya görsel seçer
   - **Galeri:** Telefon galerisinden video (max 10sn, dahili kırpıcı ile 3-10sn arası seçilir), GIF veya fotoğraf seçer. Fotoğraflar otomatik sıkıştırılır (800x800px, WebP/JPEG).
   - "Gönder" butonuyla onaylar. Süre dolan oyuncu pas geçer, o tur medya göndermez.
3. **Sıralı gösterim:** Tüm oyuncular medyasını gönderdikten sonra (veya süre dolunca), medyalar her tur rastgele karıştırılarak (shuffle) sırayla ekranda gösterilir. "1. Oyuncu", "2. Oyuncu", "3. Oyuncu" şeklinde etiketlenir ancak sıralama her tur değiştiği için kimlik tahmin edilemez. Videolar kendi süresince (max 15sn), GIF ve görseller 5 saniye gösterilir, otomatik geçer.
4. **Izgara oylama:** Tüm medyalar thumbnail olarak "1. Oyuncu", "2. Oyuncu" etiketiyle yan yana dizilir. Her oyuncu kendi medyası hariç en komik bulduğu bir tanesine oy verir. 15 saniye süre (host ayarına göre).
5. **Tur sonucu:** En çok oyu alan medya ve sahibi (rumuz) açıklanır. Beraberlikte eşit puan verilir, birden fazla kazanan olabilir. Puanlar güncellenir.
6. Sonraki tura geçilir.

### 2.3 Oyun Sonu

- Toplam tur sayısı host tarafından oda oluşturulurken belirlenir (varsayılan: 5 tur)
- Son tur bittiğinde toplam skor tablosu gösterilir
- Kazanan açıklanır
- "Yeni Oyun" veya "Çıkış" seçenekleri sunulur

---

## 3. Ekranlar

| Ekran | Açıklama |
|-------|----------|
| **Ana Ekran** | "Oyun Başlat" ve "Oyuna Katıl" butonları |
| **Oda Ayarları** | Tur sayısı seçimi (3/5/7/10), oylama süresi seçimi (10/15/20/30sn), "Odayı Oluştur" butonu |
| **Lobi** | Oyuncu listesi, oda kodu (kopyalanabilir), oyuncu sayısı, "Başlat" butonu (sadece ev sahibinde) |
| **Durum Ekranı** | Rastgele hazır durum metni, "Onayla" ve "Kendin Yaz" butonları (sadece host). Host yazdıysa diğer oyunculara 3sn gösterilir. |
| **Medya Seçme** | İki sekme: "Kütüphane" ve "Galeri". Kütüphane sekmesinde kategorize edilmiş tüm hazır medyalar, galeri sekmesinde telefon galerisi. Medya önizleme, "Gönder" butonu, geri sayım sayacı |
| **Sıralı Gösterim** | Medyaların tam ekran anonim sıralı oynatımı. Video: kendi süresince (max 15sn), GIF/görsel: 5sn. Otomatik geçiş. |
| **Izgara Oylama** | Thumbnail'ler "1. Oyuncu", "2. Oyuncu" etiketiyle yan yana. Dokunma ile oy seçimi, geri sayım |
| **Tur Sonucu** | Kazanan medya, kazanan rumuz, güncel skor tablosu |
| **Oyun Sonu** | Final skor tablosu, kazanan vurgusu, "Yeni Oyun" / "Çıkış" |

---

## 4. Teknik Gereksinimler

### 4.1 Gerçek Zamanlı İletişim

- **WebSocket** (Socket.IO veya Native WebSocket) ile oda durumu, oyuncu listesi, medya gönderme olayları, oylama sonuçları gerçek zamanlı iletilir.
- Sunucu tarafı: Hafif bir Node.js / Go / Python WebSocket sunucusu.

### 4.2 Medya Transferi (Depolama Yok)

- **Seçenek A (Önerilen): WebRTC P2P.** Medya doğrudan oyuncular arasında aktarılır. Sunucu sadece sinyalizasyon yapar (bağlantı kurma). Depolama maliyeti sıfır.
- **Seçenek B: Geçici Sunucu Bellek.** Medya sunucuya yüklenir, RAM'de tutulur, oyun bitince silinir. Daha basit ama sunucu RAM maliyeti var.
- **Seçenek C: Base64 / Blob.** Küçük medyalar için uygun. Video için pratik değil.

### 4.3 Medya Kısıtlamaları

- Video: max 10 saniye, max 10MB. Dahili kırpıcı ile oyuncu 3-10 sn arası kesit seçer.
- GIF: max 5MB
- Fotoğraf: max 5MB, otomatik sıkıştırma
- Format: MP4, GIF, JPEG, PNG

### 4.4 Oda Yönetimi

- 4 haneli rastgele kod (0000-9999), çakışma kontrolü
- Min 2, max 8 oyuncu
- Ev sahibi ayrılırsa oda kapanır
- 5 dakika boşta kalan oda otomatik silinir

---

## 5. Dahili Meme Kütüphanesi (150+ Medya)

Uygulama ile birlikte gelen, internete ihtiyaç duymayan hazır medya havuzu. 3 tür içerik:

| Tür | Açıklama | Adet |
|-----|----------|------|
| Statik Meme | Klasik caps, reaksiyon yüzleri, komik hayvan | 60+ |
| GIF | Popüler komik hareketli GIF'ler | 50+ |
| Kısa Video Klip | 3-5 sn, Türk dizi/film/viral kesitleri (Gibi, Leyla ile Mecnun, Avrupa Yakası vb.) | 40+ |

**Kategoriler:** Tepki, Komik, Üzgün, Ezici, Günlük

**Teknik:** Medyalar uygulama paketine gömülü (assets). Toplam boyut hedefi: 30-50MB.

**Medya seçim mantığı:** Oyuncu medya seçme ekranında kategorileri görür, kategoriye tıklayınca o kategorideki medyalar listelenir. Alternatif olarak "Galeri" sekmesine geçip kendi medyasını seçebilir.

---

## 6. Durum Havuzu (MVP için 20-30 Türkçe Durum)

Örnekler:
- "Sınavdan 1 alınca ben"
- "Maaşın yattığı an"
- "Sevgilinden ayrılınca ilk tepkin"
- "Pazartesi sabahı işe giderken"
- "Diyet yaparken tatlı görmek"
- "Annem odamı topladığında"
- "5 dakika geç kaldım diye patronun suratı"
- "Cuma akşamı mesai bitimi"
- "Derste hocanın sorduğu soruyu bilmeyince"
- "WhatsApp'ta görüldü atıp cevap vermeyince"
- "Tatile giderken valiz hazırlama"
- "Zam isterken"
- "İlk buluşmada hesap gelince"

---

## 7. Başarı Metrikleri ve Takip

| Metrik | MVP Eşiği |
|--------|----------|
| Test kullanıcısı (davet edilen) | 50-100 |
| Aktif kullanıcı (en az 1 oyun) | 30+ |
| Oyun başına ortalama oyuncu | 3+ |
| Oturum tamamlama oranı | %70 |
| Kullanıcı başına ortalama oyun | 2+ |
| Crash-free rate | %95+ |

---

## 8. Zaman Çizelgesi (Tahmini)

| Aşama | Süre |
|--------|------|
| WebSocket sunucu + oda sistemi | 1 hafta |
| Dahili kütüphane hazırlığı (medya toplama + kategorizasyon) | 1 hafta |
| Medya transferi (P2P veya geçici bellek) | 1-2 hafta |
| UI/Arayüz (tüm ekranlar) | 1-2 hafta |
| Durum havuzu + oyun akış mantığı | 1 hafta |
| Test + hata düzeltme | 1 hafta |
| **Toplam** | **6-8 hafta** |

---

## 9. v2'ye Ertelenenler

- Rastgele eşleşme (matchmaking)
- Kullanıcı hesabı ve profil
- Reklam ve abonelik
- İngilizce / global yerelleştirme
- Oyun içi sohbet
- İçerik raporlama
- Liderlik tablosu
