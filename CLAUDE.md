# AÖF Deneme Simülasyonu — proje notu

Osman Yalçın'ın Anadolu Üniversitesi AÖF Bilgisayar Programcılığı (4. dönem) sınav hazırlık sitesi.
Yayın: https://osmanyalcin.github.io/aof-deneme/ (GitHub Pages, `main` dalı, kök klasör).
Kullanıcıyla her zaman **Türkçe** konuş.

## Yapı
- `index.html` — tek dosya uygulama (HTML + CSS + JS bir arada, dış bağımlılık yok). Dosyayı bölme.
- `img/*.png` — soru görselleri (sıkıştırılmış, 64 renk, en fazla 900 px genişlik). Sadece soru gösterilince yüklenir.
- Dersler: `p2` Programlama II, `vy` Veri Yapıları, `wa` Web Arayüz Programlama, `ma` Mobil Uygulama Geliştirme.

## Veri biçimi
`index.html` içinde tek satır: `const COURSES=[...];`
- Ders: `{id, name, note, qs, ek, al, bz}`
  - `qs` çıkmış sorular · `ek` ekampüs denemeleri · `al` alıştırmalar (Ünite 5–8, soru kökü `[Ü5]`..`[Ü8]` ile başlar) · `bz` boş (kaldırıldı)
- Soru: `[kök, kod|null, doğru_cevap, [4 yanlış şık], tüyo, görsel|null]`
  - Şıklar çalışma anında karıştırılır → tüyolarda "A şıkkı" gibi harf referansı YAZMA.
  - Tüyo biçimi: `Neden doğru açıklaması\n🧠 Kısa ezber cümlesi` (arayüz "💡 Neden doğru?" ve mor "🧠 Akılda kalsın" kutusu olarak gösterir).
- Düzenlerken JSON'u Python ile oku/yaz: `re.search(r'const COURSES=(\[.*?\]);\n', t, re.S)` → `json.loads` → değiştir → `json.dumps(C, ensure_ascii=False)`.

## Özellikler
- Test motoru: önceki/sonraki soru, soru listesi (renk açıklamalı), "👁 Cevabı göster" (doğru sayılmaz), kaydet ve çık, "Kaldığın yerden devam et", sonuçta yanlışlar listesi + tekrar.
- Ana sayfa arama, 📅 Çalışma Planı (localStorage `aofPlan`), 🎬 Veri Yapıları Görsel Anlatım (Ü5–8, 10 adım adım animasyon: arama/sıralama, bağlantılı liste, ikili arama ağacı + gezinmeler, graf + BFS/DFS).
- İlerleme localStorage `aof` (+ `aofT` zaman damgası). Cihazlar arası eşitleme: isteğe bağlı Google Apps Script (ayar `aofSync`, kod ana sayfadaki "Eşitleme" bölümünde) veya dışa/içe aktarma kodu.
- Açık ve koyu tema (CSS değişkenleri, `prefers-color-scheme`).

## Kurallar
- Cevaplar resmi anahtarla eşleşmeli. Cevabı değiştirmeden önce kullanıcıya sor; bilinen anahtar tuhaflıkları tüyoda açıkça yazıyor (ör. HTML = "Zengin Metin İşaretleme Dili" şıkkı, baloncuk 1000 eleman → 100.000).
- Cevabı ele veren görsel ekleme (kaynak sayfa görüntüsünde "Doğru cevap" yazıyorsa kırp veya ekleme).
- Değişiklikten sonra tarayıcıda test et (Playwright): konsol hatası olmamalı, telefon (390×844) ve masaüstü görünümüne bak.
- Commit/push yalnızca kullanıcı istediğinde.

## Geçmiş
Claude sohbeti içinde geliştirildi (Aralık 2026). Aynı sayfanın bir kopyası Claude artifact olarak da var; GitHub sürümü esas alınır.
