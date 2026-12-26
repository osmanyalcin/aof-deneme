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
- 🔁 Zayıf sorular havuzu (`store.wk`, qid → `{c ders, s seri, n yanlış sayısı, w son yanlış günü, d son doğru günü}`): yanlış/görülen soru girer, farklı günlerde 2 kez doğru yapılınca çıkar; o gün yanlış yapılan soru o gün tekrar sorulmaz. Ana sayfa kartı + kaynak seçeneği.
- 📝 Sınav modu (`S.ex`, `S.left` saniye): soru başına 90 sn, cevaplar sonda, kaydet-çık sayacı durdurur, süre bitince otomatik biter.
- Ana sayfa arama, 📅 Çalışma Planı (localStorage `aofPlan`): ▶ ile görevin testi açılır (`S.pk`), en az 5 soru cevaplanınca görev otomatik tamamlanır. Veri Yapıları Görsel Anlatım bölümü kaldırıldı (Aralık 2026).
- İlerleme yalnızca tarayıcıda, localStorage `aof` içinde. Cihazlar arası eşitleme/yedek bölümü kaldırıldı (Aralık 2026).
- Açık ve koyu tema (CSS değişkenleri, `prefers-color-scheme`). Ders rengi `META`da iki değerdir (açık tema, koyu tema); `theme()` bunları `--cl`/`--cd` olarak verir. Yazı/çerçeve `--ac`, beyaz yazılı düğme zemini `--b1`/`--b2`.
- Soru görseline dokununca büyür (`#zoom`). `[Ü5]` öneki ekranda gizlenir, ünite etikette yazar.

## Kurallar
- Cevaplar resmi anahtarla eşleşmeli. Cevabı değiştirmeden önce kullanıcıya sor; bilinen anahtar tuhaflıkları tüyoda açıkça yazıyor (ör. HTML = "Zengin Metin İşaretleme Dili" şıkkı, baloncuk 1000 eleman → 100.000).
- Cevabı ele veren görsel ekleme (kaynak sayfa görüntüsünde "Doğru cevap" yazıyorsa kırp veya ekleme).
- Değişiklikten sonra tarayıcıda test et (Playwright): konsol hatası olmamalı, telefon (390×844) ve masaüstü görünümüne bak.
- Commit/push yalnızca kullanıcı istediğinde.

## Geçmiş
Claude sohbeti içinde geliştirildi (Aralık 2026). Aynı sayfanın bir kopyası Claude artifact olarak da var; GitHub sürümü esas alınır.
