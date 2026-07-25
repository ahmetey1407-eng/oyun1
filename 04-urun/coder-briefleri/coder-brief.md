# Coder Brief: Online Meme Parti Oyunu (Türkiye Pilot MVP)

- **Tarih:** 2026-07-25
- **Platform:** iOS + Android
- **Dil:** Türkçe
- **Detaylı dökümanlar:** `04-urun/prd/prd.md`, `04-urun/fikir-ozetleri/mvp.md`

---

## 1. Ne Yapıyoruz?

Arkadaş grubunun oda koduyla toplanıp, komik durumlara dahili kütüphaneden veya telefon galerisinden video/GIF/fotoğraf seçerek cevap verdiği, anonim oylamayla en komik olanın seçildiği mobil parti oyunu.

**Kritik:** Medyalar kalıcı olarak depolanmaz. Oyun oturumu bitince silinir. WebRTC P2P veya geçici bellek kullan.

---

## 2. Temel Bileşenler

### 2.1 Sunucu (WebSocket)
- Oda oluşturma / katılma (4 haneli kod)
- Oyuncu listesi yönetimi
- Tur durumu (durum göster → medya seç → gösterim → oylama → sonuç)
- P2P sinyalizasyonu (WebRTC için)
- Boş odaları 5dk sonra otomatik sil
- **Teknoloji önerisi:** Node.js + Socket.IO veya Go + Gorilla WebSocket

### 2.2 Mobil Uygulama
- **Öneri:** React Native veya Flutter (tek kod tabanı, iki platform)
- Oda oluşturma / katılma UI
- Kütüphane tarayıcısı (kategorili: Tepki, Komik, Üzgün, Ezici, Günlük)
- Galeri erişimi (video, GIF, fotoğraf seçme)
- Medya önizleme + gönderme
- Tam ekran sıralı medya oynatıcı
- Izgara görünüm + oylama UI
- Skor tablosu

### 2.3 Dahili Kütüphane
- 40-60 adet video/GIF/görsel
- 5 kategoriye ayrılmış
- Uygulama paketine gömülü (assets)
- Toplam boyut hedefi: 15-25MB

### 2.4 Medya Transferi
- **Önerilen:** WebRTC P2P (sunucu sadece sinyalizasyon, medya direkt oyuncudan oyuncuya)
- Alternatif: Sunucuya geçici yükle → dağıt → oyun bitince RAM'den sil
- Video limiti: 10sn, 10MB. Dahili kırpıcı (trimmer) ile 3-10sn arası seçim.
- GIF/fotoğraf limiti: 5MB

---

## 3. Oyun Akışı (state machine)

```
LOBBY → ROUND_START → MEDIA_SELECT → REVEAL → VOTING → ROUND_END → (sonraki tur veya) GAME_END
```

- **LOBBY:** Oyuncular katılır, ev sahibi başlatır
- **ROUND_START:** Rastgele hazır durum gösterilir. Host "Onayla" (hazır) veya "Kendin Yaz" (özel) seçer. (10sn)
- **MEDIA_SELECT:** 30sn süre, herkes kütüphane/galeriden medya seçer. Süre dolan pas geçer.
- **REVEAL:** Medyalar her tur rastgele shuffle edilir, "1. Oyuncu", "2. Oyuncu" etiketiyle sırayla gösterilir. Sıralama her tur değişir → anonimlik korunur. Videolar kendi süresince (max 15sn), GIF ve görseller 5sn.
- **VOTING:** Izgara görünüm, host'un belirlediği sürede oylama (varsayılan 15sn), kendi medyana oy veremezsin
- **ROUND_END:** En çok oy alan kazanır. Beraberlikte eşit puan. Skor güncellenir.
- **GAME_END:** 5 tur sonunda final skor tablosu

---

## 4. Ekran Listesi

1. **Ana Ekran:** "Oyun Başlat" / "Oyuna Katıl"
2. **Oda Ayarları:** Tur sayısı + oylama süresi seçimi (sadece host)
3. **Lobi:** Oyuncu listesi + oda kodu + ayarlar özeti + "Başlat"
4. **Durum Ekranı:** Durum metni + host için "Onayla" / "Kendin Yaz"
5. **Medya Seçme:** Kütüphane sekmesi (tüm medyalar açık, kategorili) + Galeri sekmesi + "Gönder"
6. **Sıralı Gösterim:** Tam ekran medya oynatıcı, otomatik geçiş
7. **Izgara Oylama:** Küçük kutucuklar + dokunma seçimi
8. **Tur Sonucu:** Kazanan medya + skor tablosu
9. **Oyun Sonu:** Final skor + "Yeni Oyun" / "Çıkış"

---

## 5. Veri Modelleri

```
Room {
  id: string
  code: string (4 digit)
  hostId: string
  players: Player[]
  state: LOBBY | ROUND_START | MEDIA_SELECT | REVEAL | VOTING | ROUND_END | GAME_END
  currentRound: number
  totalRounds: number (3 | 5 | 7 | 10, host seçer)
  voteDuration: number (10 | 15 | 20 | 30 sn, host seçer)
  situation: string
}

Player {
  id: string
  nickname: string
  score: number
  currentMedia: Media | null
  votedFor: string | null
}

Media {
  playerId: string (oylama sırasında gizli, sadece sunucu bilir)
  type: VIDEO | GIF | IMAGE
  source: LIBRARY | GALLERY
  data: blob/base64 (geçici)
}
```

---

## 6. MVP Kapsamı Dışı (BUNLARI YAPMA)

- Kullanıcı kaydı / giriş / profil
- Rastgele eşleşme
- Sohbet
- Reklam / ödeme sistemi
- İngilizce desteği
- Kalıcı medya depolama
- Liderlik tablosu / rozet
- İçerik moderasyonu

---

## 7. Süre Tahmini

| İş | Süre |
|----|------|
| WebSocket sunucu + oda sistemi | 1 hafta |
| Kütüphane hazırlığı (medya toplama) | 1 hafta |
| Medya transferi (P2P / geçici) | 1-2 hafta |
| UI (tüm ekranlar) | 1-2 hafta |
| Oyun akış mantığı + durum havuzu | 1 hafta |
| Test + hata düzeltme | 1 hafta |
| **Toplam** | **6-8 hafta** |

---

## 8. Test Dağıtımı

- **iOS:** TestFlight (davetli kullanıcılar)
- **Android:** Google Play Internal Testing (davetli kullanıcılar)
- Herkese açık yayınlanmayacak, kapalı beta.
