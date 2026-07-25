# Fikir Doğrulama: Online Meme Parti Oyunu

- **Tarih:** 2026-07-25
- **Girdiler:** `02-arastirma/fikir-degerlendirme/pazar-rakip-kanitlari.md`

---

## Sert Değerlendirme Özeti

- **En güçlü kanıt:** Video + galeri yükleme + dahili kütüphane kombinasyonunu yapan hiçbir rakip yok. Türkçe meme oyunu pazarı neredeyse boş (1 rakip).
- **En zayıf nokta:** Pazar kalabalık (15+ rakip), video depolama maliyeti yüksek, reklam+abonelik gelir modelinin tutacağına dair kanıt yok.
- **Ölümcül risk var mı:** Doğrudan ölümcül risk yok, ancak yüksek rekabet ve teknik maliyetler dikkatli ilerlemeyi gerektiriyor.
- **Ajanın net görüşü:** Fikir farklılaşmaya sahip ve denenmeye değer, ancak MVP kapsamı daraltılmalı ve önce Türkiye'de doğrulanmalı.

---

## Değerlendirme Kriterleri

| Kriter | Puan (1-10) | Kanıt | Yorum |
|--------|-------------|-------|-------|
| Problem acısı | 6 | Uzaktan eğlenme ihtiyacı gerçek, parti oyunları kategorisi büyüyor | "Acı" değil "eğlence" kategorisi. Zorunlu ihtiyaç değil, ama talep var. |
| Hedef kitle netliği | 8 | 15-35 yaş, meme kültürüne aşina, akıllı telefon kullanıcısı, TR+global | Kitle net. Ulaşılabilir. |
| Pazar/talep sinyali | 7 | 15+ rakip aktif, sürekli yeni uygulama çıkıyor, MEMIX.lol gibi oyunların kullanıcısı var | Talep var ama rekabet de yoğun. |
| Rekabetçi farklılaşma | 7 | Video desteği + galeri yükleme + kütüphane kombinasyonu benzersiz | Gerçek fark var. Ama rakipler neden video eklememiş? Muhtemelen maliyet/karmaşıklık. |
| Gelir potansiyeli | 6 | Rakipler $3.99/hafta - $24.99/yıl abonelik + reklam modeli kullanıyor | Mobil oyunda kullanıcı başı gelir düşük. Reklam+abonelik çalışabilir ama büyük kullanıcı tabanı gerek. |
| MVP yapılabilirliği | 7 | Yazılımcı mevcut. Mobil uygulama + real-time + medya depolama orta-zor seviye. | Video depolama (Cloudflare Stream / AWS S3) ek maliyet ve karmaşıklık getirir. |
| Doğrulama yolu | 5 | B2C mobil uygulama. Uygulama çıkmadan test etmek zor. 50-100 test kullanıcısına ulaşmak zaman alır. | En büyük risk: kimse indirmeden ürünü doğrulayamazsın. |
| Maliyet/risk seviyesi | 5 | Geliştirme tahmini: 300K-800K TL (tam özellikli). Medya depolama: aylık $100-$1000+. | Bütçe (1000 TL/hafta) geliştirme için yetersiz, yatırım veya gelir paylaşımı gerekebilir. |
| Zamanlama | 7 | Kategori büyüyor, trend canlı. Ama her ay yeni rakip çıkıyor, pencere daralıyor. | Şimdi başlamak için iyi zaman, ama hızlı hareket edilmeli. |
| **Toplam** | **58/100** | | |

---

## Karar

- **Öneri:** Revizyonla Denenmeye Değer
- **Gerekçe:** Video farklılaşması gerçek, Türkçe pazar boşluğu var. Ancak tam özellikli çıkış (Yaklaşım 2) şu an için fazla riskli. Pazar kalabalık, doğrulama yolu zayıf, bütçe kısıtlı.
- **İlerlemek için zorunlu revizyonlar:**
  1. **MVP'yi daralt:** Sadece arkadaş odası + dahili kütüphane (video dahil) ile başla. Rastgele eşleşme ve galeri yükleme v2'ye kalsın.
  2. **Önce Türkiye'de doğrula:** 50-100 test kullanıcısıyla başla, global çıkışı sonraya bırak.
  3. **Video depolama maliyetini netleştir:** Cloudflare Stream, Mux veya Bunny.net gibi seçenekleri fiyatlandır.
  4. **Geliştiriciyle maliyet takvimi çıkar:** Tam özellikli değil, daraltılmış MVP için süre ve maliyet al.
- **Vazgeçme sebebi:** Şu an için yok.

---

## Doğrulama Birimi (B2C / Self-Service)

- Önerilen test: 50-100 kullanıcı (arkadaş grubu + üniversite öğrencileri)
- Test süresi: 2-4 hafta
- Başarı ölçütü: Kullanıcıların %40'ı 2'den fazla oyun oynarsa talep var demektir
- Dağıtım: WhatsApp grupları, üniversite toplulukları, Instagram/TikTok
