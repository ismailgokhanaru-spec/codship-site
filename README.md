# cod-ship.com — tanıtım sayfası

Otuz altı sayfa, derleme yok, dış kaynak yok (CDN font/JS yok):

| Adres | Dosya | Dil | Nasıl yazılır |
|---|---|---|---|
| `cod-ship.com/` | `index.html` | **İngilizce** (ana dil) | elle — tek kaynak bu |
| `cod-ship.com/tr/` | `tr/index.html` | Türkçe | **üretilir**: `node scripts/site-dil-sayfa.mjs` (ya da eski `site-tr-sayfa.mjs`) |
| `cod-ship.com/es/` | `es/index.html` | İspanyolca (İspanya + Kolombiya, nötr, "tú") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/fr/` | `fr/index.html` | Fransızca (Fransa + Fas + Cezayir + Batı Afrika, satıcıya "vous") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/it/` | `it/index.html` | İtalyanca (İtalya, satıcıya "tu") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/de/` | `de/index.html` | Almanca (Almanya + Avusturya + İsviçre, satıcıya "du") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/pl/` | `pl/index.html` | Lehçe (Polonya, satıcıya "ty") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/pt-br/` | `pt-br/index.html` | Brezilya Portekizcesi (satıcıya "você") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/pt-pt/` | `pt-pt/index.html` | Avrupa Portekizcesi (Portekiz, satıcıya resmî üçüncü şahıs "o seu") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/nl/` | `nl/index.html` | Felemenkçe (Hollanda + Flaman Belçika, satıcıya "je") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/cs/` | `cs/index.html` | Çekçe (Çekya, satıcıya "ty") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/vi/` | `vi/index.html` | Vietnamca (Vietnam, satıcıya "bạn") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/th/` | `th/index.html` | Tayca (Tayland, satıcıya "คุณ") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/ja/` | `ja/index.html` | Japonca (Japonya, です/ます, "あなた" yok) | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/ko/` | `ko/index.html` | Korece (Güney Kore, 합니다/하세요, "당신" yok) | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/ar/` | `ar/index.html` | Arapça, **sağdan sola** (Modern Standart; Mısır, Fas, Cezayir, Körfez; satıcıya "أنت") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/ro/` | `ro/index.html` | Romence (Romanya + Moldova, satıcıya "tu") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/el/` | `el/index.html` | Yunanca (Yunanistan + Kıbrıs, satıcıya kibar çoğul "σας") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/bg/` | `bg/index.html` | Bulgarca (Bulgaristan, satıcıya kibar çoğul "вие") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/ur/` | `ur/index.html` | Urduca, **sağdan sola** (Pakistan, satıcıya kibar "آپ") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/hi/` | `hi/index.html` | Hintçe, Devanagari (Hindistan, satıcıya kibar "आप") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/id/` | `id/index.html` | Endonezce (Endonezya, satıcıya "Anda") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/ms/` | `ms/index.html` | Malayca (Malezya, satıcıya "anda") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/ru/` | `ru/index.html` | Rusça (Rusça konuşan satıcılar; ülke adı geçmez, satıcıya kibar "вы") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/hu/` | `hu/index.html` | Macarca (satıcıya "te") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/hr/` | `hr/index.html` | Hırvatça (satıcıya "vi") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/sk/` | `sk/index.html` | Slovakça (satıcıya "vy") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/sl/` | `sl/index.html` | Slovence (satıcıya "vi") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/lt/` | `lt/index.html` | Litvanca (satıcıya "jūs") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/he/` | `he/index.html` | İbranice (sağdan sola, cinsiyetsiz hitap) | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/da/` | `da/index.html` | Danca (satıcıya "du") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/fi/` | `fi/index.html` | Fince (satıcıya "sinä") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/nb/` | `nb/index.html` | Norveççe Bokmål (satıcıya "du") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/sv/` | `sv/index.html` | İsveççe (satıcıya "du") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/zh-cn/` | `zh-cn/index.html` | Basitleştirilmiş Çince (satıcıya "您") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |
| `cod-ship.com/zh-tw/` | `zh-tw/index.html` | Geleneksel Çince (Tayvan terimleri, satıcıya "您") | **üretilir**: `node scripts/site-dil-sayfa.mjs` |

Görseller `gorsel/` (İngilizce takım), `gorsel/tr/` (Türkçe takım), `gorsel/es/` (İspanyolca takım,
29.11.2026), `gorsel/fr/` (Fransızca takım, 30.11.2026), `gorsel/it/` (İtalyanca takım, 30.11.2026), `gorsel/de/` (Almanca takım,
30.11.2026), `gorsel/pl/` (Lehçe takım, 01.12.2026), `gorsel/pt-br/` ve `gorsel/pt-pt/` (Portekizce takımlar, 01.12.2026)
`gorsel/nl/` (Felemenkçe takım, 01.12.2026), `gorsel/cs/` (Çekçe takım, 01.12.2026), `gorsel/vi/` (Vietnamca takım, 01.12.2026), `gorsel/th/` (Tayca takım, 01.12.2026), `gorsel/ja/` (Japonca takım, 01.12.2026) `gorsel/ko/` (Korece takım, 03.12.2026) `gorsel/ar/` (Arapça takım, 03.12.2026), `gorsel/ro/` (Romence takım, 05.12.2026) `gorsel/el/` (Yunanca takım, 05.12.2026) `gorsel/bg/` (Bulgarca takım, 05.12.2026), `gorsel/ur/` (Urduca takım, 05.12.2026) `gorsel/hi/` (Hintçe takım, 05.12.2026), `gorsel/id/` ve `gorsel/ms/` (Endonezce ve Malayca takımlar, 05.12.2026), `gorsel/ru/` (Rusça takım, 05.12.2026; başka ajan üretiyor — sayfa ID/MS ile aynı dosya adlarına bakar), `gorsel/hu/`, `gorsel/hr/`, `gorsel/sk/`, `gorsel/sl/`, `gorsel/lt/`, `gorsel/he/` (05.12.2026; başka ajan üretiyor — sayfa RU ile aynı dosya adlarına bakar), `gorsel/da/`, `gorsel/fi/`, `gorsel/nb/`, `gorsel/sv/`, `gorsel/zh-cn/`, `gorsel/zh-tw/` (05.12.2026; başka ajan üretiyor — sayfa RU/HU ile aynı dosya adlarına bakar, klasör adı = sayfa yolu) altında. `es/`, `fr/`, `it/`, `de/`, `pl/`, `pt-br/`, `pt-pt/`, `nl/`, `cs/`, `vi/`, `th/`, `ja/`, `ko/`, `ar/`, `ro/`, `el/`, `bg/`, `ur/`, `hi/`, `id/`, `ms/`, `ru/`, `hu/`, `hr/`, `sk/`, `sl/`, `lt/`, `he/`, `da/`, `fi/`, `nb/`, `sv/`, `zh-cn/` ve `zh-tw/` sayfaları ve dil seçicideki karşılıkları
kendi klasörünü, `og:image` o klasördeki `og-kapak.jpg`'yi kullanır.
Üretim: `python3 scripts/tanitim-gorsel.py --site [--dil=es|fr|it|de|pl|pt-br|pt-pt|nl|cs|vi|th|ja|ko]` (s-*.webp ve og-kapak.jpg da bununla; aşağıdaki tablo).
Tasarımın rakip incelemesi: `docs/site-rakip-inceleme.md` (24.11.2026).

## Dil (24.11.2026'dan beri ana dil İngilizce)

Yurt dışı reklamı için ana dil İngilizce: **`index.html`'in HTML metni İngilizce**,
Türkçe karşılıklar dosyanın sonundaki `const TR = { … }` sözlüğünde. Metinler
`data-t="anahtar"` özniteliğiyle eşleşir. Reklam ve arama botları JS çalıştırmadan
HTML'i okuduğu için Türkçe sayfanın da metni HTML'de olmalı; bu yüzden `tr/index.html`
üretilir (Türkçe HTML + `lang="tr"` + İngilizce metin `EN_HAZIR` içinde gömülü).

- **İngilizce metni değiştirirsen TR, ES, FR, IT, DE, PL, PT_BR, PT_PT, NL, CS, VI, TH, JA, KO, AR, RO, EL, BG, UR, HI, ID, MS, RU, HU, HR, SK, SL, LT, HE, DA, FI, NB, SV, ZH_CN ve ZH_TW sözlüklerini de değiştir**, sonra
  `node scripts/site-dil-sayfa.mjs` çalıştır (tr + es + fr + it + de + pl + pt-br + pt-pt + nl + cs + vi + th + ja + ko + ar + ro + el + bg + ur + hi + id + ms + ru + hu + hr + sk + sl + lt + he + da + fi + nb + sv + zh-cn + zh-tw; tek dil: `… site-dil-sayfa.mjs de`).
  `tr/`, `es/`, `fr/`, `it/`, `de/`, `pl/`, `pt-br/`, `pt-pt/`, `nl/`, `cs/`, `vi/`, `th/`, `ja/`, `ko/`, `ar/`, `ro/`, `el/`, `bg/`, `ur/`, `hi/`, `id/`, `ms/`, `ru/`, `hu/`, `hr/`, `sk/`, `sl/`, `lt/`, `he/`, `da/`, `fi/`, `nb/`, `sv/`, `zh-cn/` ve `zh-tw/index.html`'i elle düzenleme. Dil sözlükleri her sayfaya
  gömülü olduğu için bir sözlüğü değiştirince **bütün** dil sayfaları yeniden üretilir (tek dili üretmek `--kontrol`'ü bozar). Güncellik denetimi:
  `node scripts/site-dil-sayfa.mjs --kontrol` (güncel olmayan varsa 1 ile çıkar).
- İspanyolca sözlük `const ES = { … }`, `SERIT_EN` satırının **altında** (TR sözlüğü
  `const TR … const SERIT_EN` arasında kalsın; üretici ve aşağıdaki denetim buna bakıyor).
  Terim: ana terim "pago contra entrega"; SSS'de bir kez Kolombiya için "contraentrega",
  İspanya için "contra reembolso" geçer. Demo telefonundaki yazılar gerçek bloğun
  `extensions/cod-form/locales/es.json` metinleri. Demo tutarları İngilizceyle aynı rakamlar,
  avro ve virgülle (69,99 €); plan fiyatları İngilizcedeki gibi `$` (Shopify USD faturalar).
- Fransızca sözlük `const FR = { … }`, ES sözlüğünün **altında** (30.11.2026). Terim kaynağı
  `docs/app-store-fr.md` + `app/lib/i18n/fr.ts`: "paiement à la livraison" (kısa yerde COD), checkout →
  "page de paiement", thank-you → "page de remerciement", bundle → "lot", plan → "forfait"; Free/Growth/Pro
  ve upsell/downsell/order bump çevrilmez. Demo telefonu gerçek bloğun `extensions/cod-form/locales/fr.json` ve
  `extensions/cod-thankyou/locales/fr.json` metinleri (müşteriye "caisse": "Passer à la caisse"). Fransız imlası:
  `:` `?` `!` `%` `€` önünde ve « » içinde bölünmez boşluk — sözlükte `\u00a0` diye yazılır (görünmez karakter
  koyma). Demo tutarları 69,99 € (useGrouping yok). Kartlardaki "Économisez" tutarın önünde (CSS `order:-1`, en ile aynı).
  FR için eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const FR = {`.
- İtalyanca sözlük `const IT = { … }`, FR sözlüğünün **altında** (30.11.2026). Satıcıya "tu" (Shopify'ın İtalyanca
  arayüzü ve panel `app/lib/i18n/it.ts` de öyle). Terim kaynağı `app/lib/i18n/it.ts`: "pagamento alla consegna", kısa
  yerde "contrassegno" ("Commissione contrassegno", "ordini in contrassegno"); checkout → "checkout" (Shopify İtalyancası),
  thank-you → "pagina di ringraziamento", bundle → "pacchetto", plan → "piano", uygulama paneli → "pannello di
  amministrazione", Shopify admin → "pannello di controllo di Shopify", Shopify'daki manuel yöntemin adı “Contrassegno (COD)”;
  Free/Growth/Pro ve upsell/downsell/order bump çevrilmez. Demo telefonu gerçek bloğun `extensions/cod-form/locales/it.json`
  ve `extensions/cod-thankyou/locales/it.json` metinleri ("Procedi al checkout", "Scegli il tuo pacchetto", "1 pezzo";
  "2 pz" kısaltması demoda "2 pezzi" yazıldı). Yüzde İngilizce gibi boşluksuz (10%, 25%). Demo tutarları 69,99 €
  (avro önünde bölünmez boşluk, useGrouping yok). Kartlardaki "Risparmi" tutarın önünde (CSS `order:-1`, en/fr ile aynı).
  IT için eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const IT = {`.
- Almanca sözlük `const DE = { … }`, IT sözlüğünün **altında** (30.11.2026). Satıcıya "du" (Shopify'ın Almanca
  arayüzü ve panel `app/lib/i18n/de.ts` de öyle). Terim kaynağı `app/lib/i18n/de.ts`: COD → "Nachnahme" ("Nachnahmegebühr",
  "Nachnahmebestellung", "Nachnahme-Shop"); checkout → "Checkout" / "Shopify-Checkout"; thank-you → "Danke-Seite" (tireli;
  "Dankeseite" değil); bundle → "Paket"; plan → "Tarif" ("Free-Tarif"); uygulama paneli → "Dashboard"; Shopify admin →
  "Shopify-Admin"; theme editor → "Theme-Editor"; teslim oranı → "Zustellquote"; Shopify'daki manuel yöntemin adı
  „Nachnahme (COD)“. Free/Growth/Pro çevrilmez; Upsell/Downsell/Order Bump İngilizce kalır (Almanca ad gibi büyük harfle).
  Demo telefonu gerçek bloğun `extensions/cod-form/locales/de.json` ve `extensions/cod-thankyou/locales/de.json` metinleri
  ("Wähle dein Paket", "1 Stück", "Spare 10 %", "Weiter zur Kasse", "Nein danke, zur Kasse"; blok bu düğmelerde "Kasse"
  diyor, demo bloğun aynısı — sayfanın kendi metni "Checkout"). Yüzde ve avro bölünmez boşlukla (10 %, 25 %, 69,99 €;
  sözlükte `\u00a0`, useGrouping yok). Kartlardaki "Spare" tutarın önünde (CSS `order:-1`, en/fr/it ile aynı).
  Almanca uzun bileşik kelimeler: demo telefonu sabit genişlikte (≈254 px iç), Almanca satırlar sığsın diye ek ürün
  metni kısa ("Pflegeset dazu bestellen" / "Sonderpreis für diese Bestellung"); kapanış başlığında "Nachnahmebestellung"
  320 px'te taşıyordu, "Bestellung per Nachnahme" yazıldı. Metin değiştirirsen 320/375 px'te taşma ölç.
  DE için eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const DE = {`.
- Lehçe sözlük `const PL = { … }`, DE sözlüğünün **altında** (01.12.2026). Satıcıya "ty" (Shopify'ın Lehçe arayüzü ve
  panel `app/lib/i18n/pl.ts` de öyle); iyelik ve kişi zamirleri panel ve blok gibi büyük harfle (Twój, Twojego, Twoim,
  Ciebie, Cię). Terim kaynağı `app/lib/i18n/pl.ts`: cash on delivery → "płatność przy odbiorze"; siparişle
  birlikte "za pobraniem" ("zamówienie za pobraniem", "opłata za pobranie"); checkout → "kasa" ("kasa Shopify", "w kasie");
  thank-you page → "strona podziękowania"; bundle → "pakiet" (müşteri demosunda blok gibi "zestaw": "Wybierz zestaw");
  plan → "plan" ("plan Free"); uygulama paneli → "panel aplikacji" (bölüm etiketi "Panel"); Shopify admin → "panel
  administracyjny Shopify"; theme editor → "edytor motywu"; teslim oranı → "wskaźnik doręczeń"; tahsil edilen → "pobrano" /
  "pobrane kwoty"; Shopify'daki manuel yöntemin adı „Płatność przy odbiorze (COD)”. Free/Growth/Pro çevrilmez;
  upsell/downsell/order bump İngilizce kalır (küçük harfle, "okno upsell"). Lehçe tırnak „…”. Demo telefonu gerçek bloğun
  `extensions/cod-form/locales/pl.json` ve `extensions/cod-thankyou/locales/pl.json` metinleri ("Wybierz zestaw", "1 szt.",
  "Oszczędzasz 10%", "Przejdź do kasy", "Nie, dziękuję, do kasy", "Łączna korzyść w tym zamówieniu: …", hediye çubuğu
  "Dodaj produkty za jeszcze …, a torbę płócienną dostaniesz gratis"). Yüzde İngilizce gibi boşluksuz (10%, 25%). Demo
  tutarları İngilizceyle aynı rakamlar, złoty: 69,99 zł (virgül, zł önünde bölünmez boşluk, useGrouping yok). Kartlardaki
  "Oszczędzasz" tutarın önünde (CSS `order:-1`, en/fr/it/de ile aynı). Çoğul: 22 "języki", 21 "języków", 4 "opinie".
  Demo 320/375 px ve masaüstünde taşmıyor (01.12.2026 ölçüldü; ürün sayfası sahnesinde en sıkı durumda — 2 adet seçili,
  tasarruf satırı açık, hediye çubuğu iki satır — 375 px'te pay 0 px, Almancayla aynı). Metin uzatırsan yeniden ölç.
  PL=EN kalan anahtarlar bilerek: `nav.faq`/`faq.eyebrow` (FAQ Lehçede de kullanılır), `demo.c2` (Order bump),
  `demo.a2` (Upsell), `fact.n4` (25%), `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları).
  PL için eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const PL = {`.
- Portekizce iki ayrı sözlük, PL'nin **altında** (01.12.2026): `const PT_BR = { … }` (Brezilya) ve `const PT_PT = { … }`
  (Portekiz). Dil anahtarı ve klasör küçük harf (`pt-br`, `pt-pt`); `<html lang>`, `hreflang`, App Store `?locale=` BCP 47
  yazımıyla (`pt-BR`, `pt-PT`; sayfada `LANG_KOD`, üreticide `htmlLang`). CSS'te `html[lang="pt-BR"]` / `html[lang="pt-PT"]`.
  **İki Portekizce karıştırılmaz** — terim kaynağı panel `app/lib/i18n/pt-BR.ts` / `pt-PT.ts`, demo telefonu
  `extensions/cod-form/locales/pt-BR.json` / `pt-PT.json` ve `extensions/cod-thankyou/locales/pt-*.json`:

  | | PT-BR | PT-PT |
  |---|---|---|
  | satıcıya hitap | "você" ("seu fluxo", "o painel guia você") | resmî üçüncü şahıs ("o seu fluxo", "pode", "guia-o") |
  | cash on delivery | "pagamento na entrega" (sekme "Taxa na entrega") | "pagamento à cobrança" ("encomenda à cobrança", sekme "Taxa à cobrança") |
  | sipariş | "pedido" | "encomenda" |
  | checkout | "checkout" ("checkout da Shopify"; müşteri düğmesi "Finalizar a compra") | "finalização da compra" (düğme "Finalizar a compra") |
  | bundle / hediye | "kit" ("Escolha seu kit") / "brinde" | "pack" ("Escolha o seu pack") / "brinde" |
  | uygulama paneli / Shopify admin | "painel do app" / "admin da Shopify" | "painel da aplicação" / "painel de administração da Shopify" |
  | teslim oranı / tahsil edilen | "índice de entrega" / "recebido" | "percentagem de entregas" / "cobrado" |
  | kargo / kurye / etiket | "frete" / "entregador" / "tags" | "portes", "envio" / "estafeta" / "etiquetas" |
  | ayarlar / gift card / destek | "Configurações" / "cartão-presente" / "suporte por chat ao vivo" | "Definições" / "cartão de oferta" / "apoio por chat em direto" |
  | geri sayım / adres | "contagem regressiva" / "endereço" | "contagem decrescente" / "morada" |
  | tutar | R$ 69,99 (real önde, bölünmez boşluk) | 69,99 € (avro sonda, bölünmez boşluk) |

  Ortak: plan → "plano" ("plano Free"); Free/Growth/Pro çevrilmez; upsell/downsell/order bump İngilizce; "página de
  agradecimento"; "editor de temas"; yüzde boşluksuz (10%, 25%); tırnak “…”; kartlarda "Economize"/"Poupe" tutarın
  önünde (CSS `order:-1`). Shopify'daki manuel yöntemin adı uydurulmadı: "forma de pagamento manual para pagamento na
  entrega (COD)" / "método de pagamento manual para pagamento à cobrança (COD)" (panel de böyle anlatıyor).
  Demo telefonu 320/375 px ve masaüstünde taşmıyor (01.12.2026 ölçüldü, en sıkı durum: 2 adet seçili, tasarruf satırı
  açık, hediye çubuğu iki satır — 375 px'te iki Portekizcede de pay 0 px, PL/DE ile aynı). Sığması için kısaltılanlar:
  PT-PT tasarruf özeti "Benefício total nesta encomenda: …" (bloktaki "O seu benefício total…" iki satır olup kırpılıyordu),
  alt başlık "Pague à cobrança ao finalizar a compra.", güven satırı "Os dados de entrega são pedidos a seguir.", upsell
  ürünü "Jogo de colheres de bambu"; ikisinde de ek ürün "Leve um kit de cuidados". Metin uzatırsan yeniden ölç.
  PT=EN kalan anahtarlar bilerek: `nav.faq`/`faq.eyebrow` (FAQ Portekizcede de kullanılır; başlık "Perguntas frequentes"),
  `demo.c2` (Order bump), `demo.a2` (Upsell), `demo.ara`/`demo.coToplam` (Subtotal / Total Portekizcede de aynı yazılır),
  `fact.n4` (25%), `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları); yalnız PT-BR'de `demo.a3`
  (Checkout — panel terimi; PT-PT "Finalização").
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const PT_BR = {` / `const PT_PT = {`.
- Felemenkçe sözlük `const NL = { … }`, PT_PT'nin **altında** (01.12.2026; Hollanda + Belçika'nın Flaman bölgesi). Satıcıya
  "je" (Shopify'ın Felemenkçe arayüzü ve panel `app/lib/i18n/nl.ts` de öyle; Felemenkçede "je/jouw" küçük harf). Terim
  kaynağı `app/lib/i18n/nl.ts`: cash on delivery → **"rembours"** ("betalen onder rembours", "remboursbestelling",
  "rembourskosten"; bezorgingde "betalen bij levering", "bezorger"); checkout → **"de checkout"** / "Shopify-checkout"
  (müşteri düğmesi "Afrekenen"); thank-you page → "bedankpagina"; bundle → "bundel" ("bundelkaarten", "Kies je bundel");
  hediye → "cadeau" ("gratis cadeau"); plan → **"abonnement"** ("Free-abonnement"); quantity offer → "staffelaanbieding",
  "staffelkorting"; theme editor → "thema-editor"; teslim oranı → "bezorgpercentage"; tahsil edilen → "geïnd geld";
  Shopify admin → "Shopify-beheer"; uygulama paneli → "de app" (panel kendine böyle diyor; bölüm etiketi "Beheer");
  gift card → "cadeaubon"; "bestellingstags"; "livechat-support"; Pro desteği "ondersteuning met voorrang"; geri sayım
  "afteltimer"; Shopify'daki manuel yöntemin adı ‘Rembours (COD)’. Free/Growth/Pro çevrilmez; upsell/downsell/order bump
  İngilizce ("upsell-venster"). Tırnak ‘…’ (panel gibi). Demo telefonu gerçek bloğun `extensions/cod-form/locales/nl.json` ve
  `extensions/cod-thankyou/locales/nl.json` metinleri ("Kies je bundel", "1 stuk" / "2 st.", "Bespaar 10%", "Afrekenen",
  "Nee bedankt, naar de checkout", tasarruf özeti "Je totale voordeel op deze bestelling: …", "Bevestigen via WhatsApp",
  "Totaal te betalen bij levering"); hediye çubuğu bloktaki `gift_bar`/`gift_won` kalıbının doğal cümlesi ("Voeg nog … toe
  en ontvang gratis een katoenen tas" / "Je hebt een katoenen tas als gratis cadeau verdiend"). Yüzde boşluksuz (10%, 25%).
  Demo tutarları İngilizceyle aynı rakamlar, avro **önde**, virgül ve bölünmez boşluk: € 69,99 (useGrouping yok); plan
  fiyatları öbür diller gibi `$7.50`. Kartlardaki "Bespaar" tutarın önünde (CSS `order:-1`). Çoğul: "22 talen", "4 reviews".
  Demo telefonu 320/375 px ve masaüstünde taşmıyor (01.12.2026 ölçüldü; en sıkı durum — 2 adet seçili, tasarruf satırı açık,
  hediye çubuğu iki satır — 375 px ve 1280 px'te ürün sahnesinde pay 0,4 px, 320 px'te 4,6 px; PL/PT-PT ile aynı; hiçbir metin
  kutusu kırpılmıyor, kısaltma gerekmedi). Metin uzatırsan yeniden ölç.
  NL=EN kalan anahtarlar bilerek: `nav.faq`/`faq.eyebrow` (FAQ Felemenkçede de kullanılır; başlık "Veelgestelde vragen"),
  `nav.reviews`/`rev.eyebrow` ("Reviews" Felemenkçede yerleşik kelime), `demo.c2` (Order bump), `demo.a2` (Upsell),
  `demo.a3` (Checkout — terim kuralı "de checkout"), `demo.coIletisim`/`foot.contact` (Contact Felemenkçede de aynı),
  `foot.product` (Product aynı), `fact.n4` (25%), `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const NL = {`.
- Çekçe sözlük `const CS = { … }`, NL'nin **altında** (01.12.2026; Çekya). Satıcıya "ty" (Shopify'ın Çekçe yönetici arayüzü
  gibi; "Nainstaluj", "Nastav", "tvůj obchod"); müşteri demosu gerçek blok gibi "vy" ("Vyberte si balíček"). Terim kaynağı
  `docs/app-store-cs.md` + `app/lib/i18n/cs.ts`: cash on delivery → **"dobírka"** / "platba na dobírku" ("objednávka na dobírku",
  "poplatek za dobírku"; "Platíte při doručení"); checkout → **"pokladna"** ("pokladna Shopify", "v pokladně"); thank-you page →
  **"stránka s poděkováním"**; bundle → "balíček" ("karty balíčků"); hediye → "dárek"; plan → **"tarif"** ("tarif Free");
  quantity offer → "množstevní nabídka" / "množstevní sleva"; theme editor → "editor motivu"; teslim oranı → "míra doručení";
  tahsil edilen → "vybrané peníze" (panel "Vybráno"); Shopify admin → "administrace Shopify"; bölüm etiketi "Přehled"; gift
  card → "dárková karta"; "štítky objednávek"; "živý chat s podporou"; "prioritní podpora"; geri sayım "odpočet"; Shopify'daki
  manuel yöntemin adı „Dobírka (COD)“. Free/Growth/Pro çevrilmez; upsell/downsell/order bump İngilizce ("okno upsellu",
  "upselly"). Tırnak „…“. Demo telefonu gerçek bloğun `extensions/cod-form/locales/cs.json` ve
  `extensions/cod-thankyou/locales/cs.json` metinleri ("Vyberte si balíček", "1 kus" / "2 ks", "Ušetříte 10 %", "Pokračovat do
  pokladny", "Ne, děkuji, do pokladny", "Celkem k úhradě při doručení", "Potvrdit přes WhatsApp"); tasarruf özeti bloktaki
  `paket_summary` ("Vaše celková úspora u této objednávky: …") dar kutu için kısaltıldı: **"Celková úspora: …"** (≈25 karakter);
  hediye çubuğu doğal cümle ("Nakupte ještě za … a získáte bavlněnou tašku zdarma" / "Získali jste bavlněnou tašku zdarma").
  Yüzde Çekçe kuralı ve blok gibi bölünmez boşlukla (10 %, 25 %; sayaç da FR/DE gibi). Demo tutarları İngilizceyle aynı
  rakamlar, koruna sonda, virgül ve bölünmez boşluk: 69,99 Kč (useGrouping yok; Lehçedeki zł ile aynı yaklaşım); plan fiyatları
  öbür diller gibi `$7.50`. Kartlardaki "Ušetříte" tutarın önünde (CSS `order:-1`). Çoğul: "4 recenze", "21/22 jazyků".
  Demo telefonu 320/375/1280 px'te ölçüldü (01.12.2026; en sıkı durum — 2 adet seçili, tasarruf satırı açık, hediye çubuğu
  iki satır — ürün sahnesindeki pay NL ve PL ile aynı, hiçbir metin kutusu kırpılmıyor; upsell, kasa ve teşekkür sahnelerinde
  taşma yok). Üst bar 300–1400 px arası 1 px adımla ölçüldü: taşma, üst üste binme, yatay kaydırma yok. Metin uzatırsan yeniden ölç.
  CS=EN kalan anahtarlar bilerek: `nav.faq`/`faq.eyebrow` (FAQ; başlık "Časté dotazy"), `demo.c2` (Order bump), `demo.a2`
  (Upsell), `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const CS = {`.
- Vietnamca sözlük `const VI = { … }`, CS'nin **altında** (01.12.2026; Vietnam). Satıcıya "bạn" (panel `app/lib/i18n/vi.ts`
  gibi). Terim kaynağı `app/lib/i18n/vi.ts`: cash on delivery → **"thanh toán khi nhận hàng"**, kısa yerde "COD" ("đơn COD",
  "cửa hàng COD"); COD ücreti → **"phí thu hộ"** (blokta "Phí thu hộ (COD)"); checkout → **"trang thanh toán"** ("trang thanh
  toán Shopify"); thank-you page → **"trang cảm ơn"**; bundle → **"combo"** ("thẻ combo"); plan → **"gói dịch vụ"** ("gói
  Free"); quantity offer → "ưu đãi theo số lượng"; add-on → "sản phẩm mua kèm"; theme editor → "trình chỉnh sửa chủ đề";
  teslim oranı → "tỷ lệ giao thành công"; tahsil edilen → "tiền đã thu" (panel "Đã thu"); uygulama paneli → "ứng dụng"
  (bölüm etiketi "Bảng điều khiển"); Shopify admin → "trang quản trị Shopify"; gift card → "thẻ quà tặng"; "thẻ đơn hàng";
  "trò chuyện hỗ trợ trực tiếp"; "hỗ trợ ưu tiên"; geri sayım "đồng hồ đếm ngược"; "sự kiện phía máy chủ"; "phí vượt mức";
  Shopify'daki manuel yöntemin adı panel gibi “Cash on Delivery (COD)”. Free/Growth/Pro çevrilmez; upsell/downsell/order bump/
  mix and match/box builder İngilizce ("cửa sổ upsell"). Tırnak “…”. Demo telefonu gerçek bloğun
  `extensions/cod-form/locales/vi.json` ve `extensions/cod-thankyou/locales/vi.json` metinleri ("Chọn combo của bạn",
  "1 sản phẩm" / "2 sản phẩm", "Tiết kiệm 10%", "Tiếp tục thanh toán", "Có, thêm vào", "Không, cảm ơn, đến trang thanh toán",
  "Phí thu hộ (COD)", "Tổng số tiền thanh toán khi nhận hàng", "Xác nhận qua WhatsApp"); hediye çubuğu bloktaki `gift_bar` /
  `gift_won` kalıbı ("Mua thêm … để nhận miễn phí: túi vải" / "Bạn được tặng miễn phí: túi vải"). Dar telefona sığsın diye
  kısaltılanlar: tasarruf özeti bloktaki `paket_summary` ("Tổng tiết kiệm của bạn cho đơn hàng này: …") iki satır olup ürün
  sahnesini 14 px taşırıyordu → **"Tổng tiết kiệm: …"** (CS gibi); ek ürün alt satırı "Giá đặc biệt cho đơn hàng này" (tek satır).
  Yüzde blok gibi boşluksuz (10%, 25%). Puan Vietnamca ondalık virgülle (5,0).
  **Demo tutarları VND, İngilizce rakamlar değil** (Vietnam'da tutarlar büyük ve ondalıksız): nokta binlik ayırıcı, ₫ sonda ve
  bölünmez boşlukla (350.000 ₫; `Intl.NumberFormat("vi-VN", {maximumFractionDigits: 0})`). Rakamlar İngilizce demonun
  oranlarıyla: 1 adet 350.000; 2 adet 700.000 → 630.000 (%10, tasarruf 70.000); 3 adet 1.050.000 → 861.000 (%18, tasarruf
  189.000); ek ürün 50.000; upsell 75.000 → 60.000 (%20); COD ücreti 25.000; hediye eşiği 650.000 (başta "Mua thêm 300.000 ₫",
  2 adette 20.000 kalır, ek ürünle kazanılır — İngilizcedeki akışın aynısı); toplam 740.000, ödenecek 765.000. Sayfada
  `TUTAR.vi` + `HEDIYE.vi.esik`, üreticide `VI_SAYI`; birini değiştirirsen öbürünü ve sözlükteki `demo.hediye`'yi de değiştir.
  Plan fiyatları öbür diller gibi `$7.50`. Kartlardaki "Tiết kiệm" tutarın önünde (CSS `order:-1`).
  Dil değişince ara toplam yeni para biriminde aynı duruma çevrilir (`araCevir`, 01.12.2026; ₺/₫ rakamları İngilizceden farklı
  olduğu için kökte tarayıcı dili tr/vi iken İngilizce rakam basılıyordu).
  Demo telefonu 320/375/1280 px'te ölçüldü (01.12.2026; en sıkı durum — 2 adet seçili, tasarruf satırı açık, hediye çubuğu —
  ve 3 adet/ek ürünlü durumlar, dört sahnede): hiçbir metin kutusu kırpılmıyor (scrollHeight/scrollWidth ≤ client), ürün sahnesinde
  boş pay 375/1280 px'te 12 px, 320 px'te 17 px; upsell penceresi, kasa ve teşekkür sahnelerinde taşma yok ("Tổng số tiền thanh
  toán khi nhận hàng" teşekkür kutusunda iki satır, sığıyor). Vietnamca aksanlar (ệ, ở, ữ, ơ, ₫) sistem yazı tipinde düzgün,
  degrade başlıkta da kesilmiyor. Üst bar 300–1400 px arası 1 px adımla ölçüldü: taşma, üst üste binme, yatay kaydırma yok.
  Metin uzatırsan yeniden ölç.
  VI=EN kalan anahtarlar bilerek: `demo.c2` (Order bump), `demo.a2` (Upsell), `fact.n4` (25%), `price.p0name` (Free),
  `int.e4t`/`int.e5t`/`int.e6t` (ürün adları).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const VI = {`.
- Tayca sözlük `const TH = { … }`, VI'nın **altında** (01.12.2026; Tayland). Satıcıya "คุณ" (panel `app/lib/i18n/th.ts` gibi).
  Terim kaynağı `app/lib/i18n/th.ts`: cash on delivery → **"เก็บเงินปลายทาง"**, kısa yerde "COD"; COD ücreti →
  **"ค่าธรรมเนียมเก็บเงินปลายทาง"** (dar yerde — sekme — "ค่าธรรมเนียม COD"); checkout → **"หน้าชำระเงิน"** ("หน้าชำระเงินของ
  Shopify"); thank-you page → **"หน้าขอบคุณ"**; bundle → **"แพ็กเกจ"** ("การ์ดแพ็กเกจ"); plan → **"แผน"** ("แผน Free"); hediye →
  "ของแถม"; sepet → "ตะกร้า"; quantity offer → "ข้อเสนอตามจำนวน"; add-on → "สินค้าเสริม"; popup → "ป๊อปอัป" ("ป๊อปอัป Upsell");
  theme editor → "ตัวแก้ไขธีม"; teslim oranı → "อัตราการจัดส่งสำเร็จ"; tahsil edilen → "ยอดเงินที่เก็บได้"; uygulama paneli → "แอป"
  (bölüm etiketi "แดชบอร์ด"); geri sayım "ตัวนับถอยหลัง"; "อีเวนต์ฝั่งเซิร์ฟเวอร์"; "ค่าใช้จ่ายส่วนเกิน"; "แชทสดกับทีมสนับสนุน";
  öncelikli destek "ความช่วยเหลือแบบเร่งด่วน"; gift card "บัตรของขวัญ"; Shopify'daki manuel yöntemin adı panel gibi “Cash on
  Delivery (COD)”. Free/Growth/Pro çevrilmez; upsell/downsell/order bump/mix and match/box builder İngilizce. Tayca cümle sonu
  noktasız, cümleler boşlukla ayrılır, sorular panel gibi soru işaretsiz. Demo telefonu gerçek bloğun
  `extensions/cod-form/locales/th.json` ve `extensions/cod-thankyou/locales/th.json` metinleri ("เลือกแพ็กเกจของคุณ", "1 ชิ้น" /
  "2 ชิ้น", "ประหยัด 10%", "ดำเนินการชำระเงินต่อ", "ใช่ เพิ่มเลย", "ไม่เป็นไร ไปที่หน้าชำระเงิน", "ค่าธรรมเนียมเก็บเงินปลายทาง",
  "ยอดที่ต้องชำระเมื่อรับสินค้า", "ยืนยันทาง WhatsApp"); hediye çubuğu bloktaki `gift_bar` / `gift_won` kalıbı ("ซื้อเพิ่มอีก … รับฟรี
  กระเป๋าผ้า" / "คุณได้รับกระเป๋าผ้าเป็นของแถมฟรีแล้ว"). Tasarruf özeti bloktaki uzun `paket_summary` yerine CS/VI gibi kısa
  **"ยอดประหยัดรวม: …"**. Kartlardaki "ประหยัด" tutarın önünde (CSS `order:-1`). Yüzde boşluksuz (10%), puan noktayla (5.0).
  **Demo tutarları THB, İngilizce rakamlar değil**: ฿ önde ve boşluksuz, ondalıksız, virgül binlik ayırıcı (฿1,350;
  `"฿" + Intl.NumberFormat("th-TH", {maximumFractionDigits: 0})`). Rakamlar İngilizce demonun oranlarıyla: 1 adet 750; 2 adet
  1,500 → 1,350 (%10, tasarruf 150); 3 adet 2,250 → 1,845 (%18, tasarruf 405); ek ürün 99; upsell 150 → 120 (%20); COD ücreti 50;
  hediye eşiği 1,400 (başta "ซื้อเพิ่มอีก ฿650", 2 adette ฿50 kalır, ek ürünle kazanılır — İngilizcedeki akışın aynısı); toplam
  1,569, ödenecek 1,619. Sayfada `TUTAR.th` + `HEDIYE.th.esik`, üreticide `TH_SAYI`; birini değiştirirsen öbürünü ve sözlükteki
  `demo.hediye`'yi de değiştir. Plan fiyatları öbür diller gibi `$7.50`.
  **Tay yazısı** (CSS'te `html[lang="th"]` kuralları, ayrıntı yorumda): yazı tipi yığınına sistemdeki Tay yazı tipleri eklendi
  (Sukhumvit Set / Thonburi, Leelawadee UI, Noto Sans Thai; dış font yok). Başlıklarda satır yüksekliği 1.12 → 1.4 ve harf aralığı 0
  (1.12'de ikinci satırın ton işareti üst satıra biniyordu). Degrade vurgu (`.vurgu`, background-clip:text) Tay ton işaretlerini
  ve ุ ู'yu kesiyordu ("สั่งซื้อ"da ่ ้ görünmüyordu; 3x büyütmeyle görüldü) → `padding-block:.15em`. Sekme/dönem düğmeleri
  geçersiz `font:… inherit` yüzünden Arial'a düşüp farklı bir Tay yazı tipiyle çıkıyordu → th'de `font-family:inherit`. Satır kırma
  tarayıcının Tay sözlüğünde (`word-break: keep-all` yok); bileşik sözcükler arada bölünebiliyor ("ปลาย|ทาง", "ค่า|ธรรมเนียม").
  Demo telefonu 320/375/1280 px'te ölçüldü (01.12.2026; 2 adet seçili + tasarruf satırı + hediye çubuğu, 2 adet + ek ürün, 3 adet +
  ek ürün; upsell penceresi, kasa — kapıda ödeme notu açık —, teşekkür): hiçbir metin kutusu kırpılmıyor (scrollHeight/scrollWidth ≤
  client; geçişler kapatılarak ölçüldü), ürün sahnesinde boş pay 375/1280 px'te 26 px, 320 px'te 31 px. Sayfa genelinde taşma
  taraması VI ile aynı (yalnız bilerek gizli/kayan öğeler). Üst bar 300–1400 px arası 1 px adımla ölçüldü: taşma, binme, yatay
  kaydırma yok; menüdeki "คำถามที่พบบ่อย" 981 px'te de sığıyor. Metin uzatırsan yeniden ölç.
  TH=EN kalan anahtarlar bilerek: `demo.c2` (Order bump), `demo.a2` (Upsell), `fact.n4` (25%), `price.p0name` (Free),
  `int.e4t`/`int.e5t`/`int.e6t` (ürün adları); `faq.eyebrow` "FAQ" (başlık "คำถามที่พบบ่อย" ile aynı olmasın diye).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const TH = {`.
- Japonca sözlük `const JA = { … }`, TH'nin **altında** (01.12.2026; Japonya). です/ます, "あなた" yok (panel `app/lib/i18n/ja.ts`
  gibi; özne çoğu yerde düşer, alıcı "お客様"). Terim kaynağı `app/lib/i18n/ja.ts`: cash on delivery → **"代金引換"**, kısa yerde
  **"代引き"**; COD ücreti → **"代引き手数料"**; checkout → **"チェックアウト"** ("Shopifyのチェックアウト"); thank-you page →
  **"サンキューページ"**; bundle → **"セット"** ("セットカード"); quantity offers → **"セット割"** (panel menüsü; plan özelliğinde
  "数量オファー"); plan → **"プラン"** ("Freeプラン"); hediye → "プレゼント" ("カート金額プレゼント"); upsell/downsell → "アップセル" /
  "ダウンセル"; order bump → "オーダーバンプ"; add-on → "追加商品"; popup → "ポップアップ"; uygulama paneli → "管理画面"; theme
  editor → "テーマエディター"; teslim oranı → "配達率"; tahsil edilen → "回収済み"; geri sayım → "カウントダウン";
  "サーバーサイドのコンバージョンイベント"; "超過料金"; "ライブチャットサポート"; "優先サポート"; gift card → "ギフトカード";
  Shopify'daki manuel yöntemin adı ve yolu panel gibi ［設定］→［決済］ 「代金引換（COD）」. Free/Growth/Pro çevrilmez. Tırnak
  「…」; cümle sonu 。, başlık/etiket sonunda nokta yok, sorular ？. Demo telefonu gerçek bloğun `extensions/cod-form/locales/ja.json`
  ve `extensions/cod-thankyou/locales/ja.json` metinleri ("セットをお選びください", "1点" / "2点", "10%オフ", "¥996お得", "チェックアウトに進む",
  "はい、追加します", "いいえ、チェックアウトへ", "代引き手数料", "お届け時のお支払い合計", "WhatsAppで確認する"; kampanya sayacı
  `paket_timer` "キャンペーン終了まで", upsell sayacı "オファー終了まで"); hediye çubuğu bloktaki `gift_bar` / `gift_won` kalıbı
  ("あと¥4,520のお買い上げでトートバッグを無料プレゼント" / "トートバッグを無料でプレゼントします"). Tasarruf özeti kısa **"お得額合計：…"**
  (CS/VI/TH gibi). Kartlardaki "お得" tutarın **arkasında** (bloktaki `paket_saved` "[amount]お得"; `order:-1` listesine ja eklenmedi).
  **Demo tutarları JPY, İngilizce rakamlar değil**: ¥ önde ve boşluksuz, ondalıksız, virgül binlik ayırıcı (¥4,980;
  `"¥" + Intl.NumberFormat("ja-JP", {maximumFractionDigits: 0})`). Rakamlar İngilizce demonun oranlarıyla: 1 adet 4,980; 2 adet
  9,960 → 8,964 (%10, tasarruf 996); 3 adet 14,940 → 12,251 (%18; 12,250.8 yuvarlandı, tasarruf 2,689); ek ürün 980; upsell
  1,500 → 1,200 (%20); COD ücreti 330; hediye eşiği 9,500 (başta "あと¥4,520", 2 adette ¥536 kalır, ek ürünle kazanılır —
  İngilizcedeki akışın aynısı); toplam 11,144, ödenecek 11,474. Sayfada `TUTAR.ja` + `HEDIYE.ja.esik`, üreticide `JA_SAYI`; birini
  değiştirirsen öbürünü ve sözlükteki `demo.hediye`'yi de değiştir. Plan fiyatları öbür diller gibi `$7.50`.
  **Japonca yazı** (CSS'te `html[lang="ja"]` kuralları, ayrıntı yorumda): yazı tipi yığınına sistemdeki Japonca yazı tipleri eklendi
  (Hiragino Sans / Hiragino Kaku Gothic ProN, Yu Gothic, Meiryo, Noto Sans JP; dış font yok; Latin harf/rakam önce gelen
  -apple-system / Segoe UI ile). Başlıklarda satır yüksekliği 1.12 → 1.35 ve harf aralığı 0. Satır kırma: `line-break: strict`
  (küçük kana, ー ve 。、 satır başına düşmez); başlıklarda `word-break: auto-phrase` (Chrome'da ifade sınırında kırar, öbür
  tarayıcılar yok sayar). `word-break: keep-all` **kullanılmaz** (boşluksuz Japonca cümleyi tek parça sayıp taşırır). "一人ひとり"
  auto-phrase'de "一人|ひとり" bölündüğü için başlıkta "すべての" kullanıldı. Sekme/dönem düğmeleri TH'deki gibi `font-family:inherit`.
  Demo telefonu 320/375/1280 px'te ölçüldü (01.12.2026; 1 adet, 2 adet seçili + tasarruf satırı + hediye çubuğu, 2 adet + ek ürün,
  3 adet + ek ürün; upsell penceresi, kasa — kapıda ödeme notu açık —, teşekkür): hiçbir metin kutusu kırpılmıyor
  (scrollHeight/scrollWidth ≤ client; geçişler kapatılarak ölçüldü). Ürün sahnesinde boş pay en sıkışık durumda (2 adet + tasarruf +
  iki satırlık hediye çubuğu) 375/1280 px'te 13 px, 320 px'te 18 px; öbür durumlarda 26–41 px; upsell penceresinin altında 14–16 px.
  Sayfa genelinde taşma taraması TH ile aynı (yalnız bilerek gizli/kayan öğeler). Üst bar 300–1400 px arası 1 px adımla ölçüldü:
  taşma, binme, yatay kaydırma yok; "無料でインストール" ve "よくある質問" 981 px'te de sığıyor. Metin uzatırsan yeniden ölç.
  JA=EN kalan anahtarlar bilerek: `fact.n4` (25%), `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları);
  `faq.eyebrow` "FAQ" (başlık "よくある質問" ile aynı olmasın diye).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const JA = {`.
- Korece sözlük `const KO = { … }`, JA'nın **altında** (03.12.2026; Güney Kore). 합니다/하세요, "당신" yok (panel `app/lib/i18n/ko.ts`
  gibi; özne çoğu yerde düşer, alıcı "고객"). Terim kaynağı `app/lib/i18n/ko.ts` (03.12'deki terim birliğinden sonraki hâli): cash on
  delivery → **"착불"** / **"착불 결제"** (açıklamada bir kez **"착불(대금 상환)"**: meta description ve SSS 4); COD ücreti → **"착불 수수료"**;
  checkout → **"결제 화면"** ("Shopify 결제 화면"); thank-you page → **"감사 페이지"**; bundle → **"번들"** ("번들 카드", "번들 할인" — panel
  menüsü `nav.paketler`); quantity offers → "수량 오퍼" (plan özelliği); plan → **"요금제"** ("Free 요금제"); hediye → "사은품"; upsell/downsell
  → "업셀" / "다운셀"; order bump → **"오더 범프"**; add-on → "추가 상품"; popup → "팝업"; payment method → "결제 방법"; uygulama paneli →
  "관리 화면"; Shopify admin → "Shopify 관리자"; theme editor → "테마 편집기"; teslim oranı → "배송 완료율"; tahsil edilen → "수금액";
  geri sayım → "카운트다운"; "서버 측 전환 이벤트"; "초과 요금"; "실시간 채팅 지원"; "우선 지원"; gift card → "기프트 카드"; Shopify'daki
  manuel yöntemin adı panel gibi “Cash on Delivery (COD)”, yol 설정 → 결제. Free/Growth/Pro çevrilmez. Tırnak “…”. Demo telefonu gerçek
  bloğun `extensions/cod-form/locales/ko.json` ve `extensions/cod-thankyou/locales/ko.json` metinleri ("번들을 선택하세요", "1개" / "2개",
  "10% 할인", "₩9,800 절약" (paket_saved: tutar önde, `order:-1` listesine ko eklenmedi), "결제 계속하기", "네, 추가합니다", "아니요, 결제 화면으로
  이동", "착불 수수료", "배송 시 결제할 총액", "WhatsApp으로 확인"; kampanya sayacı `paket_timer` "할인 종료까지", upsell sayacı "혜택 종료까지");
  hediye çubuğu bloktaki `gift_bar` / `gift_won` kalıbı ("₩41,000 더 담으면 에코백 무료 증정" / "에코백을 무료로 받으실 수 있습니다"); tasarruf
  özeti bloktaki `paket_summary` kısaltılmadan ("이번 주문의 총 혜택: …", tek satır sığıyor). Yüzde boşluksuz (10%), puan noktayla (5.0).
  **Demo tutarları KRW, İngilizce rakamlar değil**: ₩ önde ve boşluksuz, ondalıksız, virgül binlik ayırıcı (₩49,000;
  `"₩" + Intl.NumberFormat("ko-KR", {maximumFractionDigits: 0})`). Rakamlar İngilizce demonun oranlarıyla: 1 adet 49,000; 2 adet
  98,000 → 88,200 (%10, tasarruf 9,800); 3 adet 147,000 → 120,540 (%18, tasarruf 26,460); ek ürün 7,000; upsell 12,000 → 9,600 (%20);
  COD ücreti 3,000; hediye eşiği 90,000 (başta "₩41,000 더", 2 adette ₩1,800 kalır, ek ürünle kazanılır — İngilizcedeki akışın aynısı);
  toplam 103,200, ödenecek 106,200. Sayfada `TUTAR.ko` + `HEDIYE.ko.esik`, üreticide `KO_SAYI`; birini değiştirirsen öbürünü ve
  sözlükteki `demo.hediye`'yi de değiştir. Plan fiyatları öbür diller gibi `$7.50`.
  **Korece yazı** (CSS'te `html[lang="ko"]` kuralları, ayrıntı yorumda): yazı tipi yığınına sistemdeki Korece yazı tipleri eklendi
  (Apple SD Gothic Neo, Malgun Gothic, Noto Sans KR; dış font yok; Latin harf/rakam önce gelen -apple-system / Segoe UI ile). Satır kırma:
  `word-break: keep-all` (Korece sözcükler boşlukla ayrılır; varsayılanda tarayıcı Hangul'u hece ortasından bölüyordu) + son çare
  `overflow-wrap: break-word`. Başlıklarda satır yüksekliği 1.12 → 1.3 ve harf aralığı 0. Hero vurgusu "더&nbsp;큰&nbsp;주문" bölünmez boşlukla
  (375 px'te "더 | 큰 주문" diye bölünüyordu). Rakam kutularında tek hecenin alt satıra düşmemesi için "상품 페이지 블록 언어", "Free 요금제 월
  주문 수". Sekme/dönem düğmeleri TH/JA gibi `font-family:inherit`.
  Demo telefonu 320/375/1280 px'te ölçüldü (03.12.2026; 1 adet, 2 adet seçili + tasarruf satırı + hediye çubuğu, 2 adet + ek ürün,
  3 adet + ek ürün; upsell penceresi, kasa — kapıda ödeme notu açık —, teşekkür): hiçbir metin kutusu kırpılmıyor
  (scrollHeight/scrollWidth ≤ client; geçişler kapatılarak ölçüldü); hediye çubuğu ve tasarruf satırı her durumda tek satır. Ürün
  sahnesinde boş pay en sıkışık durumda 26–31 px, 1 adette 50–54 px; upsell penceresinin altında 16 px. Sayfa genelinde taşma taraması
  EN/JA ile aynı (yalnız bilerek gizli/kayan öğeler), yatay kaydırma yok. Üst bar 300–1400 px arası 1 px adımla ölçüldü (ko, kök ve ja
  sayfaları, 15 dilli seçiciyle): taşma, binme, yatay kaydırma yok. Metin uzatırsan yeniden ölç.
  KO=EN kalan anahtarlar bilerek: `fact.n4` (25%), `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları);
  `faq.eyebrow` "FAQ" (başlık "자주 묻는 질문" ile aynı olmasın diye).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const KO = {`.
- Arapça sözlük `const AR = { … }`, KO'nun **altında** (03.12.2026; Modern Standart Arapça — Mısır, Fas, Cezayir, Körfez; satıcıya
  "أنت", alıcı "العميل"). Sayfa **sağdan sola**: üretici `<html lang="ar" dir="rtl">` yazar (`DILLER.ar.dir`), kökte dil seçiciyle
  Arapçaya geçilince JS `dir="rtl"` koyar, başka dile geçince `dir`'i kaldırır (`RTL_DILLER`). **Panel Arapça** (05.12.2026: `app/lib/i18n/ar.ts`
  eklendi, panel sağdan sola — `dilYonu`; önceden sayfa "panel Arapça değil" diyordu, düzeltildi): `dash.sub` RO/EL gibi "لوحة التحكم متاحة
  بـ25 لغة، منها العربية", `faq.a8` "لوحة التحكم متاحة بـ25 لغة، والكتلة التي يراها عملاؤك متاحة بـ25 لغة كذلك، والعربية منها في الحالتين، من
  اليمين إلى اليسار. وتظهر نصوص صفحة الشكر بالعربية أيضًا." Müşterinin gördüğü blok ve teşekkür sayfası da Arapça + RTL; "الدفع عند الاستلام" adlı manuel
  yöntem tanınır (`app/lib/cod-fee.ts`, `extensions/cod-limit` HAM_ANAHTARLAR; `faq.a4`). Terimler: cash on delivery → **"الدفع عند
  الاستلام"**; COD ücreti → **"رسوم الدفع عند الاستلام"**; checkout → **"صفحة الدفع"** ("صفحة الدفع في Shopify"); thank-you → **"صفحة الشكر"**;
  bundle → **"باقة"** ("بطاقات الباقات"); hediye → "هدية"; upsell → **"عرض إضافي"**; downsell → **"عرض بديل"**; order bump → **"إضافة إلى
  الطلب"** (kutusu "مربع منتج إضافي"); add-on → "منتج إضافي"; plan → **"الخطة"** ("خطة Free"; Free/Growth/Pro çevrilmez); uygulama paneli →
  "لوحة التحكم"; Shopify admin → "لوحة إدارة Shopify"; blok → "الكتلة" (bloğun ar.json'u gibi); theme editor → "محرّر القالب"; teslim
  oranı → "نسبة التسليم"; tahsil edilen → "المبالغ المحصّلة"; ödenecek tutar → "المبلغ المطلوب" (teşekkür ar.json'u gibi). Shopify menü adları
  İngilizce (Settings → Payments, «Cash on Delivery (COD)»). Tırnak «…», soru işareti ؟, rakamlar Batı rakamı (0-9), yüzde boşluksuz
  (10%). Sayı-isim uyumu: 25 لغة, 60/420 طلبًا, 4 مراجعات. Demo telefonu gerçek bloğun `extensions/cod-form/locales/ar.json` ve
  `extensions/cod-thankyou/locales/ar.json` metinleri ("اختر باقتك", "قطعة واحدة", `label_units` "2 قطع" / "3 قطع", "وفّر 10%",
  `paket_saved` "وفّر [amount]" (kelime önde → `order:-1` listesine ar eklendi), "المتابعة إلى صفحة الدفع", "نعم، أضِفه", "لا شكرًا، تابع إلى
  صفحة الدفع", sayaçlar "ينتهي العرض خلال", `gift_bar` / `gift_won` "أضف ما قيمته … لتحصل على حقيبة قماشية مجانًا" / "حصلت على حقيبة قماشية
  هديةً مجانية", `paket_summary` "إجمالي ما توفّره في هذا الطلب: …", teşekkür "المبلغ المطلوب عند الاستلام", "أكِّد طلبك عبر WhatsApp").
  Bu iki dosya değişirse demo metinlerini yeniden eşitle. Sipariş numarası `<bdi dir="ltr">#1042</bdi>` (yoksa "#" Arapça sözcüğün yanında
  yer değiştiriyor).
  **Demo tutarları EGP (Mısır lirası)**: Batı rakamı, virgül binlik ayırıcı, ondalıksız, "ج.م." sonda ve bölünmez boşlukla (1,490 ج.م.;
  `Intl.NumberFormat("ar-EG-u-nu-latn", {maximumFractionDigits: 0})` + `"\u00a0ج.م."`). Rakamlar İngilizce demonun oranlarıyla: 1 adet
  1,490; 2 adet 2,980 → 2,682 (%10, tasarruf 298); 3 adet 4,470 → 3,665 (%18, tasarruf 805); ek ürün 199; upsell 300 → 240 (%20); COD
  ücreti 50; hediye eşiği 2,750 (başta 1,260 kalır, 2 adette 68, ek ürünle kazanılır); toplam 3,121, ödenecek 3,171. 10,000 hiçbir yerde
  yok (`test-planlar-3.mjs` yasaklıyor). Sayfada `TUTAR.ar` + `HEDIYE.ar.esik`, üreticide `AR_SAYI`; birini değiştirirsen öbürünü ve
  sözlükteki `demo.hediye`'yi de değiştir. Plan fiyatları öbür diller gibi `$9.99`.
  **Arapça yazı** (CSS'te `html[lang="ar"]`): yazı tipi -apple-system / Segoe UI (Latin) + "SF Arabic", "Geeza Pro", "Noto Sans Arabic",
  Tahoma (dış font yok); harf aralığı her yerde 0 (yıldızlar hariç; sıfırdan farklı aralık Arapça harflerin bitişmesini bozar); başlık
  satır yüksekliği 1.4, gövde 1.75; degrade vurguda dikey iç boşluk; sekme/dönem düğmeleri `font-family:inherit`.
  **Sağdan sola kuralları** (CSS'te "sağdan sola" bölümü, hepsi `html[dir="rtl"]` altında — LTR dillerde etkisiz): menü ve dil seçici
  boşluğu, menü alt çizgisi ve ilerleme çubuğu sağdan dolar, düğme parıltısı ters yönde; demo telefonu: sahneler soldan gelir, fiyat sütunu
  sola hizalı, indirim rozetleri solda, kasa alanlarındaki çubuklar sağda; yüzen etiketler telefonun öbür yanında (y2 -2%: -10%'da Arapça
  hero metninin satır sonunu örtüyordu); akan şerit sağa akar (`kay-rtl`, translateX(+50%)); adım çizgisi sağdan çizilir (yalnız >820 px),
  adım numarası rozeti solda; sekme çubuğu sağdan dolar; onay listeleri ve plan listelerinde simge sağda; "Growth" etiketi ve indirim hapı
  boşluğu; vitrindeki ikinci ekran solda (>900 px konum, ≤900 px kenar boşluğu ayrı); yorum tırnağı solda, Türkçe yorum metni LTR kalır;
  plan rozeti sağda; SSS oku solda; altbilgi bağlantıları sola kayar. JS: sekmeler telefonda sağdan sola kaydırılır (RTL `scrollLeft`
  eksi), sağ ok tuşu önceki sekme. Fiyat dönemi kızağı fiziksel `offsetLeft` ile çalıştığı için değişmedi. Onay işareti, saat ve grafik
  simgeleri aynalanmaz.
  Ölçüm (03.12.2026): demo telefonu 320/375/1280 px'te (2 adet seçili + tasarruf satırı + hediye çubuğu; 2 adet + ek ürün; 3 adet; upsell;
  kasa — kapıda ödeme notu açık —; teşekkür) hiçbir metin kırpılmıyor (scrollHeight/scrollWidth ≤ client, ekran dışına taşan metin yok);
  ürün sahnesinde boş pay 34–39 px, kasa 120 px, teşekkür altı 247 px; hediye çubuğu ve tasarruf satırı tek satır. Üst bar 300–1400 px
  arası 1 px adımla (16 dilli seçiciyle): taşma ve yatay kaydırma yok. LTR'de değişiklik yok: kök (en) ve ko sayfaları 320/375/1280 px'te
  HEAD'deki hâliyle öğe öğe aynı konum/boyutta (659 öğe, fark 0). Kökte en → ar → en geçişinde `dir` konup kalkıyor, düzen geri dönüyor.
  AR=EN kalan anahtarlar bilerek: `fact.n4` (25%), `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const AR = {`.
- Romence sözlük `const RO = { … }`, AR'ın **altında** (05.12.2026; Romanya + Moldova; satıcıya "tu", alıcı "clientul"). İmla: virgüllü
  **ș ț** (U+0219/U+021B; sedilli ş ţ değil — sözlükte 0 sedil), ă â î; tırnak „…”; ondalık virgül (puan 5,0); yüzde boşluksuz (10%);
  20 ve üstü sayıdan sonra "de" ("60 de comenzi", "23 de limbi" — sayaç etiketleri `fact.f1`–`f3` bu yüzden "de …" ile başlar).
  Terimler: cash on delivery → **"plata ramburs"** (kısa "ramburs", "comandă ramburs"); COD ücreti → **"taxa de ramburs"**; checkout →
  **"pagina de plată"** (bloğun ro.json'u gibi "**pe** pagina de plată"); thank-you page → **"pagina de mulțumire"**; bundle → "pachet" /
  "carduri de pachet"; hediye → "cadou"; upsell → **"ofertă suplimentară"**; downsell → **"ofertă alternativă"**; order bump → **"adaos la
  comandă"** (kutusu "căsuță cu produs suplimentar"); add-on → "produs suplimentar"; plan → "planul Free" (Free/Growth/Pro çevrilmez);
  uygulama paneli → "panoul de administrare"; theme editor → "editorul de teme"; teslim oranı → "rata de livrare"; tahsil edilen → "bani
  încasați"; geri sayım → "numărătoare inversă"; "evenimente de server"; "taxe pentru depășire"; "asistență prin chat live".
  **Panel Romence** (05.12.2026: `app/lib/i18n/ro.ts` eklendi, Shopify admin de Romence): `dash.sub` KO gibi "… 22 de limbi, inclusiv în
  română", `faq.a8` "… 22 de limbi, iar blocul … în 23, inclusiv româna și araba …". `faq.a4`: Shopify'daki "Cash on Delivery (COD)" ya da "Plata ramburs" / "Plata la livrare" adlı manuel yöntem (tanıma:
  `app/lib/cod-fee.ts` + `extensions/cod-limit`, " ramburs" / " la livrare" / " la primire").
  Demo telefonu gerçek bloğun `extensions/cod-form/locales/ro.json` ve `extensions/cod-thankyou/locales/ro.json` metinleri ("Alege-ți
  pachetul", "1 bucată", `label_units` "2 buc." / "3 buc.", `label_save` "Economisește 10%", `paket_saved` "Economisește [amount]" (kelime
  önde → `order:-1` listesine ro eklendi), "Continuă la plată", "Da, adaugă-l", "Nu, mulțumesc, continuă la plată", sayaçlar "Oferta expiră
  în", `gift_bar` / `gift_won` kalıbı "Mai adaugă … și primești gratuit o sacoșă" / "Primești o sacoșă cadou"; teşekkür "Taxa de ramburs",
  "Total de plată la livrare", "Plătești la livrare", "Confirmă pe WhatsApp"). Bu iki dosya değişirse demo metinlerini yeniden eşitle.
  Sığdırmak için kısaltılanlar (ölçümle): tasarruf özeti `paket_summary` → "Economia ta totală: …" (tam hâli iki satır, ürün sahnesini
  taşırıyordu; CS/VI/TH/JA gibi); hediye "o sacoșă" ("de pânză" ile iki satır); ek ürün "Adaugă un kit de îngrijire" / "Preț special pentru
  această comandă"; upsell ürünü "Linguri din bambus" ve rozeti "-20%" ("20% reducere" rozeti ürün adının üstüne biniyordu); menüde SSS
  "Întrebări" ("Întrebări frecvente" 981–1006 px'te "Instalează gratuit"i iki satıra düşürüyordu).
  **Demo tutarları RON (lei)**: virgül ondalık, "lei" sonda ve bölünmez boşlukla (149,90 lei; `Intl.NumberFormat("ro-RO", {minimumFractionDigits: 2,
  maximumFractionDigits: 2, useGrouping: false})` + `"\u00a0lei"`). Rakamlar İngilizce demonun oranlarıyla: 1 adet 149,90; 2 adet 299,80 → 269,82
  (%10, tasarruf 29,98); 3 adet 449,70 → 368,75 (%18, tasarruf 80,95); ek ürün 19,90; upsell 29,90 → 23,92 (%20); taxa de ramburs 9,90; hediye
  eşiği 280 (başta "130,10 lei", 2 adette 10,18 kalır, ek ürünle kazanılır); toplam 313,64, ödenecek 323,54. "10.000"/"10,000" yok
  (`test-planlar-3.mjs`). Sayfada `TUTAR.ro` + `HEDIYE.ro.esik`, üreticide `RO_SAYI`; birini değiştirirsen öbürünü ve `demo.hediye`'yi de.
  Plan fiyatları öbür diller gibi `$7.50`. Romenceye özel CSS yok (Latin yazı; yalnız `order:-1` listesi).
  Ölçüm (05.12.2026, başsız Chrome): demo telefonu 320/375/1280 px'te (1 adet; 2 adet + tasarruf + hediye; 2 adet + ek ürün; 3 adet + ek
  ürün; upsell; kasa — not açık —; teşekkür) kırpılan metin yok (scrollHeight/scrollWidth ≤ client), rozet metne binmiyor; ürün sahnesinde boş
  pay en sıkışıkta 14–18 px, 1 adette 34–42 px; kasa 83–96 px, teşekkür 172–197 px; upsell penceresinin altında 14–16 px; hediye ve tasarruf
  tek satır. Sayfa genelinde taşma taraması KO ile aynı (yalnız bilerek kayan sekmeler/gizli öğeler), yatay kaydırma yok. Üst bar 300–1400 px
  arası 1 px adımla (ro, kök, ko, de; 17 dilli seçiciyle): taşma, binme, yatay kaydırma yok. Öbür diller değişmedi: kök (en) ve ko sayfaları
  320/375/1280 px'te HEAD'deki hâliyle öğe öğe aynı (648 öğe, fark 0). Tarayıcı dili ro-RO / ro-MD → Romence, en-US → İngilizce.
  **Dil sayıları (05.12.2026, Romence ile):** blok ve teşekkür sayfası **23** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, ro dahil), panel **22** dil (`app/lib/i18n/index.ts`, ro dahil). Bütün dillerde güncellendi: sayaçlar
  (`data-sayac="23"` / `"22"`), `dash.sub`, `int.lang`, `faq.a8`, şeritlerin son öğesi ("23 languages" …) ve dil listesine "Română".
  (O gün Arapça sayfa "panel Arapça değil" diyordu; 05.12.2026'da Arapça panel gelince düzeltildi — aşağıda Bulgarca dil sayıları.)
  Yeni dil eklenince bu yerlerin hepsini birlikte değiştir.
  Upsell penceresi demo (05.12.2026): uzun ürün adı + uzun rozet hâlinde rozet adın üstüne biniyordu → kısa ad + "-20%" rozet:
  fr "Cuillères en bambou" / "-20 %", es "Cucharas de bambú" / "-20 %", it "Cucchiai in bambù", nl "Bamboelepels", pl "Łyżki bambusowe",
  pt-br/pt-pt "Colheres de bambu" / "-20%", cs "Bambusové lžíce" / "-20 %". Hediye çubuğu fr "Ajoutez … pour un sac en toile en cadeau",
  it "Aggiungi … per una borsa di tela in omaggio" ("encore/ancora" + fiil çıkarıldı; iki satırken 2 adet + hediye durumunda ürün sahnesi
  8–10 px taşıyordu). Ölçüm: 17 sayfa × 320/375/1280 × 7 durum, hepsi temiz (kırpılma, rozet binmesi, sahne taşması yok).
  RO=EN kalan anahtarlar bilerek: `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları), `demo.ara` (Subtotal),
  `demo.coIletisim` / `foot.contact` (Contact), `demo.coToplam` (Total), `faq.eyebrow` (FAQ), `fact.n4` (25%).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const RO = {`.
- Yunanca sözlük `const EL = { … }`, RO'nun **altında** (05.12.2026; Yunanistan + Kıbrıs, Modern Yunanca; satıcıya kibar çoğul
  "σας" / "Επιλέξτε", alıcı "ο πελάτης"). İmla: monotonik tonos; soru işareti **";"**, noktalı virgül yerine **"·"** (ano teleia); tırnak
  «…»; ondalık virgül (puan 5,0); yüzde boşluksuz (10%, 25%). Büyük harfli yerlerde tonos yok: sözlükte elle büyük harf yazılmadı;
  CSS `text-transform:uppercase` olan başlıklarda (`.ust-yazi`, plan adı, altbilgi başlığı) Chrome `lang="el"` ile tonosu kendisi
  düşürüyor (ölçüldü: "Πίνακας διαχείρισης" büyük harfte tonossuz "ΠΙΝΑΚΑΣ ΔΙΑΧΕΙΡΙΣΗΣ" genişliğinde, 171 px; tonoslu 175 px olurdu).
  Terimler: cash on delivery → **"αντικαταβολή"** ("πληρώνει με αντικαταβολή", "παραγγελία με αντικαταβολή"); COD ücreti → **"χρέωση
  αντικαταβολής"**; checkout → **"σελίδα ολοκλήρωσης αγοράς"** (kısa "ολοκλήρωση αγοράς"); thank-you → **"σελίδα ευχαριστίας"**; bundle →
  "πακέτο" / "κάρτες πακέτων"; hediye → "δώρο"; upsell → **"πρόσθετη προσφορά"**; downsell → **"εναλλακτική προσφορά"**; order bump →
  **"προσθήκη στην παραγγελία"**; add-on → **"πρόσθετο προϊόν"**; plan → "πρόγραμμα" ("το πρόγραμμα Free"; Free/Growth/Pro çevrilmez);
  uygulama paneli → "πίνακας διαχείρισης"; theme editor → "επεξεργαστής θεμάτων"; app block → "μπλοκ εφαρμογής"; teslim oranı →
  "ποσοστό παραδόσεων"; tahsil edilen → "εισπράξεις"; geri sayım → "αντίστροφη μέτρηση"; "συμβάντα διακομιστή"; "χρεώσεις υπέρβασης";
  "υποστήριξη μέσω ζωντανής συνομιλίας"; "υποστήριξη προτεραιότητας"; gift card → "δωροκάρτα"; manuel yöntem → "μη αυτόματη μέθοδος".
  **Panel Yunanca** (05.12.2026: `app/lib/i18n/el.ts`): `dash.sub` "… σε 23 γλώσσες, μεταξύ των οποίων και τα ελληνικά", `faq.a8`
  "… 23 γλώσσες και το μπλοκ … σε 24, μεταξύ των οποίων τα ελληνικά και τα αραβικά …". `faq.a4`: "Cash on Delivery (COD)" ya da
  «Αντικαταβολή» / «Πληρωμή κατά την παράδοση» adlı manuel yöntem (tanıma: `app/lib/cod-fee.ts` + `extensions/cod-limit` HAM_ANAHTARLAR
  "αντικαταβολ", "την παράδοσ"/"την παραδοσ"; 05.12'de bu tanıma başka ajanın çalışma ağacında, henüz commit'siz).
  Demo telefonu gerçek bloğun `extensions/cod-form/locales/el.json` ve `extensions/cod-thankyou/locales/el.json` metinleri (03:14 hâli):
  "Επιλέξτε το πακέτο σας", "1 τεμάχιο", `label_units` "2 τεμ." / "3 τεμ.", `label_save` "Έκπτωση 10%", `paket_saved` "Κερδίζετε [amount]"
  (kelime önde → `order:-1` listesine el eklendi), "Συνέχεια στην ολοκλήρωση αγοράς", "Η προσφορά λήγει σε", `upsell_headline`
  "Προσθέστε και αυτό, με έκπτωση 20%" ("έκπτωση" ile "20%" arası bölünmez boşluk; yoksa "20%" tek başına alt satıra düşüyordu),
  `upsell_text`, "Ναι, προσθήκη", "Όχι, ευχαριστώ, συνέχεια στην ολοκλήρωση αγοράς", kasada "Αντικαταβολή" + `fee_later`; teşekkür
  "Χρέωση αντικαταβολής", "Ποσό πληρωμής κατά την παραλαβή", "Πληρωμή με αντικαταβολή", `messageTextFee` (tutarsız), "Επιβεβαιώστε την
  παραγγελία σας στο WhatsApp", "Επιβεβαίωση στο WhatsApp". Bu iki dosya değişirse demo metinlerini yeniden eşitle.
  Sığdırmak için kısaltılanlar (ölçümle; ilk hâlinde ürün sahnesi 320–1280 px'te 24–47 px taşıyordu): `subheadline` / `checkout_note` /
  `trust_text`'teki "στην ολοκλήρωση αγοράς" → "στην πληρωμή" ("Η αντικαταβολή είναι διαθέσιμη στην πληρωμή.", "Τα έξοδα αποστολής
  υπολογίζονται στην πληρωμή.", "Τα στοιχεία παράδοσης τα δίνετε στην πληρωμή." — her biri iki satırdı); hediye `gift_bar` "ακόμη"sız ve
  hediye adı kısa: "Προσθέστε 60,01 € και κερδίστε δώρο: τσάντα" / "Κερδίσατε δώρο: τσάντα"; tasarruf `paket_summary` → "Συνολικό όφελος: …"
  (tam hâli iki satır); ek ürün "Προσθέστε σετ περιποίησης"; upsell ürünü "Κουτάλια μπαμπού" (uzun "Κουτάλια από μπαμπού" rozete yapışıyordu) ve rozeti "-20%". Menüde SSS RO gibi kısa: "Ερωτήσεις".
  **Demo tutarları EUR**: İngilizceyle aynı rakamlar (`TUTAR.el = { ...TUTAR.en }`, üreticide `ES_SAYI`), virgül ondalık, € sonda ve
  bölünmez boşlukla (69,99 €; `Intl.NumberFormat("el-GR", {style:"currency", currency:"EUR"})` ile aynı yazım; sayfada
  `{minimumFractionDigits: 2, maximumFractionDigits: 2, useGrouping: false}` + `"\u00a0€"`). Hediye eşiği 130 € (başta "60,01 €").
  "10.000"/"10,000" yok (`test-planlar-3.mjs`). Plan fiyatları öbür diller gibi `$7.50`. Yunancaya özel CSS yok (yalnız `order:-1` listesi).
  Görseller `gorsel/el/` (RO ile aynı dosya adları; başka ajan üretiyor — 05.12 03:20'de klasör henüz yoktu).
  Ölçüm (05.12.2026, başsız Chrome): demo telefonu 320/375/1280 px'te 7 durumda kırpılan metin yok, rozet metne binmiyor; ürün sahnesinde
  boş pay en sıkışıkta 14–18 px (RO ile aynı), 1 adette 34–42 px; kasa 83–96 px, teşekkür 133–153 px; upsell penceresinin altında 14–16 px;
  hediye ve tasarruf tek satır. Sayfa geneli taşma taraması RO ile aynı (yalnız bilerek kayan sekmeler/gizli öğeler), yatay kaydırma yok.
  Üst bar 300–1400 px arası 1 px adımla (el, kök, de, ro; 18 dilli seçiciyle): taşma, binme, yatay kaydırma yok; menü ve düğme metinleri
  tek satır. Tarayıcı dili el / el-GR / el-CY → Yunanca, en-US → İngilizce; kökte en → el → ar → el → ro → en geçişi doğru (lang, dir,
  tutar, görsel klasörü, ?locale=el).
  **Dil sayıları (05.12.2026, Yunanca ile):** blok ve teşekkür sayfası **24** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, el dahil), panel **23** dil (`app/lib/i18n/index.ts` LOCALES, el dahil). Bütün dillerde güncellendi:
  sayaçlar (`data-sayac="24"` / `"23"`), `dash.sub`, `int.lang`, `faq.a8`, şeritlerin son öğesi ("24 languages" …) ve blok dil listesine
  "Ελληνικά". Lehçe `fact.f2` "języków" → "języki" (23 = 2–4 ile biten; 22'de de "języki" olmalıydı). Çekçe "jazyků" (23/24) kaldı.
  Öbür diller değişmedi: kök, ko, pl, ro, ar sayfaları eski hâlleriyle öğe öğe karşılaştırıldı; farklar yalnız şerit genişliği (1 px,
  "24") ve dil listesine eklenen öğe (320/375 px'te liste bir satır uzuyor, +43 px, altındaki bölümler kayıyor).
  EL=EN kalan anahtarlar bilerek: `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları), `faq.eyebrow` (FAQ), `fact.n4` (25%).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const EL = {`.
- Bulgarca sözlük `const BG = { … }`, EL'nin **altında** (05.12.2026; Bulgaristan; satıcıya kibar çoğul, küçük harfle "вие" / "вашия",
  emir "Изберете", "Добавете"; alıcı "клиентът"). İmla: Kiril; tırnak „…“; ondalık virgül (puan 5,0); yüzde boşluksuz (10%, 25%); tarih
  "16 ноември 2026 г.". Sayı-isim uyumu: eril cansız isim sayıdan sonra sayma biçiminde ("25 езика", "4 отзива"), "60/420 поръчки".
  Terimler: cash on delivery → **"наложен платеж"** ("плаща с наложен платеж", "поръчка с наложен платеж"); COD ücreti → **"такса за
  наложен платеж"**; checkout → **"страница за плащане"** (kısa "при плащане", "към плащане"); thank-you → **"страница за благодарност"**;
  bundle → "пакет" / "карти с пакети"; hediye → "подарък"; upsell → **"допълнителна оферта"**; downsell → **"алтернативна оферта"**;
  order bump → **"добавка към поръчката"** (kutusu "поле с допълнителен продукт"); add-on → **"допълнителен продукт"**; plan → "план"
  ("планът Free"; Free/Growth/Pro çevrilmez); uygulama paneli → "панел за управление"; Shopify admin → "административният панел на Shopify";
  theme editor → "редактор на теми"; app block → "блок на приложението"; teslim oranı → "процент доставени поръчки"; tahsil edilen →
  "събрани суми"; geri sayım → "обратно броене"; "събития от сървъра"; "такси за превишение"; "поддръжка чрез чат на живо"; "приоритетна
  поддръжка"; gift card → "карта за подарък"; manuel yöntem → "ръчен метод на плащане"; SSS üst yazısı "ЧЗВ", menüde kısa "Въпроси".
  **Panel Bulgarca** (05.12.2026: `app/lib/i18n/bg.ts`): `dash.sub` EL gibi "… на 25 езика, включително на български", `faq.a8` "… на 25
  езика, а блокът … също на 25, включително на български и на арабски …". `faq.a4`: "Cash on Delivery (COD)" ya da „Наложен платеж“ /
  „Плащане при доставка“ adlı manuel yöntem (tanıma: `app/lib/cod-fee.ts` + `extensions/cod-limit` HAM_ANAHTARLAR "наложен",
  "при доставка", "при получаване"; 05.12'de bu tanıma başka ajanın çalışma ağacında, henüz commit'siz).
  Demo telefonu gerçek bloğun `extensions/cod-form/locales/bg.json` ve `extensions/cod-thankyou/locales/bg.json` metinleri (05:01 hâli):
  "Изберете вашия пакет", "1 брой", `label_units` "2 бр." / "3 бр.", `label_save` "Спестете 10%" / "18%" / "20%" (kart ve upsell rozetleri),
  `paket_saved` "Спестявате [amount]" (kelime önde → `order:-1` listesine bg eklendi), "Офертата изтича след", "Към плащане",
  `upsell_headline` "Добавете и това с 20% отстъпка", `upsell_text`, "Да, добавям", "Не, благодаря, към плащане", kasada "Наложен платеж"
  + `fee_later`; `paket_summary` kısaltılmadan "Общо спестявате с тази поръчка: …" (tek satır sığıyor); teşekkür "Такса за наложен платеж",
  "Сума за плащане при доставка", "Плащане при доставка", `messageTextFee` (tutarsız), "Потвърдете поръчката си в WhatsApp", "Потвърждаване
  в WhatsApp". Bu iki dosya değişirse demo metinlerini yeniden eşitle.
  Sığdırmak için kısaltılanlar (ölçümle; ilk hâlinde ürün sahnesi 320–1280 px'te 24–47 px taşıyordu): `subheadline` "Можете да платите с
  наложен платеж." ("на страницата за плащане" çıkarıldı), `checkout_note` / `trust_text`'te "на страницата за плащане" → "при плащане"
  ("Доставката се изчислява при плащане.", "Данните за доставка въвеждате при плащане." — her biri iki satırdı); hediye `gift_bar`
  "Добавете още 60,01 € за безплатна чанта" / `gift_won` "Спечелихте безплатна чанта" (bloğun kalıbı "… и получете {gift} безплатно" /
  "Спечелихте {gift} като безплатен подарък" iki satır); ek ürün yalnız ad: "Комплект за грижа" ("Добавете комплект за грижа" iki satır).
  **Demo tutarları EUR** (Bulgaristan 2026'da avroya geçti): İngilizceyle aynı rakamlar (`TUTAR.bg = { ...TUTAR.en }`, üreticide `ES_SAYI`),
  virgül ondalık, € sonda ve bölünmez boşlukla (69,99 €; `Intl.NumberFormat("bg-BG", {style:"currency", currency:"EUR"})` ile aynı yazım;
  sayfada `{minimumFractionDigits: 2, maximumFractionDigits: 2, useGrouping: false}` + `"\u00a0€"`). Hediye eşiği 130 € (başta "60,01 €").
  "10.000"/"10,000" yok (`test-planlar-3.mjs`). Plan fiyatları öbür diller gibi `$7.50`. Bulgarcaya özel CSS yok (yalnız `order:-1` listesi);
  Chrome `lang="bg"` ile sistem yazı tipinin Bulgar Kiril biçimlerini (б, д, т…) kullanıyor — doğru olan bu.
  Görseller `gorsel/bg/` (EL ile aynı dosya adları; başka ajan üretiyor — 05.12 05:10'da klasör henüz yoktu).
  Ölçüm (05.12.2026, başsız Chrome): demo telefonu 320/375/1280 px'te 7 durumda kırpılan metin yok, rozet metne binmiyor; ürün sahnesinde
  boş pay en sıkışıkta 14–18 px (EL/RO ile aynı), 1 adette 34–42 px; kasa 83–96 px, teşekkür 145–166 px; upsell penceresinin altında 14–16 px;
  hediye ve tasarruf tek satır. Sayfa geneli taşma taraması EL ile aynı (yalnız bilerek kayan sekmeler/gizli öğeler), yatay kaydırma yok.
  Üst bar 300–1400 px arası 1 px adımla (19 sayfa, 19 dilli seçiciyle): taşma, binme, yatay kaydırma yok; bg'de menü ve düğme metinleri tek satır (Arapça
  sayfada "binme" denetimi öğeleri soldan sağa sıralayarak yapılmalı — sağdan solda dizilim sırası ters, sırasız denetim yanlış alarm veriyor). Tarayıcı dili bg / bg-BG → Bulgarca, en-US → İngilizce;
  kökte en → bg → ar → bg → el → en geçişi doğru (lang, dir, tutar, görsel klasörü, ?locale=bg, başlık, şerit).
  **Dil sayıları (05.12.2026, Arapça ve Bulgarca panel ile):** blok ve teşekkür sayfası **25** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, bg dahil), panel **25** dil (`app/lib/i18n/index.ts` LOCALES, ar ve bg dahil). Bütün dillerde
  güncellendi: sayaçlar (`data-sayac="25"` ikisi de), `dash.sub`, `int.lang`, `faq.a8`, şeritlerin son öğesi ("25 languages" …) ve blok dil
  listesine "Български". Lehçe 25 → "języków" (`fact.f1`/`fact.f2` "języków bloku…/panelu…", şerit ve `int.lang` "25 języków"; 23/24'te
  "języki" idi). Çekçe "25 jazyků", "ve 25 jazycích" (ve dvaceti pěti). Ayrıca EN, ES, FR, IT, DE, PL, PT-BR, PT-PT, NL, CS ve RO'da
  `faq.a8` bloğu "23" diye yazıyordu (24 olmalıydı) — hepsi 25 oldu. Arapça sayfadaki "panel Arapça değil" cümleleri (`dash.sub`, `faq.a8`)
  düzeltildi; öbür dillerde bu anlamda cümle yoktu.
  Öbür diller değişmedi: kök (en), ko, pl, ar, ro sayfaları HEAD hâlleriyle öğe öğe karşılaştırıldı; farklar yalnız şerit genişliği ("25";
  Lehçede "języków" ile +36–46 px), dil listesine eklenen öğe (alttaki bölümler 320/375 px'te kayıyor) ve Arapçada değişen iki cümle.
  BG=EN kalan anahtarlar bilerek: `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları), `fact.n4` (25%).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const BG = {`.
- Urduca sözlük `const UR = { … }`, BG'nin **altında** (05.12.2026; Pakistan — kapıda ödeme baskın; satıcıya kibar "آپ" ve kibar emir
  "شامل کریں"، "منتخب کریں"; alıcı "گاہک"). Sayfa **sağdan sola**: üretici `<html lang="ur" dir="rtl">` yazar (`DILLER.ur.dir`), kökte
  Urducaya geçilince JS `dir="rtl"` koyar (`RTL_DILLER = ["ar", "ur"]`), başka dile geçince kaldırır; yön kuralları Arapçayla ortak
  (`html[dir="rtl"]`), Urducaya özel yön kuralı yok. Yazı: Urduca harfler — ک (U+06A9), ی (U+06CC), ہ (U+06C1), ھ, ے, ٹ ڈ ڑ ں; Arapça
  ك ي ه ى **yok** (betikle bakıldı). Noktalama "۔" "،" "؟", tırnak “…”, rakamlar Batı rakamı, yüzde boşluksuz (10%), puan 5.0, tarih
  "16 نومبر 2026". **Yazı tipi yalnız sistemden** (`html[lang="ur"] body`): `-apple-system, BlinkMacSystemFont, "Segoe UI", "SF Arabic",
  "Geeza Pro", "Noto Naskh Arabic", "Noto Sans Arabic", Tahoma, sans-serif` — Nesih; Nestalik ("Noto Nastaliq Urdu") bilerek yok (satır
  yüksekliği çok büyük, dar telefonda taşar). Arapça gibi harf aralığı 0 (bitişik yazı), gövde satır yüksekliği 1.75, başlık 1.4, `.vurgu`
  dikey iç boşluk, sekme/dönem düğmelerinde `font-family:inherit`.
  Terimler (brifing + `docs/app-store-ur.md`): cash on delivery → **"کیش آن ڈیلیوری"**; COD ücreti → **"کیش آن ڈیلیوری فیس"**; checkout →
  **"چیک آؤٹ صفحہ"** (eğik "چیک آؤٹ صفحے پر"); thank-you → **"شکریہ کا صفحہ"** (eğik "شکریہ کے صفحے پر"); bundle → "بنڈل" / "بنڈلز";
  hediye → "تحفہ"; upsell → **"اضافی پیشکش"**; downsell → **"متبادل پیشکش"**; order bump → **"آرڈر میں اضافہ"** (kutusu "اضافی پروڈکٹ
  باکس"); add-on → **"اضافی پروڈکٹ"**; plan → "پلان" (Free/Growth/Pro çevrilmez); uygulama paneli → "ایڈمن پینل"; Shopify admin → "Shopify
  ایڈمن"; blok → "بلاک"; theme editor → "تھیم ایڈیٹر"; app block → "ایپ بلاک"; teslim oranı → "ڈیلیوری کی شرح"; tahsil edilen → "وصول
  شدہ رقم"; geri sayım → "الٹی گنتی"; "سرور سائیڈ ایونٹس"; aşım ücreti → "حد سے زائد فیس"; "لائیو چیٹ سپورٹ"; "ترجیحی سپورٹ"; gift card →
  "گفٹ کارڈ"; manuel yöntem → "دستی ادائیگی کا طریقہ"; SSS üst yazısı "عام سوالات", menüde "سوالات". Shopify menü adları İngilizce
  (Settings → Payments, “Cash on Delivery (COD)”). Sipariş numarası `<bdi dir="ltr">#1042</bdi>` (AR gibi).
  **Panel Urduca** (`app/lib/i18n/ur.ts`, `LOCALES`'te ur; panel sağdan sola — `dilYonu`): `dash.sub` "… 26 زبانوں میں دستیاب ہے، جن میں
  اردو بھی شامل ہے", `faq.a8` "… دونوں میں اردو شامل ہے، دائیں سے بائیں". `faq.a4`: “Cash on Delivery (COD)” ya da “کیش آن ڈیلیوری” /
  “ڈیلیوری پر ادائیگی” adlı manuel yöntem (tanıma: `app/lib/cod-fee.ts` + `extensions/cod-limit` HAM_ANAHTARLAR "آن ڈیلیوری",
  "ڈیلیوری پر"; 05.12'de bu tanıma çalışma ağacında, henüz commit'siz).
  Demo telefonu gerçek bloğun `extensions/cod-form/locales/ur.json` ve `extensions/cod-thankyou/locales/ur.json` metinleri (05:53 hâli):
  "اپنا بنڈل منتخب کریں", `subheadline` "چیک آؤٹ صفحے پر کیش آن ڈیلیوری دستیاب ہے۔", `paket_one` "1 عدد" (2/3 adet aynı kalıpla "2 عدد" /
  "3 عدد"), `label_save` "10% کی بچت" / "18%" / "20%" (kart ve upsell rozetleri), `paket_saved` "[amount] کی بچت" (tutar önde → `order:-1`
  listesinde ur **yok**; sağdan solda tutar sağda, "کی بچت" solunda), `paket_timer` "پیشکش ختم ہونے میں باقی" (upsell sayacında da),
  `label_total` "ذیلی کل", `checkout_note`'un ilk cümlesi "شپنگ کا خرچ چیک آؤٹ صفحے پر شمار ہوگا۔", `button_text` "چیک آؤٹ صفحے پر جائیں",
  `trust_text`, `upsell_headline` "20% رعایت کے ساتھ یہ بھی شامل کریں", `upsell_text`, "جی ہاں، شامل کریں", "نہیں شکریہ، چیک آؤٹ صفحے پر
  جائیں", kasada "کیش آن ڈیلیوری (COD)" + `fee_later`; `paket_summary` "اس آرڈر پر آپ کی کل بچت: …"; `gift_bar` / `gift_won` kalıbı
  "مزید … کی خریداری کریں اور کپڑے کا تھیلا مفت پائیں" / "آپ نے کپڑے کا تھیلا مفت تحفے کے طور پر حاصل کر لیا ہے"; teşekkür `feeDefault`,
  `total` "ڈیلیوری پر ادا کرنے کی کل رقم", `messageTitle` "ڈیلیوری پر ادائیگی", `messageTextFee` (tutarsız), `waTitle`, `waText`, `waButton`.
  Kısaltma gerekmedi (ölçümle). Bu iki dosya değişirse demo metinlerini yeniden eşitle.
  **Demo tutarları PKR**: "Rs" önde ve bölünmez boşlukla, Batı rakamı, virgül binlik ayırıcı, ondalıksız (Rs 2,499;
  `Intl.NumberFormat("ur-PK-u-nu-latn", {style:"currency", currency:"PKR"})` ile aynı yazım; sayfada `"Rs\u00a0" + bicimUR.format(n)`,
  üreticide `UR_SAYI`). İngilizce demonun oranlarıyla: 1 adet 2,499, 2 adet %10 (4,998 → 4,498), 3 adet %18 (7,497 × 0,82 → 6,148), ek ürün
  499, upsell 599 → 479, kapıda ödeme ücreti 150, hediye eşiği Rs 4,800 (başta "Rs 2,301"). On bin ve üstü tutar yok (`test-planlar-3.mjs`
  "10,000" yazımını yasaklıyor). Plan fiyatları öbür diller gibi `$7.50`.
  Görseller `gorsel/ur/` (BG ile aynı dosya adları; başka ajan üretiyor — 05.12 06:05'te klasör henüz yoktu).
  Ölçüm (05.12.2026, başsız Chrome): demo telefonu 20 sayfa × 320/375/1280 px × 7 durum temiz (420/420; kırpılan metin yok, rozet metne
  binmiyor); ur'da ürün sahnesinde boş pay en sıkışıkta 25–31 px, 1 adette 46–55 px, kasa 94–108 px, teşekkür 183–210 px, upsell penceresi
  altı 14–16 px, hediye ve tasarruf tek satır. Üst bar 300–1400 px 1 px adımla 20 sayfada (20 dilli seçiciyle) taşma/binme/yatay kaydırma
  yok (binme denetimi soldan sağa sıralı); ur'da menü ve düğme metinleri tek satır. Sayfa geneli ur'da AR ile aynı (yalnız bilerek taşan
  hero/kapanış süsleri), yatay kaydırma yok. Tarayıcı dili ur / ur-PK → Urduca, en-US → İngilizce; kökte en → ur → bg → ar → ur → en geçişi
  doğru (lang, dir, tutar, görsel klasörü, ?locale=ur, başlık, şerit, hap kodu). Öbür 19 sayfa öncekiyle öğe öğe karşılaştırıldı: farklar
  yalnız şerit ("26", +1 px), entegrasyon bölümü (dil listesine "اردو", `int.lang` cümlesi) ve onun altındaki bölümlerin kayması
  (320 px'te +43–67 px, 375 px'te +23–24 px).
  UR=EN kalan anahtarlar bilerek: `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları), `fact.n4` (25%).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const UR = {`.
  **Dil sayıları (05.12.2026, Urduca ile):** blok ve teşekkür sayfası **26** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, ur dahil), panel **26** dil (`app/lib/i18n/index.ts` LOCALES, ur dahil) — kodda sayıldı. Bütün dillerde
  güncellendi: sayaçlar (`data-sayac="26"` ikisi de), `dash.sub`, `int.lang`, `faq.a8`, şeritlerin son öğesi ("26 languages" …) ve blok
  dil listesine "اردو". `int.lang` ve `faq.a8`'de Arapçanın yanına Urduca her dilin kendi çekimiyle eklendi (en "Arabic and Urdu", tr
  "Arapça ve Urducada", es "el árabe y el urdu", fr "l'arabe et l'ourdou", it "l'arabo e l'urdu", de "Arabisch und Urdu", pl "arabski i
  urdu pisane" / "w języku urdu", pt "o árabe e o urdu, escritos", nl "Arabisch en Urdu", cs "arabštiny a urdštiny psaných", vi "tiếng Urdu",
  th "ภาษาอูรดู", ja "ウルドゥー語", ko "우르두어", ar "الأردية", ro "araba și urdu, scrise", el "τα ούρντου", bg "арабски и урду, които се
  пишат"). 26 her dilde 25 ile aynı çekimi alıyor (pl "26 języków", cs "ve 26 jazycích", ro "26 de limbi", bg "26 езика", ar "26 لغة").
- Hintçe sözlük `const HI = { … }`, UR'nin **altında** (05.12.2026; Hindistan — kapıda ödeme çok yaygın; sade günlük Hintçe, satıcıya
  kibar "आप" ve kibar emir "जोड़ें", "चुनें"; alıcı "ग्राहक"). Soldan sağa. Yazı Devanagari; cümle sonu "।" (danda), soru "?", tırnak “…”,
  Batı rakamı, yüzde boşluksuz (10%), puan 5.0, tarih "16 नवंबर 2026"; nukta'lı yazım tutarlı (ऑफ़र, फ़ीचर, मुफ़्त, ज़्यादा, ख़रीदारी).
  Dil adı seçicide ve blok listesinde "हिन्दी", metin içinde "हिंदी". **Yazı tipi yalnız sistemden** (`html[lang="hi"] body`):
  `-apple-system, BlinkMacSystemFont, "Segoe UI", "Kohinoor Devanagari", "Noto Sans Devanagari", "Nirmala UI", "Mangal", sans-serif` — Latin
  harf/rakam SF / Segoe UI ile, Devanagari macOS/iOS Kohinoor, Android Noto, Windows Nirmala UI / Mangal ile; dış font yok. Üst çizgi
  (शिरोरेखा) kopmasın diye harf aralığı her yerde 0 (yıldızlar hariç); matralar (ि ी े ै ों / ु ू ृ) kesilmesin diye gövde satır yüksekliği
  1.75, başlık 1.4, `.vurgu` dikey iç boşluk .15em (TH gibi), sekme/dönem düğmelerinde `font-family:inherit`.
  Terimler (brifing): cash on delivery → **"कैश ऑन डिलीवरी"**; COD ücreti → **"कैश ऑन डिलीवरी शुल्क"**; checkout → **"चेकआउट पेज"** (kısa yerde
  "चेकआउट", "Shopify चेकआउट"); thank-you → **"धन्यवाद पेज"**; bundle → "बंडल"; hediye → "उपहार"; upsell → **"अतिरिक्त ऑफ़र"**; downsell →
  **"वैकल्पिक ऑफ़र"**; order bump → **"ऑर्डर में जोड़ें"**; add-on → **"अतिरिक्त प्रोडक्ट"** (kutusu "अतिरिक्त प्रोडक्ट बॉक्स"); plan → "प्लान"
  (Free/Growth/Pro çevrilmez); uygulama paneli → "एडमिन पैनल"; Shopify admin → "Shopify एडमिन"; blok → "ब्लॉक"; theme editor → "थीम एडिटर";
  app block → "ऐप ब्लॉक"; teslim oranı → "डिलीवरी दर"; tahsil edilen → "वसूली गई रकम"; geri sayım → "काउंटडाउन"; "सर्वर-साइड इवेंट"; aşım
  ücreti → "सीमा से ऊपर का शुल्क"; "लाइव चैट सपोर्ट"; "प्राथमिकता वाला सपोर्ट"; gift card → "गिफ़्ट कार्ड"; manuel yöntem → "मैनुअल भुगतान
  तरीका"; SSS üst yazısı "आम सवाल", menüde "सवाल-जवाब". `faq.a4`: Shopify menü adları İngilizce (Settings → Payments, “Cash on Delivery
  (COD)”; Hintçe admin'deki menü adları uydurulmadı) ya da “कैश ऑन डिलीवरी” / “डिलीवरी पर भुगतान” adlı manuel yöntem (tanıma:
  `app/lib/cod-fee.ts` + `extensions/cod-limit` "ऑन डिलीवरी", "डिलीवरी पर"; 05.12'de çalışma ağacında, commit'siz).
  Demo telefonu gerçek bloğun `extensions/cod-form/locales/hi.json` ve `extensions/cod-thankyou/locales/hi.json` metinleri (06:59 hâli):
  "अपना बंडल चुनें", `subheadline` "चेकआउट पेज पर कैश ऑन डिलीवरी उपलब्ध है।", `paket_one` "1 पीस" (`label_units` "2 पीस" / "3 पीस"),
  `label_save` "10% की बचत" / "18%" / "20%" (kart ve upsell rozetleri), `paket_saved` "[amount] की बचत" (tutar önde — DOM sırası zaten
  öyle, `order:-1` listesinde hi **yok**), `paket_timer` "ऑफ़र खत्म होने में", `label_total` "सबटोटल", `checkout_note`'un ilk cümlesi
  "शिपिंग चेकआउट पेज पर जुड़ेगी।", `button_text` "चेकआउट पर जाएँ", `trust_text`, `upsell_headline` "इसे भी जोड़ें, 20% की बचत", `upsell_text`
  (ilk cümlesi ek ürün alt yazısı da), "हाँ, जोड़ें", "नहीं, धन्यवाद, चेकआउट पर जाएँ", kasada "कैश ऑन डिलीवरी (COD)" + "डिलीवरी के समय पेमेंट
  करें।" + `fee_later`; `paket_summary` "इस ऑर्डर पर आपकी कुल बचत: …"; `gift_bar` / `gift_won` kalıbı "कपड़े का थैला मुफ़्त पाने के लिए …
  और जोड़ें" / "आपको कपड़े का थैला मुफ़्त उपहार के रूप में मिल गया है"; teşekkür `feeDefault`, `total` "डिलीवरी पर देने की कुल रकम", `messageTitle` "डिलीवरी पर
  पेमेंट", `messageTextFee` (tutarsız), `waTitle` / `waText` / `waButton` ("कन्फ़र्म"). Blok "पेमेंट" ve "कन्फ़र्म" diyor; sayfanın kendi
  metni "भुगतान" ve "पुष्टि" (ikisi de günlük Hintçe). Bu iki dosya değişirse demo metinlerini yeniden eşitle.
  **Demo tutarları INR**: "₹" önde ve boşluksuz, Batı rakamı, virgül binlik ayırıcı, ondalıksız (₹1,499;
  `Intl.NumberFormat("hi-IN-u-nu-latn", {style:"currency", currency:"INR"})` ile aynı yazım; sayfada `"₹" + bicimHI.format(n)`, üreticide
  `HI_SAYI`). Hint gruplaması (1,49,900) yalnız 1,00,000 ve üstünde ayrılır; demoda o büyüklük yok, her tutar ₹10 binin altında
  (`test-planlar-3.mjs` on binin virgüllü yazımını yasaklıyor). İngilizce demonun oranlarıyla: 1 adet 1,499, 2 adet %10 (2,998 → 2,698),
  3 adet %18 (4,497 × 0,82 = 3,687.54 → 3,688), ek ürün 299, upsell 399 → 319, kapıda ödeme ücreti 49, hediye eşiği ₹2,900 (başta
  "₹1,401"), ödenecek ₹3,365. Plan fiyatları öbür diller gibi `$7.50`.
  Görseller `gorsel/hi/` (UR ile aynı dosya adları; başka ajan üretiyor — 05.12 07:10'da klasör henüz yoktu, sayfa o adlara bakar).
  Ölçüm (05.12.2026, başsız Chrome): demo telefonu 21 sayfa × 320/375/1280 px × 7 durum temiz (441/441; kırpılan metin yok, rozet metne
  binmiyor); hi'de ürün sahnesinde boş pay en sıkışıkta 25–31 px, 1 adette 46–55 px, kasa 94–108 px, teşekkür 172–197 px, upsell penceresi
  altı 14–16 px, hediye ve tasarruf tek satır. Üst bar 300–1400 px 1 px adımla 21 sayfada (21 dilli seçiciyle) taşma/binme/yatay
  kaydırma yok (binme denetimi soldan sağa sıralı; ar/ur sağdan sola); hi'de menü ve düğme metinleri tek satır. Sayfa geneli hi'de
  kökle aynı (yalnız bilerek taşan hero/kapanış süsleri ve yatay kayan sekme şeridi), yatay kaydırma yok; ekran görüntüsünde matralar ve
  üst çizgi kesilmiyor (hero, demo, özellikler). Tarayıcı dili hi / hi-IN → Hintçe, en-US → İngilizce; kökte en → hi → ur → bg → hi → en
  geçişi doğru (lang, dir, tutar, görsel klasörü, ?locale=hi, başlık, şerit, hap kodu, faq.a8). Öbür 20 sayfa öncekiyle bölge bölge
  karşılaştırıldı: entegrasyonun üstünde fark yok (şerit "27", ±1–3 px); entegrasyonda dil listesine "हिन्दी" (satırlar yeniden dizildi) ve
  `int.lang` bazı genişliklerde bir satır uzadı (+24 px, altındaki bölümler 23–24 px kaydı); `faq.a8` bazı genişliklerde bir satır uzun.
  HI=EN kalan anahtarlar bilerek: `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t` (ürün adları), `fact.n4` (25%).
  Eksik anahtar denetimi: yukarıdaki ES komutunda `const ES = {` yerine `const HI = {`.
  **Dil sayıları (05.12.2026, Hintçe ile):** blok ve teşekkür sayfası **27** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, hi dahil), panel **27** dil (`app/lib/i18n/index.ts` LOCALES, hi dahil) — kodda sayıldı. Bütün dillerde
  güncellendi: sayaçlar (`data-sayac="27"` ikisi de), `dash.sub`, `int.lang`, `faq.a8`, şeritlerin son öğesi ("27 languages" …) ve blok
  dil listesine "हिन्दी" (اردو'nun yanına). `int.lang` ve `faq.a8`'de Hintçe her dilin kendi çekimiyle eklendi (en "Hindi", tr "Hintçe", es "el
  hindi", fr "le hindi", it "l'hindi", de "Hindi", pl "hindi" / "w języku hindi", pt "o hindi" / "hindi", nl "Hindi", cs "hindštiny", vi "tiếng
  Hindi", th "ภาษาฮินดี", ja "ヒンディー語", ko "힌디어", ar "الهندية", ro "hindi", el "τα χίντι", bg "хинди", ur "ہندی"). 27 her dilde 26 ile aynı
  çekimi alıyor (pl "27 języków", cs "ve 27 jazycích", ro "27 de limbi", bg "27 езика", ar "27 لغة").
- Endonezce sözlük `const ID = { … }`, HI'nin **altında** (05.12.2026; Endonezya — kapıda ödeme "Bayar di Tempat" çok yaygın; sade
  günlük Endonezce, satıcıya "Anda" (büyük A)). Soldan sağa, Latin yazı, ek yazı tipi kuralı yok. Ondalık virgül (puan 5,0), yüzde
  boşluksuz (10%), tarih "16 November 2026". Dil adı seçicide ve blok listesinde "Bahasa Indonesia", metin içinde "bahasa Indonesia".
  Terimler (brifing): cash on delivery → **"Bayar di Tempat"** (yöntem adı "Bayar di Tempat (COD)"); COD ücreti → **"biaya COD"**; checkout →
  **"halaman checkout"** (kısa yerde "checkout", "checkout Shopify"); thank-you → **"halaman terima kasih"**; bundle → **"paket"**; hediye →
  **"hadiah"**; upsell → **"penawaran tambahan"**; downsell → **"penawaran alternatif"**; order bump → **"tambahan pesanan"**; add-on →
  **"produk tambahan"** (kutusu "kotak produk tambahan"); plan → **"langganan"** (panel `app/lib/i18n/id.ts` gibi; "paket" bundle'a ayrıldı;
  Free/Growth/Pro çevrilmez); uygulama paneli → "panel admin"; blok → "blok"; theme editor → "editor tema"; teslim oranı → "tingkat
  pengiriman"; tahsil edilen → "uang tertagih"; geri sayım → "hitung mundur"; server-side event → "event server"; aşım ücreti → "biaya
  kelebihan"; gift card → "kartu hadiah"; manuel yöntem → "metode pembayaran manual". `faq.a4`: Shopify menü adları İngilizce (Settings →
  Payments, “Cash on Delivery (COD)”; Endonezce admin'deki adlar uydurulmadı) ya da “Bayar di Tempat” adlı manuel yöntem (tanıma:
  `app/lib/cod-fee.ts` + `extensions/cod-limit` " bayar di tempat").
- Malayca sözlük `const MS = { … }`, ID'nin **altında** (05.12.2026; Malezya — "Bayar Semasa Penghantaran"; sade günlük Malezya Malaycası,
  satıcıya "anda" (küçük a)). Soldan sağa, Latin yazı, ek yazı tipi kuralı yok. Ondalık nokta (puan 5.0), yüzde boşluksuz, tarih
  "16 November 2026". Dil adı "Bahasa Melayu" / "bahasa Melayu". **Endonezceyle karıştırılmadı** (troli/percuma/pelan/caj/tetingkap/
  pelayan/pelayar/diskaun/sokongan/kedai/butang/kempen; ID sözlüğünde bunların hiçbiri, MS'de Endonezce karşılıkları yok — sözcük
  taramasıyla denetlendi). Terimler (brifing): cash on delivery → **"Bayar Semasa Penghantaran"** (yöntem adı "Bayar Semasa Penghantaran
  (COD)"); COD ücreti → **"caj COD"**; checkout → **"halaman pembayaran"**; thank-you → **"halaman terima kasih"**; bundle → **"pakej"**;
  hediye → **"hadiah"**; upsell → **"tawaran tambahan"**; downsell → **"tawaran alternatif"**; order bump → **"tambahan pesanan"**; add-on →
  **"produk tambahan"**; plan → **"pelan"** (panel `ms.ts` gibi); uygulama paneli → "panel pentadbir"; teslim oranı → "kadar penghantaran";
  tahsil edilen → "wang dikutip"; geri sayım → "kiraan detik"; server-side event → "acara pelayan"; aşım ücreti → "caj lebihan"; canlı
  destek → "sokongan sembang langsung". `faq.a4`: Settings → Payments, “Cash on Delivery (COD)” ya da “Bayar Semasa Penghantaran” adlı
  manuel yöntem (tanıma: "semasa penghantaran").
  **Demo telefonu (ikisi de)** gerçek bloğun `extensions/cod-form/locales/{id,ms}.json` ve `extensions/cod-thankyou/locales/{id,ms}.json`
  metinleri (05.12 07:42 hâli): `headline`, `paket_one` / `label_units` (id "1 pcs" / "2 pcs"; ms "1 item" / "2 unit" — bloktaki gibi),
  `label_save` rozetleri (id "Hemat 10%", ms "Jimat 10%"), `paket_saved` (yazı önde: "Hemat Rp29.800" / "Jimat RM9.98" → `.d-kazan .kz`
  `order:-1` listesine id ve ms **eklendi**), `paket_timer`, `label_total`, `checkout_note`'un ilk cümlesi, `button_text`, `upsell_headline`
  (20%), `upsell_text`, `upsell_accept` / `upsell_decline`, kasada `fee_later`, `paket_summary` (TASARRUF), `gift_bar` / `gift_won` kalıbı
  (HEDIYE; hediye "tas kain" / "beg kain"), teşekkür `feeDefault`, `total`, `messageTitle`, `messageTextFee` (tutarsız), `waTitle` /
  `waText` / `waButton`. id'de hepsi birebir, yalnız ek ürün satırı (`demo.ek` "Tambahkan kit perawatan", `demo.ekAlt` "Harga spesial
  pesanan ini") ve `gift_won` ("Anda mendapatkan tas kain gratis") sahneye sığsın diye kısa. ms'de metinler daha uzun; ürün sahnesi 320 px'te
  45 px taşıyordu → `demo.sub` "Bayar Semasa Penghantaran (COD) tersedia.", `demo.trust` "Butiran penghantaran diisi di halaman
  pembayaran.", `demo.ek` "Tambah kit penjagaan", `demo.ekAlt` "Harga istimewa pesanan ini", hediye "Tambah … lagi untuk beg kain percuma" /
  "Anda mendapat beg kain percuma", tasarruf "Penjimatan anda untuk pesanan ini: …" (öbür dillerde de demo metni sığacak kadar kısaltılmış).
  Bu dosyalar değişirse demo metinlerini yeniden eşitle.
  **Demo tutarları** — id: IDR, "Rp" önde, boşluksuz, nokta binlik ayırıcı, ondalıksız (Rp149.000; Endonezya e-ticaretindeki yazım, rakam
  kısmı `Intl.NumberFormat("id-ID")` — Intl'in kendi para biçimi "Rp" ile rakam arasına bölünmez boşluk koyuyor, kullanılmadı); sayfada
  `"Rp" + bicimID.format(n)`, üreticide `ID_SAYI`. İngilizce demonun oranlarıyla: 1 adet 149.000, 2 adet %10 (298.000 → 268.200), 3 adet %18
  (447.000 × 0,82 = 366.540), ek ürün 29.000, upsell 39.000 → 31.200, kapıda ödeme ücreti 5.000, hediye eşiği Rp280.000 (başta "Rp131.000"),
  ödenecek Rp333.400. ms: MYR, "RM" önde, boşluksuz, nokta ondalık, iki hane (RM49.90; `Intl.NumberFormat("ms-MY")` rakam kısmı); sayfada
  `"RM" + bicimMS.format(n)`, üreticide `MS_SAYI`. 1 adet 49.90, 2 adet 99.80 → 89.82, 3 adet 149.70 × 0,82 = 122.754 → 122.75, ek ürün 9.90,
  upsell 12.90 → 10.32, kapıda ödeme ücreti 5.00, hediye eşiği RM95 (başta "RM45.10"), ödenecek RM115.04. **On binin yazımı (nokta ya da
  virgüllü) hiçbir tutar metninde alt dizi olarak yok** — 13 tutar + 6 ara toplam durumu + hediye kalanları betikle tarandı (IDR'de
  kolayca çıkar, ör. yüz on bin rupiahın yazımında; eşik ve fiyatlar buna göre seçildi). Plan fiyatları öbür diller gibi `$7.50`.
  Görseller `gorsel/id/`, `gorsel/ms/` (HI ile aynı dosya adları; başka ajan üretiyor — sayfa o adlara bakar).
  HI=EN kalan anahtarlar gibi ID/MS'de de `price.p0name` (Free), `int.e4t`/`int.e5t`/`int.e6t`, `fact.n4` İngilizceyle aynı.
  Ölçüm (05.12.2026, başsız Chrome): demo telefonu 23 sayfa × 320/375/1280 px × 7 durum temiz (483/483; kırpılan metin yok, rozet metne
  binmiyor, yatay taşma yok); id ve ms'de ürün sahnesinde boş pay en sıkışıkta 25–31 px, 1 adette 46–55 px, kasa 83–96 px, teşekkür
  158–181 px, upsell penceresi altı 14–16 px; demo satırlarının hepsi (ek ürün, hediye, tasarruf dahil) tek satır. Üst bar 300–1400 px 1 px
  adımla 23 sayfada (23 dilli seçiciyle) taşma/binme/yatay kaydırma yok; id ve ms'de menü ve düğme metinleri tek satır. Sayfa geneli id ve
  ms'de kökle ve hi ile aynı (yalnız bilerek taşan hero/kapanış süsleri, yatay kayan sekme şeridi), 23 sayfada yatay kaydırma yok.
  Tarayıcı dili id-ID ve in-ID → Endonezce, ms-MY ve ms → Malayca, en-US → İngilizce, hi-IN → Hintçe; kökte id → ms → en → ur → id geçişi
  doğru (lang, dir, Rp149.000 / RM49.90, görsel klasörü, ?locale=id / ?locale=ms, başlık, şerit "29 bahasa", hap kodu).
  **Dil sayıları (05.12.2026, Endonezce + Malayca ile):** blok ve teşekkür sayfası **29** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, id ve ms dahil), panel **29** dil (`app/lib/i18n/index.ts` LOCALES, id ve ms dahil) — kodda sayıldı.
  Bütün dillerde güncellendi: sayaçlar (`data-sayac="29"` ikisi de), `dash.sub`, `int.lang`, `faq.a8`, şeritlerin son öğesi ("29 languages" …)
  ve blok dil listesine "Bahasa Indonesia", "Bahasa Melayu" ("हिन्दी"nin yanına). `int.lang` ve `faq.a8`'de iki dil her dilin kendi
  çekimiyle eklendi (en "Indonesian, Malay", tr "Endonezce, Malayca", es "el indonesio, el malayo", fr "l'indonésien et le malais", it
  "l'indonesiano, il malese", de "Indonesisch und Malaiisch", pl "indonezyjski i malajski" / "po indonezyjsku i po malajsku", pt "o indonésio e
  o malaio" / "indonésio e malaio", nl "Indonesisch, Maleis", cs "indonéštiny a malajštiny", vi "tiếng Indonesia, tiếng Mã Lai", th
  "ภาษาอินโดนีเซีย ภาษามลายู", ja "インドネシア語、マレー語", ko "인도네시아어, 말레이어", ar "الإندونيسية والملايوية", ro "indoneziana și malaeza",
  el "τα ινδονησιακά και τα μαλαϊκά", bg "индонезийски и малайски", ur "انڈونیشیائی، ملائی", hi "इंडोनेशियाई, मलय"). 29 her dilde 27 ile aynı
  çekimi alıyor (pl "29 języków", cs "ve 29 jazycích", ro "29 de limbi", bg "29 езика", ar "29 لغة").
- Rusça sözlük `const RU = { … }`, MS'nin **altında** (05.12.2026). Pazar: Rusça konuşan satıcılar (Kazakistan, Orta Asya, Kafkasya,
  Moldova, başka ülkelerdeki Rusça konuşan topluluklar) — **metinde hiçbir ülke adı ve Rusya geçmez**, pazar anlatılmaz (yalnız yorum
  tarihlerinde yorumların gerçek kaynağı: "Турция", "Великобритания"). Satıcıya kibar **"вы"** (küçük harf, panel `app/lib/i18n/ru.ts` gibi),
  alıcı "покупатель". Soldan sağa, Kiril, ek yazı tipi kuralı yok. ё yazılır (ещё, счёт). Ondalık virgül (puan 5,0), yüzde boşluksuz
  (10%), tarih "16 ноября 2026 г.", tırnak «…». Dil adı "Русский" / "русский". Terimler (brifing + `ru.ts`): cash on delivery → **"оплата
  при получении"** (ana terim; "наложенный платёж" kullanılmadı); COD ücreti → **"комиссия за оплату при получении"**; checkout →
  **"страница оформления заказа"** / "оформление заказа"; thank-you → **"страница благодарности"**; bundle → **"набор"**; hediye →
  **"подарок"**; upsell → **"дополнительное предложение"** (adım çubuğunda panelin kısaltması "Доп. предложение"); downsell →
  **"альтернативное предложение"**; order bump → **"добавка к заказу"** (kutusu "флажок с дополнительным товаром"); add-on →
  **"дополнительный товар"**; plan → **"тариф"** (`ru.ts` gibi; Free/Growth/Pro çevrilmez); uygulama paneli → "панель приложения";
  Shopify admin → "админка Shopify" (`ru.ts`); teslim oranı → "доля доставленных заказов" (`ru.ts` "Доля доставленных"); tahsil edilen →
  "полученные деньги"; etiket → "тег"; server-side event → "серверные события"; aşım ücreti → "доплата за превышение"; canlı destek →
  "поддержка в онлайн-чате". `faq.a4`: Settings → Payments, «Cash on Delivery (COD)» ya da «Оплата при получении» adlı manuel yöntem
  (tanıma bu sürümde `app/lib/cod-fee.ts` + `extensions/cod-limit`'e ekleniyor: "при получении"). Plan fiyatları öbür diller gibi `$7.50`.
  **Demo telefonu** gerçek bloğun `extensions/cod-form/locales/ru.json` ve `extensions/cod-thankyou/locales/ru.json` metinleri (05.12 hâli;
  bu dosyalar değiştirilmedi): `headline` "Выберите набор", `paket_one` / `label_units` ("1 шт.", "2 шт."), `label_save` rozetleri ("Скидка 10%",
  "Скидка 18%", pencerede "Скидка 20%"), `paket_saved` (yazı önde: "Экономия 3 398 ₸" → `.d-kazan .kz` `order:-1` listesine ru **eklendi**),
  `paket_timer`, `label_total`, `button_text` "Оформить заказ", `upsell_headline` (20%), `upsell_text`, `upsell_accept` / `upsell_decline`,
  kasada "Вы платите при получении." + `fee_later`, `paket_summary` (TASARRUF, aynen), `gift_won` "Ваш подарок: {gift}" (aynen; hediye yalın "сумка"), teşekkür
  `feeDefault`, `total`, `messageTitle`, `messageTextFee` (tutarsız), `waTitle` / `waText` / `waButton`. **Rusça uzun:** ürün sahnesi
  320–1280 px'te 24–47 px taşıyordu → **yalnız sitede** kısaltıldı: `demo.sub` "Оплата при получении доступна." (subheadline'ın başı),
  `demo.kargo` "Стоимость доставки — при оформлении заказа." (checkout_note / ozet_shipping kısaltması), `demo.trust` "Данные для доставки —
  на следующем шаге." (ozet_trust'ın ikinci cümlesi kısaltılarak), ek ürün adı "Средство для ухода", hediye çubuğu "Добавьте ещё на … — подарок:
  сумка" (gift_bar "Добавьте товаров ещё на {amount} и получите подарок: {gift}" kısaltması). Bu dosyalar değişirse demo metinlerini yeniden eşitle; metin uzatırsan 320/375 px'te yeniden ölç.
  **Demo tutarları** KZT: `Intl.NumberFormat("ru-KZ")` rakamı (binlik ayırıcı bölünmez boşluk U+00A0, ondalıksız) + bölünmez boşluk + "₸"
  (16 990 ₸; panelin ru-KZ biçimiyle aynı yazım); sayfada `bicimRU.format(n) + "\u00a0₸"`, üreticide `RU_SAYI`. İngilizce demonun
  oranlarıyla: 1 adet 16 990, 2 adet 33 980 → 30 582 (%10), 3 adet 50 970 × 0,82 = 41 795,4 → 41 795 (%18), ek ürün 2 990, upsell 4 990 →
  3 992 (%20), kapıda ödeme ücreti 1 500, hediye eşiği 32 000 ₸ (başta "15 010 ₸"), ödenecek 39 064 ₸. **On binin yazımı (boşluk, bölünmez
  boşluk, nokta ya da virgül ayırıcıyla) hiçbir tutarda ve RU sözlüğünde/yorumunda alt dizi olarak yok** — 13 tutar + ara toplam durumları
  + hediye kalanları tarandı (test-planlar-3 `10[.,]000` arar; Rusçanın boşluklu yazımı o kalıba girmese de aynı ilke).
  Görseller `gorsel/ru/` (ID/MS ile aynı dosya adları; başka ajan üretiyor — sayfa o adlara bakar). `price.p0name` (Free),
  `int.e4t`/`int.e5t`/`int.e6t`, `fact.n4` İngilizceyle aynı.
  Ölçüm (05.12.2026, başsız Chrome): demo telefonu 24 sayfa × 320/375/1280 px × 7 durum temiz (504/504; kırpılan metin yok, rozet metne
  binmiyor, yatay taşma yok); ru'da ürün sahnesinde boş pay en sıkışıkta 14–18 px (kısaltmalardan önce −24…−47 px), 1 adette 34–42 px, kasa
  83–96 px, teşekkür 148–169 px, upsell penceresi altı 14–16 px; hediye çubuğu (kalan tutarla ve "Ваш подарок: сумка"), tasarruf satırı ve ek
  ürün tek satır (`demo.ekAlt` ID/BG gibi iki satır). Üst bar 300–1400 px 1 px adımla 24 sayfada (24 dilli seçiciyle) taşma/binme/yatay
  kaydırma yok; ru'da menü ("Как это работает" dahil) ve düğme metinleri tek satır. Sayfa geneli ru'da bg ile aynı (yalnız bilerek taşan
  hero/kapanış süsleri, yatay kayan sekme şeridi), 24 sayfada yatay kaydırma yok. Tarayıcı dili ru-KZ ve ru → Rusça, en-US → İngilizce,
  ms-MY → Malayca; kökte ru → en → ms → ru geçişi doğru (lang, 16 990 ₸, gorsel/ru/, ?locale=ru, başlık, şerit "30 языков", hap kodu RU).
  **Dil sayıları (05.12.2026, Rusça ile):** blok ve teşekkür sayfası **30** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, ru dahil, `.schema.json` hariç sayıldı), panel **30** dil (`app/lib/i18n/index.ts` `DIL_ADLARI`, ru
  "Русский" dahil) — kodda sayıldı. Bütün dillerde güncellendi: sayaçlar (`data-sayac="30"` ikisi de), `dash.sub`, `int.lang`, `faq.a8`,
  şeritlerin son öğesi ("30 languages" …) ve blok dil listesine "Русский" ("Bahasa Melayu"nın yanına). `int.lang` ve `faq.a8`'e Rusça her
  dilin kendi çekimiyle eklendi (en "Russian", tr "Rusça", es "el ruso", fr "le russe", it "il russo", de "Russisch", pl "rosyjski" / "po
  rosyjsku", pt "o russo" / "russo", nl "Russisch", cs "ruštiny", vi "tiếng Nga", th "ภาษารัสเซีย", ja "ロシア語", ko "러시아어", ar "الروسية",
  ro "rusa", el "τα ρωσικά", bg "руски", ur "روسی", hi "रूसी", id/ms "bahasa Rusia"). 30 her dilde 29 ile aynı çekimi alıyor (pl "30 języków",
  cs "ve 30 jazycích", ro "30 de limbi", bg "30 езика", ar "30 لغة").
- **Macarca, Hırvatça, Slovakça, Slovence, Litvanca, İbranice** sözlükleri `const HU`, `const HR`, `const SK`, `const SL`, `const LT`,
  `const HE = { … }`, RU'nun **altında** bu sırayla (05.12.2026). Her sözlüğün başındaki Türkçe yorumda hitap, terimler, demo eşlemesi ve
  kısaltmalar yazılı. Metinde ülke adı yok (yalnız yorum tarihlerinde yorumların gerçek kaynağı). Hitap panel `app/lib/i18n/<dil>.ts` ve blok
  json'larıyla aynı: hu **"te"** (tegezés), hr/sl "vi", sk "vy", lt "jūs", he cinsiyetsiz (mastar / "יש ל…", `he.ts` gibi). Kapıda ödeme
  terimi: hu **"utánvét"** (ücret "utánvételi díj", checkout "pénztár"), hr **"plaćanje pouzećem"** ("naknada za pouzeće", "blagajna"), sk
  **"dobierka"** ("poplatok za dobierku", paket **"balík"**, "pokladňa"), sl **"plačilo po povzetju"** ("provizija za povzetje", "blagajna"),
  lt **"išperkamasis mokestis"** ("išperkamojo mokesčio kaina", "atsiskaitymas"), he **"תשלום במזומן לשליח"** ("עמלת תשלום לשליח", "דף התשלום").
  `faq.a4`'teki tanınan manuel yöntem adı (koddan, `app/lib/cod-fee.ts` anahtarları): «Utánvét», «Plaćanje pouzećem», «Dobierka»,
  «Plačilo po povzetju», «Išperkamasis mokestis», «תשלום במזומן לשליח». Plan fiyatları öbür diller gibi `$7.50`. Dil adı seçicide ve blok
  listesinde "Magyar", "Hrvatski", "Slovenčina", "Slovenščina", "Lietuvių", "עברית".
  **İbranice sağdan sola:** üretici `dir: "rtl"` → `<html lang="he" dir="rtl">`; kökte `RTL_DILLER` = ar, ur, he. Yön kuralları Arapça/Urduca
  ile ortak `html[dir="rtl"]`; ek olarak yalnız yazı tipi `html:lang(he) body` (sistem yığını: -apple-system / Segoe UI, "Arial Hebrew",
  "Noto Sans Hebrew", Arial; dış font yok). Sipariş no `הזמנה <bdi dir="ltr">#1042</bdi>` (AR/UR gibi).
  **Demo telefonu** gerçek bloğun `extensions/cod-form/locales/<dil>.json` ve `extensions/cod-thankyou/locales/<dil>.json` metinleri (05.12
  hâli; bu dosyalar **değiştirilmedi**). Rozetler `label_save` ile birebir: hu "-10%", hr/sl/lt "-10 %", sk "Zľava 10 %", he "10% הנחה"
  (18/20 aynı kalıp). `paket_saved` altı dilde de yazı önde → `.d-kazan .kz` `order:-1` listesine hu, hr, sk, sl, lt, he eklendi. **Yalnız sitede
  kısaltılanlar** (ölçümde sahne taşıyordu): sk tasarruf satırı "Celková úspora: …" (paket_summary "Vaša celková úspora pri tejto objednávke: …";
  ürün sahnesi 320–1280 px'te 9–10 px taşıyordu) ve sk ek ürün adı "Sada na starostlivosť" (iki satıra iniyordu); hu tasarruf satırı
  "Teljes megtakarításod: …" (iki satırdı, sahne 2 px payla doluydu). Ajanların sözlük yazarken yaptığı kısaltmalar (lt hediye çubuğu
  "Pridėkite dar už … – dovana: drobinis krepšys", hr/lt ek ürün adı vb.) her sözlüğün başındaki yorumda. Bu json'lar değişirse demo metinlerini
  yeniden eşitle; metin uzatırsan 320/375 px'te yeniden ölç.
  **Demo tutarları:** hu HUF — `Intl.NumberFormat("hu-HU")` rakamı + bölünmez boşluk + "Ft" (14 990 Ft; Macarcada 4 hane gruplanmaz: 2990 Ft);
  1 adet 14 990, 2 adet 29 980 → 26 982 (%10), 3 adet 44 970 × 0,82 = 36 875,4 → 36 875 (%18), ek ürün 2990, upsell 3990 → 3192 (%20),
  utánvételi díj 990, hediye eşiği 28 000 Ft (başta "13 010 Ft"), ödenecek 34 154 Ft; sayfada `bicimHU`, üreticide `HU_SAYI`.
  hr/sk/sl/lt EUR — İngilizceyle aynı rakamlar, virgül ondalık, "\u00a0€" sonda (69,99 €; dört dilin Intl para biçimiyle aynı), hediye eşiği
  130 €. he ILS — "₪" önde, boşluksuz, ondalıksız, Batı rakamı (₪149); 1 adet 149, 2 adet 298 → 268, 3 adet 447 × 0,82 = 366,54 → 367,
  ek ürün 29, upsell 39 → 31, ücret 15, hediye eşiği ₪280 (başta "₪131"), ödenecek ₪343; sayfada `"₪" + bicimHE.format(n)`, üreticide
  `HE_SAYI`. **On binin yazımı (nokta, virgül, boşluk ya da bölünmez boşlukla) hiçbir tutarda ve sözlükte yok** — 13 tutar + 3 ara toplam
  durumu + hediye kalanları betikle tarandı (en yakını Macarcada hediye kalanı "10 020 Ft"). Yüzde: hu/he "25%", hr/sk/sl/lt "25 %"
  (bölünmez boşluk, sayaçta da).
  Görseller `gorsel/hu/`, `gorsel/hr/`, `gorsel/sk/`, `gorsel/sl/`, `gorsel/lt/`, `gorsel/he/` (RU ile aynı dosya adları; **başka ajan
  üretiyor**, bu iş üretmedi — klasörler gelene kadar o sayfalarda dile özel görseller açılmaz).
  **Dil sayıları (05.12.2026, altı dille):** blok ve teşekkür sayfası **36** dil (`extensions/cod-form/locales` ve
  `extensions/cod-thankyou/locales`, `.schema.json` hariç sayıldı), panel **36** dil (`app/lib/i18n/index.ts` `LOCALES`) — kodda sayıldı.
  Bütün dillerde güncellendi: sayaçlar (`data-sayac="36"` ikisi de), `dash.sub`, `int.lang`, `faq.a8`, şeritlerin son öğesi ("36 languages" …),
  blok dil listesine altı ad ("Русский"un yanına beşi, "اردو"nun yanına "עברית"; liste 34 öğe: 中文 ve Português ikişer dili kapsıyor).
  `int.lang` ve `faq.a8`'e beş Latin dil her dilin kendi çekimiyle, İbranice sağdan sola diller arasına eklendi (en "Hungarian, Croatian, Slovak,
  Slovenian, Lithuanian … Arabic, Urdu and Hebrew", tr "Macarca, Hırvatça, Slovakça, Slovence ve Litvanca … Arapça, Urduca ve İbranice", es "el
  húngaro, el croata, el eslovaco, el esloveno, el lituano … el hebreo", fr "le hongrois … l'hébreu", it "l'ungherese … l'ebraico", de
  "Ungarisch … Hebräisch", pl "węgierski … hebrajski" / "po węgiersku … po hebrajsku", pt "o húngaro … o hebraico", nl "Hongaars … Hebreeuws",
  cs "maďarštiny, chorvatštiny, slovenštiny, slovinštiny a litevštiny … hebrejštiny", vi "tiếng Hungary … tiếng Do Thái", th "ภาษาฮังการี …
  ภาษาฮีบรู", ja "ハンガリー語 … ヘブライ語", ko "헝가리어 … 히브리어", ar "المجرية … العبرية", ro "maghiara … ebraica", el "τα ουγγρικά … τα
  εβραϊκά", bg "унгарски … иврит", ur "مجری … عبرانی", hi "हंगेरियन … हिब्रू", id "bahasa Hungaria … Ibrani", ms "bahasa Hungary … Ibrani",
  ru "венгерский … иврит"). 36 her dilde 30 ile aynı çekimi alıyor (pl "36 języków", cs "ve 36 jazycích", ro "36 de limbi", bg "36 езика",
  ar "36 لغة"). Yeni dillerde: hu "36 nyelv", hr "36 jezika", sk "36 jazykov", sl "36 jezikov", lt "36 kalbos", he "36 שפות".
  Ölçüm (05.12.2026, başsız Chrome, kendi açıp kapattığı): demo telefonu **30 sayfa × 320/375/1280 px × 7 durum temiz (630/630**; kırpılan
  metin yok, rozet metne binmiyor, yatay taşma yok). Ürün sahnesinde boş pay en sıkışıkta hu/hr/sk 14–18 px, lt 13–17, sl/he 25–31; 1 adette
  33–55 px; kasa 83–120; teşekkür 158–223; upsell penceresi altı 14–16 px; hediye ve tasarruf satırı altı dilde tek satır. Üst bar 300–1400 px
  1 px adımla 30 sayfada (30 dilli seçiciyle) taşma/binme/yatay kaydırma yok; altı yeni dilde menü/düğme/hap metinleri tek satır. Sayfa geneli
  30 sayfa × 3 genişlikte yatay kaydırma yok (yalnız bilerek taşan hero/kapanış süsleri, yatay kayan sekme şeridi; he = ar/ur ile aynı).
  İbranice: `dir="rtl"`, menü sağdan sola, sekme şeridi sağdan başlıyor, `.d-kazan` sırası doğru, sipariş no LTR. Tarayıcı dili hu-HU, hr-HR,
  sk-SK, sl-SI, lt-LT, he-IL, iw-IL, iw → kendi dili; en-US → İngilizce; ru-KZ → Rusça. Kökte → he (rtl, ₪149, gorsel/he/, ?locale=he, başlık,
  şerit "36 שפות") → en (dir kalkıyor, $69.99) → hu (14 990 Ft, 25%) → lt (69,99 €) geçişi doğru.
- **Danca, Fince, Norveççe (Bokmål), İsveççe, Basitleştirilmiş Çince, Geleneksel Çince** sözlükleri `const DA`, `const FI`, `const NB`,
  `const SV`, `const ZH_CN`, `const ZH_TW = { … }`, HE'nin **altında** bu sırayla (05.12.2026). Dil anahtarı ve klasör küçük harf
  (`da`, `fi`, `nb`, `sv`, `zh-cn`, `zh-tw`); `<html lang>`, `hreflang`, App Store `?locale=` ve CSS seçicisi BCP 47 yazımıyla (`zh-CN`,
  `zh-TW`; sayfada `LANG_KOD`, üreticide `htmlLang`; pt-BR ile aynı düzen). **hreflang için `zh-CN` / `zh-TW` seçildi** (`zh-Hans` /
  `zh-Hant` değil): `<html lang>`, Shopify App Store `?locale=zh-CN` / `zh-TW`, panel (`app/lib/i18n/zh-CN.ts`) ve blok json adları da bu
  kodlarla; tek kod sistemi, her yerde aynı yazım. Norveççe yalnız Bokmål (`nb`, `nb_NO`); Nynorsk sayfası yok, tarayıcı dili `no` / `nn`
  de Bokmål sayfasına gider. Her sözlüğün başındaki Türkçe yorumda hitap, terimler (panel `app/lib/i18n/<dil>.ts`'ten), demo eşlemesi
  ve kısaltmalar yazılı. Metinde ülke adı yok (yalnız yorum tarihlerinde yorumların gerçek kaynağı). Hitap panel ve blok json'larıyla aynı:
  da/nb/sv **"du"**, fi **"sinä"**, zh **"您"**. Kapıda ödeme terimi: da **"efterkrav"** ("efterkravsgebyr", checkout metinde
  "Shopify-checkout", demoda blok gibi "kassen"), fi **"postiennakko"** ("postiennakkomaksu", "kassa", "kiitossivu"), nb **"betaling ved
  levering"** / kısa **"oppkrav"** ("oppkravsgebyr", "kasse", "takkeside"), sv **"postförskott"** / "betalning vid leverans"
  ("postförskottsavgift", "kassa", "tacksida", upsell → "merförsäljning"), zh-CN **"货到付款"** ("货到付款手续费", "结账", "套装", "后台"),
  zh-TW **"貨到付款"** ("貨到付款手續費", "結帳", "組合", "後台"; Tayvan terimleri, yalnız karakter dönüşümü değil). Kuzey ülkelerinde
  kapıda ödeme nadir: metinde "yaygın / popüler" iddiası yok. Dil adı seçicide "Dansk", "Suomi", "Norsk", "Svenska", "简体中文", "繁體中文"
  (blok dil listesinde bu diller zaten vardı: "Svenska", "Dansk", "Norsk", "Suomi", "中文" — liste değişmedi). Plan fiyatları öbür diller
  gibi `$7.50`.
  **`faq.a4`'te yerel yöntem adı (06.12.2026):** HU/HR gibi "manuel "Cash on Delivery (COD)" yöntemini açarsınız ya da Codship'in de
  tanıdığı «…» adlı manuel yöntem oluşturursunuz". Adlar yalnız tanıma listesinden (`app/lib/cod-fee.ts` `COD_ANAHTARLARI` /
  `HAM_ANAHTARLAR`, `extensions/cod-limit` aynı; commit 9837a3d, sürüm 102 ile yayında): da »Efterkrav« / »Betaling ved levering«,
  fi ”Postiennakko” / ”Maksu toimituksen yhteydessä”, nb «Oppkrav» / «Betaling ved levering», sv ”Postförskott” / ”Betalning vid
  leverans”, zh-CN “货到付款”, zh-TW「貨到付款」/「取貨付款」. Ad eklerken önce listede olduğunu doğrula.
  **Demo telefonu** gerçek bloğun `extensions/cod-form/locales/<dil>.json` ve `extensions/cod-thankyou/locales/<dil>.json` metinleri (05.12
  hâli; bu dosyalar **değiştirilmedi**). Rozetler `label_save` ile birebir (json'daki düz boşlukla): da/nb "Spar 10 %", fi "Säästä 10 %",
  sv "Spara 10 %", zh "省 10%" (18/20 aynı kalıp). `paket_saved` altı dilde de yazı önde ("Spar …", "Säästä …", "省 …") → `.d-kazan .kz`
  `order:-1` listesine da, fi, nb, sv, zh-CN, zh-TW eklendi. **Yalnız sitede kısaltılanlar** (05.12 ölçümü): fi upsell ürünü
  "Bambulusikat" ("Bambulusikkasetti" tek sözcük 92 px'lik ad sütununa sığmıyor, rozete biniyordu); nb tasarruf satırı
  "Din samlede fordel: …" (paket_summary "… på denne bestillingen: …"; ürün sahnesi 9–10 px taşıyordu) ve ek ürün "Legg til et pleiesett"
  (iki satıra iniyordu); sv tasarruf satırı "Din totala fördel: …" (iki satırdı, sahnede 2 px pay kalıyordu). Fince `hero.h1` uzun bileşik
  sözcük yüzünden ("postiennakkoasiakkaalta") 320/375 px'te hero sütununu ekrandan taşırıyordu → "Isompia tilauksia jokaiselta
  asiakkaalta, joka maksaa postiennakolla.". Çincede hediye çubuğu bloğun `gift_bar` kalıbı aynen ("再买 ¥331 即可免费获得 帆布袋", hediye
  adından önceki boşluk blokta da var). Bu json'lar değişirse demo metinlerini yeniden eşitle; metin uzatırsan 320/375 px'te yeniden ölç.
  **Demo tutarları:** da DKK — `Intl.NumberFormat("da-DK")` rakamı (nokta binlik ayırıcı, ondalıksız) + bölünmez boşluk + "kr." (499 kr.,
  1.046 kr.; da-DK para biçimi); 1 adet 499, 2 adet 998 → 898 (%10), 3 adet 1.497 × 0,82 = 1.227,54 → 1.228 (%18), ek ürün 69, upsell
  99 → 79 (%20), efterkravsgebyr 29, hediye eşiği 950 kr. (başta "451 kr."), ödenecek 1.075 kr.; sayfada `bicimDA`, üreticide `DA_SAYI`.
  fi EUR — İngilizceyle aynı rakamlar (69,99 €; fi-FI para biçimi), hediye eşiği 130 €. nb NOK ve sv SEK — `Intl.NumberFormat("nb-NO" /
  "sv-SE")` rakamı (bölünmez boşluk binlik ayırıcı, ondalıksız) + bölünmez boşluk + "kr" **sonda** (iki dilin Intl para biçimi de sonda yazar;
  699 kr, 1 476 kr): nb 1 adet 699, 2 adet 1 398 → 1 258, 3 adet 2 097 → 1 720, ek ürün 99, upsell 149 → 119, oppkravsgebyr 49, hediye eşiği
  1 300 kr (başta "601 kr"), ödenecek 1 525 kr; sv 1 adet 649, 2 adet 1 298 → 1 168, 3 adet 1 947 → 1 597, ek ürün 99, upsell 149 → 119,
  postförskottsavgift 49, hediye eşiği 1 200 kr (başta "551 kr"), ödenecek 1 435 kr. zh-CN **CNY** — "¥" önde, boşluksuz, ondalıksız, virgül
  binlik ayırıcı (¥349; rakam kısmı `Intl.NumberFormat("zh-CN")`); 1 adet 349, 2 adet 698 → 628, 3 adet 1,047 → 859, ek ürün 69, upsell
  99 → 79, 货到付款手续费 10, hediye eşiği ¥680 (başta "¥331"), ödenecek ¥786. **Neden CNY:** Çin anakarası Shopify'ı doğrudan
  kullanmıyor, Basitleştirilmiş Çince okuyan satıcıların bir kısmı Singapur/Malezya'da; yine de sayfa bir ülkeye değil yazıya hitap ediyor
  ve okurun ilk tanıdığı birim ¥ (SGD/MYR'ye göre); Malayca sayfası zaten MYR gösteriyor. zh-TW **TWD** — "NT$" önde, boşluksuz, ondalıksız,
  virgül binlik ayırıcı (NT$1,490; Tayvan mağazalarındaki yazım, rakam kısmı `Intl.NumberFormat("zh-TW")`); 1 adet 1,490, 2 adet 2,980 →
  2,682, 3 adet 4,470 → 3,665, ek ürün 290, upsell 390 → 312, 貨到付款手續費 30, hediye eşiği NT$2,800 (başta "NT$1,310"), ödenecek
  NT$3,314. Sayfada `TUTAR.<dil>` + `HEDIYE.<dil>.esik`, üreticide `<DİL>_SAYI`; birini değiştirirsen öbürünü ve sözlükteki
  `demo.hediye`'yi de değiştir. **On binin yazımı (nokta, virgül, boşluk ya da bölünmez boşlukla) hiçbir tutarda ve sözlükte yok** — 13 tutar
  + 6 ara toplam durumu + hediye kalanları + tasarruf satırları sayfada betikle tarandı; 37 HTML dosyasında da yok. Yüzde: da/fi/nb/sv
  "25 %" (bölünmez boşluk, sayaçta da), zh "25%".
  **Çince yazı** (CSS'te `html:lang(zh)`, `html:lang(zh-CN)`, `html:lang(zh-TW)` kuralları, ayrıntı yorumda): yazı tipi yalnız sistemden,
  Basit ve Geleneksel yığın ayrı (zh-CN: PingFang SC, Hiragino Sans GB, Microsoft YaHei, Noto Sans SC / Noto Sans CJK SC; zh-TW: PingFang TC,
  Microsoft JhengHei, Noto Sans TC / Noto Sans CJK TC; Latin harf/rakam önce gelen -apple-system / Segoe UI ile). Satır kırma JA ile aynı
  ilke: `line-break: strict` (，。、：？！ ve kapanış ayraçları satır başına düşmez), `word-break: keep-all` **kullanılmaz**,
  `word-break: auto-phrase` eklenmedi (Chrome'da yalnız Japoncada çalışıyor). JA'dan fazlası: başlık, düğme, SSS sorusu ve rakam kutusunda
  `text-wrap: balance`, gövdede `text-wrap: pretty` — bunlarsız 320/375 px'te 10–13 öğede satır sonunda tek karakter kalıyordu ("…带来收|款",
  "免费安|装" düğmesi); şimdi yalnız `rev.note`'ta 375 px'te "（土耳其|语）。" kalıyor. Başlıklarda satır yüksekliği 1.35, harf aralığı 0;
  sekme/dönem düğmeleri `font-family:inherit`. `faq.eyebrow` "FAQ" (başlık "常见问题"/"常見問題" ile aynı olmasın diye, JA/KO gibi).
  Görseller `gorsel/da/`, `gorsel/fi/`, `gorsel/nb/`, `gorsel/sv/`, `gorsel/zh-cn/`, `gorsel/zh-tw/` (RU/HU ile aynı dosya adları; **başka
  ajan üretiyor**, bu iş üretmedi — klasörler gelene kadar o sayfalarda dile özel görseller açılmaz).
  **Dil sayıları (05.12.2026):** blok ve teşekkür sayfası **36** dil (`extensions/cod-form/locales` ve `extensions/cod-thankyou/locales`,
  `.schema.json` hariç), panel **36** dil (`app/lib/i18n/index.ts` `LOCALES`) — kodda sayıldı; altı dil panelde ve blokta zaten vardı,
  sayaçlar/şerit/`dash.sub`/`int.lang`/`faq.a8` zaten 36 diyordu (değişmedi). Sitede sayfa dili 30 → 36. Var olan 30 sözlüğün
  `int.lang` / `faq.a8` "örneğin …" listelerine bu altı dil **eklenmedi** (o listeler her turda yeni eklenen blok dillerini sayıyordu; bu
  altısı blokta eskiden beri var, blok dil listesinde de duruyor); yeni altı sözlükte kendi dili listenin başında ("bl.a. dansk", "mm. suomi",
  "blant dem norsk", "bland annat svenska", "包括简体和繁体中文").
  Ölçüm (05.12.2026, başsız Chrome, kendi açıp kapattığı; geçici profil iş bitince silindi): demo telefonu **36 sayfa × 320/375/1280 px ×
  7 durum temiz (756/756**; kırpılan metin yok, rozet metne binmiyor, yatay taşma yok). Ürün sahnesinde boş pay en sıkışıkta fi/nb/sv 14–18 px,
  da/zh 25–31; 1 adette 34–55 px; kasa 83–120; teşekkür 158–223; upsell penceresi altı 14–16 px; tasarruf satırı altı dilde tek satır, hediye
  çubuğu fi'de 1 adet / 2 adet durumunda iki satır (sığıyor), öbürlerinde tek satır. Üst bar 300–1400 px 1 px adımla 36 sayfada (36 dilli
  seçiciyle) taşma/binme/yatay kaydırma yok (36/36; altı yeni dilde menü/düğme/hap metinleri de 300–1400 px'te tek satır). Sayfa geneli 36 sayfa × 3 genişlikte yatay kaydırma yok; kayan şerit/sekme şeridi ve süsler dışında ekrandan taşan
  metin yok (108/108). Çince satır kırma: zh-cn / zh-tw × 3 genişlikte satır başında yasak noktalama yok. Tarayıcı dili da-DK, da, fi-FI,
  nb-NO, no, nn-NO, sv-SE, sv-FI → kendi dili; fil-PH (Filipince) → İngilizce; zh-CN, zh-Hans-CN, zh-SG, yalın zh → zh-cn; zh-TW, zh-HK,
  zh-MO, zh-Hant-TW → zh-tw; en-US → İngilizce; ja-JP, he-IL değişmedi. Kökte en → zh-tw (NT$1,490, gorsel/zh-tw/, ?locale=zh-TW, başlık,
  şerit "36 種語言") → da (499 kr.) → he (rtl, ₪149) → fi → nb → sv → zh-cn (¥349) → en geçişi doğru.
- **Demo rozetleri = bloğun `label_save`'i** (05.12.2026): kart rozetleri (`demo.r1`/`demo.r2`, 10% / 18%) ve upsell penceresi rozeti
  (`demo.upR`, 20%; gerçek blokta da pencere rozeti `label_save` — `cod-upsell.liquid` "save") her dilde
  `extensions/cod-form/locales/<dil>.json` → `label_save`'in `[percent]` doldurulmuş hâli, boşluk dahil birebir (fr/de/cs/es json'da düz
  boşluk). Değişenler: en "Save 20%", it "Risparmi il 10/18/20%", ro "Reducere 10/18/20%", upsell rozeti es/fr/de/pl/pt-br/pt-pt/nl/cs/vi/th/ar/el; bg baştan "Спестете 10/18/20%"; ur baştan "10/18/20% کی بچت".
  Uzun rozet ürün adına binmesin diye `.d-urun .d-rozet` artık bloktaki `.cod-up__badge` gibi akışta (sağda, `flex:none`), ad sütunu
  `flex:1` ve gerekirse alt satıra iner, fiyatlar `inline-block` (eski fiyat sığmazsa alt satır); `.d-rozet` `white-space:nowrap`.
  Ölçüm: 18 sayfa × 320/375/1280 × 7 durum temiz (378/378), pencere altı 14–16 px. Denetim: her sözlükte r1/r2/upR =
  label_save.replace("[percent]", "10"/"18"/"20"). json değişirse burayı da eşitle.
- Anahtarların tamamının Türkçesi var mı (boş dizi basmalı):
  ```
  node -e 'const s=require("fs").readFileSync("site/index.html","utf8");const k=[...s.matchAll(/data-(?:t|alt)="([^"]+)"/g)].map(m=>m[1]);const tr=s.slice(s.indexOf("const TR = {"),s.indexOf("const SERIT_EN"));const e=new Set([...tr.matchAll(/"([a-z]+\.[A-Za-z0-9]+)"\s*:/g)].map(m=>m[1]));console.log([...new Set(k)].filter(x=>!e.has(x)))'
  ```
  İspanyolca için aynı denetim (boş dizi basmalı):
  ```
  node -e 'const s=require("fs").readFileSync("site/index.html","utf8");const k=[...s.matchAll(/data-(?:t|alt)="([^"]+)"/g)].map(m=>m[1]);const i=s.indexOf("const ES = {");const es=s.slice(i,s.indexOf("\n};\n",i));const e=new Set([...es.matchAll(/"([a-z]+\.[A-Za-z0-9]+)"\s*:/g)].map(m=>m[1]));console.log([...new Set(k)].filter(x=>!e.has(x)))'
  ```
  Üretici de eksik anahtarda durur (hangi dilde hangi anahtar eksik, yazar).
- Kök sayfada açılış dili: ziyaretçinin önceki seçimi (`localStorage` `codship-dil`, yalnız
  dil seçiciden dil seçince yazılır), yoksa tarayıcı dili `tr` ile başlıyorsa Türkçe, `es` ile
  başlıyorsa İspanyolca, `fr` ile başlıyorsa Fransızca, `it` ile başlıyorsa İtalyanca, `de` ile başlıyorsa Almanca, `pl` ile
  başlıyorsa Lehçe, `pt-PT` ise Avrupa Portekizcesi, öbür `pt` (`pt`, `pt-BR` …) Brezilya Portekizcesi, `nl` ile
  başlıyorsa (`nl-NL`, `nl-BE`) Felemenkçe, `cs` ile başlıyorsa Çekçe, `vi` ile başlıyorsa Vietnamca, `th` ile başlıyorsa Tayca, `ja` ile başlıyorsa Japonca, `ko` ile başlıyorsa Korece, `ar` ile başlıyorsa Arapça, `ro` ile başlıyorsa (`ro-RO`, `ro-MD`) Romence, `el` ile başlıyorsa (`el-GR`, `el-CY`) Yunanca, `bg` ile başlıyorsa (`bg-BG`) Bulgarca, `ur` ile başlıyorsa (`ur-PK`, `ur-IN`) Urduca, `hi` ile başlıyorsa (`hi-IN`) Hintçe, `id` ile başlıyorsa (`id-ID`; eski Android kodu `in` / `in-ID` de) Endonezce, `ms` ile başlıyorsa (`ms-MY`, `ms-BN`, `ms-SG`) Malayca, `ru` ile başlıyorsa (`ru-RU`, `ru-KZ`, `ru-BY` …) Rusça, `hu` ile Macarca, `hr` ile Hırvatça, `sk` ile Slovakça, `sl` ile Slovence, `lt` ile Litvanca, `he` ile başlıyorsa (`he-IL`; eski kod `iw` / `iw-IL` de) İbranice, `da` ise Danca, `fi` ise Fince (Filipince `fil` hariç), `nb` / `no` / `nn` ise Norveççe (Bokmål), `sv` ise İsveççe, `zh-Hant` / `zh-TW` / `zh-HK` / `zh-MO` ise Geleneksel Çince, öbür `zh` (`zh-Hans`, `zh-CN`, `zh-SG`, `zh-MY`, yalın `zh`) Basitleştirilmiş Çince, değilse İngilizce.
  `tr/`, `es/`, `fr/`, `it/`, `de/`, `pl/`, `pt-br/`, `pt-pt/`, `nl/`, `cs/`, `vi/`, `th/`, `ja/`, `ko/`, `ar/`, `ro/`, `el/`, `bg/`, `ur/`, `hi/`, `id/`, `ms/`, `ru/`, `hu/`, `hr/`, `sk/`, `sl/`, `lt/`, `he/`, `da/`, `fi/`, `nb/`, `sv/`, `zh-cn/` ve `zh-tw/` adresleri her zaman kendi dilinde açılır.
- **Dil seçici açılır liste** (01.12.2026; dokuz düğme 320/375 px'e sığmıyordu): görünen hap küre simgesi + seçili dilin
  kısa kodu (TR, EN … PL, PT-BR, PT-PT, NL, CS, VI, TH, JA, KO, AR, RO, EL, BG, UR, HI, ID, MS, RU, HU, HR, SK, SL, LT, HE, DA, FI, NB, SV, ZH-CN, ZH-TW) + ok; üstünde görünmez yerel `<select id="dil-sec">` durur, tıklama/dokunma/klavye
  doğrudan ona gider, liste tarayıcının ve telefonun kendi menüsüyle açılır ve dil adlarını kendi dillerinde tam yazar
  ("Português (Brasil)", "Português (Portugal)", "Nederlands", "Čeština", "Tiếng Việt", "ไทย", "日本語", "한국어", "العربية", "Română", "Ελληνικά", "Български", "اردو", "हिन्दी", "Bahasa Indonesia", "Bahasa Melayu", "Русский", "Magyar", "Hrvatski", "Slovenčina", "Slovenščina", "Lietuvių", "עברית", "Dansk", "Suomi", "Norsk", "Svenska", "简体中文", "繁體中文"; 36 dilde liste yine tarayıcının/telefonun kendi menüsü, uzun listeyi kendisi kaydırır). Tab ile odaklanır (yeşil odak halkası), ok tuşlarıyla dil değişir.
  Otuz altı sayfada aynı; üretici o dilin `<option>`'ına `selected`, haptaki koda o dili yazar. Yeni dil eklerken yalnız bir
  `<option>` eklenir. On dilde (NL dahil, 01.12.2026) on sayfada 300–1400 px arası 1 px adımla ölçüldü (CS, VI, TH, JA, KO, AR, RO, EL, BG, UR, HI, ID, MS, RU, HU, HR, SK, SL, LT ve HE sayfaları da aynı aralıkta ölçüldü; 05.12.2026 otuz sayfa 30 dilli seçiciyle, sonra otuz altı sayfa 36 dilli seçiciyle yeniden; DA, FI, NB, SV, ZH-CN, ZH-TW dahil): bar taşmıyor, öğeler üst üste binmiyor, yatay
  kaydırma yok (CSS kuralları: menü 980 px altında gizli, "Install free" 540 px altında gizli, 480/412 px'te bar sıkışık).
- `<head>`: otuz altı sayfada `canonical` (kendi adresi) ve `hreflang` en / tr / es / fr / it / de / pl / pt-BR / pt-PT / nl / cs / vi / th / ja / ko / ar / ro / el / bg / ur / hi / id / ms / ru / hu / hr / sk / sl / lt / he / da / fi / nb / sv / zh-CN / zh-TW /
  x-default=en; `og:locale` sayfanın dili, öbürleri `og:locale:alternate` (pt_BR, pt_PT, nl_NL, cs_CZ, vi_VN, th_TH, ja_JP, ko_KR, ar_AR — Facebook'un Arapça kodu; ülkeli ar_EG listesinde yok, ro_RO, el_GR, bg_BG, ur_PK, hi_IN, id_ID, ms_MY, ru_RU, hu_HU, hr_HR, sk_SK, sl_SI, lt_LT, he_IL, da_DK, fi_FI, nb_NO, sv_SE, zh_CN, zh_TW). Türkçe, İspanyolca, Fransızca,
  İtalyanca, Almanca, Lehçe, iki Portekizce, Felemenkçe, Çekçe, Vietnamca, Tayca, Japonca, Korece, Arapça, Romence, Yunanca, Bulgarca, Urduca, Hintçe, Endonezce, Malayca, Rusça, Macarca, Hırvatça, Slovakça, Slovence, Litvanca, İbranice, Danca, Fince, Norveççe, İsveççe ve iki Çince
  `title`/`description`/`og` metinleri üreticideki (`scripts/site-dil-sayfa.mjs`) `DILLER.*.META`'da.
- Dili değişen başka şeyler: App Store bağlantıları (`a.magaza`, `a.magaza-yorum`;
  Türkçede `?locale=tr`, İspanyolcada `?locale=es`, Fransızcada `?locale=fr`, İtalyancada `?locale=it`, Almancada `?locale=de`, Lehçede `?locale=pl`, Portekizcede `?locale=pt-BR` / `?locale=pt-PT`, Felemenkçede `?locale=nl`, Çekçede `?locale=cs`, Vietnamcada `?locale=vi`, Taycada `?locale=th`, Japoncada `?locale=ja`, Korecede `?locale=ko`, Arapçada `?locale=ar`, Romencede `?locale=ro`, Yunancada `?locale=el`, Bulgarcada `?locale=bg`, Urducada `?locale=ur`, Hintçede `?locale=hi`, Endonezcede `?locale=id`, Malaycada `?locale=ms`, Rusçada `?locale=ru`, Macarcada `?locale=hu`, Hırvatçada `?locale=hr`, Slovakçada `?locale=sk`, Slovencede `?locale=sl`, Litvancada `?locale=lt`, İbranicede `?locale=he`, Dancada `?locale=da`, Fincede `?locale=fi`, Norveççede `?locale=nb`, İsveççede `?locale=sv`, Çincede `?locale=zh-CN` / `?locale=zh-TW`), demo tutarları
  (`TUTAR`: Türkçede ₺ ve virgül, İngilizcede $, İspanyolca, Fransızca, İtalyanca, Almanca ve PT-PT'de €, Felemenkçede € önde (€ 69,99), Lehçede zł, Çekçede Kč (69,99 Kč), PT-BR'de R$, Vietnamcada ₫ ve kendi rakamları (350.000 ₫), Taycada ฿ önde ve kendi rakamları (฿1,350), Japoncada ¥ önde ve kendi rakamları (¥4,980), Korecede ₩ önde ve kendi rakamları (₩49,000), Arapçada EGP, Batı rakamı, ج.م. sonda (1,490 ج.م.), Romencede RON, "lei" sonda (149,90 lei), Yunancada ve Bulgarcada €, İngilizceyle aynı rakamlar, virgül ve sonda bölünmez boşlukla (69,99 €), Urducada PKR, "Rs" önde, bölünmez boşluk, Batı rakamı, ondalıksız ve kendi rakamları (Rs 2,499), Hintçede INR, "₹" önde, boşluksuz, Batı rakamı, ondalıksız ve kendi rakamları (₹1,499), Endonezcede IDR, "Rp" önde, boşluksuz, nokta binlik ayırıcı, ondalıksız ve kendi rakamları (Rp149.000), Malaycada MYR, "RM" önde, boşluksuz, nokta ondalık ve kendi rakamları (RM49.90), Rusçada KZT, ru-KZ rakamı (bölünmez boşluk binlik ayırıcı, ondalıksız), "₸" sonda ve bölünmez boşlukla, kendi rakamları (16 990 ₸), Macarcada HUF, hu-HU rakamı, "Ft" sonda ve bölünmez boşlukla, kendi rakamları (14 990 Ft; 4 hane gruplanmaz: 2990 Ft), Hırvatçada, Slovakçada, Slovencede ve Litvancada €, İngilizceyle aynı rakamlar (69,99 €), İbranicede ILS, "₪" önde, boşluksuz, ondalıksız, kendi rakamları (₪149), Dancada DKK, da-DK rakamı, "kr." sonda ve bölünmez boşlukla, kendi rakamları (499 kr., 1.046 kr.), Fincede €, İngilizceyle aynı rakamlar (69,99 €), Norveççede NOK ve İsveççede SEK, "kr" sonda ve bölünmez boşlukla, kendi rakamları (699 kr / 649 kr), Basitleştirilmiş Çincede CNY, "¥" önde, boşluksuz (¥349), Geleneksel Çincede TWD, "NT$" önde, boşluksuz (NT$1,490)), şerit (`SERIT_EN` / `TR.serit` /
  `ES.serit` / `FR.serit` / `IT.serit` / `DE.serit` / `PL.serit` / `PT_BR.serit` / `PT_PT.serit` / `NL.serit` / `CS.serit` / `VI.serit` / `TH.serit` / `JA.serit` / `KO.serit` / `AR.serit` / `RO.serit` / `EL.serit` / `BG.serit` / `UR.serit` / `HI.serit` / `ID.serit` / `MS.serit` / `RU.serit` / `HU.serit` / `HR.serit` / `SK.serit` / `SL.serit` / `LT.serit` / `HE.serit` / `DA.serit` / `FI.serit` / `NB.serit` / `SV.serit` / `ZH_CN.serit` / `ZH_TW.serit`), yüzde yazımı (25% / %25 / 25 % / 25 % bölünmez boşlukla / İtalyancada
  25% / Almancada 25 % bölünmez boşlukla / Lehçede, Portekizcede, Felemenkçede, Vietnamcada, Taycada, Japoncada, Korecede, Arapçada, Romencede, Yunancada, Bulgarcada, Urducada, Hintçede, Endonezcede, Malaycada, Rusçada, Macarcada, İbranicede ve Çincede 25% / Çekçede, Hırvatçada, Slovakçada, Slovencede, Litvancada, Dancada, Fincede, Norveççede ve İsveççede 25 % bölünmez boşlukla).
- Yorum metinleri (`<p lang="tr">`) `data-t` taşımaz: her dilde olduğu gibi (Türkçe) kalır.

**Görseller de dile göre değişir.** `<img data-gorsel="s-blok.webp" data-alt="alt.blok">`:
dil değişince `src` `gorsel/` ↔ `gorsel/tr/` ↔ `gorsel/es/` ↔ `gorsel/fr/` ↔ `gorsel/it/` ↔ `gorsel/de/` ↔ `gorsel/pl/` ↔ `gorsel/pt-br/` ↔ `gorsel/pt-pt/` ↔ `gorsel/nl/` ↔ `gorsel/cs/` ↔ `gorsel/vi/` ↔ `gorsel/th/` ↔ `gorsel/ja/` ↔ `gorsel/ko/` ↔ `gorsel/ar/` ↔ `gorsel/ro/` ↔ `gorsel/el/` ↔ `gorsel/bg/` ↔ `gorsel/ur/` ↔ `gorsel/hi/` ↔ `gorsel/id/` ↔ `gorsel/ms/` ↔ `gorsel/ru/` ↔ `gorsel/hu/` ↔ `gorsel/hr/` ↔ `gorsel/sk/` ↔ `gorsel/sl/` ↔ `gorsel/lt/` ↔ `gorsel/he/` ↔ `gorsel/da/` ↔ `gorsel/fi/` ↔ `gorsel/nb/` ↔ `gorsel/sv/` ↔ `gorsel/zh-cn/` ↔ `gorsel/zh-tw/`
arasında, `alt` sözlükten değişir. Görsel eklersen **otuz altı klasörde de** aynı dosya adı bulunmalı.

| Dosya (`s-*.webp`) | Kaynak (`docs/app-store-gorseller/yeni-2026-11-22/kaynak/`) |
|---|---|
| s-blok | blok-{tr,en,es}-secili.png (620 genişlik) |
| s-upsell, s-hediye | upsell-pencere-*, hediye-* |
| s-tesekkur | tesekkur-teklif-* |
| s-ucret, s-ucret-onizleme | ucret-*, ucret-onizleme-* |
| s-kurallar, s-kaynaklar | kurallar-*, kaynaklar-* |
| s-analitik | analitik-* (üstten 1400 px kırpıldı) |
| s-abtest, s-pano | abtest-*, pano-* |
| s-whatsapp | whatsapp-* |
| og-kapak.jpg | ../{tr,en,es}-0-kapak.png |

Dönüştürme: `cwebp -q 82 -m 6 -resize GENISLIK 0`. Panel ekranlarındaki rakamlar örnek veridir
(App Store görsel takımıyla aynı); sayfa metninde kullanım rakamı yok.

Eski görseller (`00-kapak.png`, `01-blok.png`, `03-teklif.png`, `04-kasa.png`, `05-dil.png`,
iki klasörde de) artık sayfada kullanılmıyor; silinmedi.

## Bölümler ve hareketler

1. **Hero** — solda başlık, App Store rozeti (puan ve değerlendirme sayısı App Store'dan),
   iki CTA; sağda **canlı demo telefonu** (aşağıda).
2. **Şerit** — özellik adları kayar (saf CSS), üstüne gelince durur.
3. **Gerçekler** — sayaçlar: 26 (blok dili, `extensions/cod-form/locales`), 26 (panel dili,
   `app/lib/i18n`), 60 (ücretsiz plan, `PLAN_ORDER_QUOTA`), %25 (yıllık indirim). Kullanım rakamı değil.
4. **Nasıl çalışır** — 3 adım; bağlayıcı çizgi görününce çizilir (telefonda dikey).
5. **Özellik vitrini** — 7 sekme, her birinde gerçek ekran (tarayıcı/telefon çerçevesi CSS).
   Görünür olunca kendiliğinden ilerler (sekmenin altında dolan çubuk), üstüne gelince durur,
   tıklanınca otomatik geçiş kapanır, ok tuşlarıyla gezilir. Uzun ekranlar çerçevede yavaşça kayar.
6. **Panel** — eğik (3B) panel görüntüsü kaydırınca düzleşir + A/B testi kartı; altında 3 kart.
7. **Entegrasyonlar** — yalnız gerçekten olanlar: tema düzenleyici (uygulama bloğu), Shopify
   ödeme sayfası (kurallar: `extensions/cod-limit`), teşekkür sayfası (`extensions/cod-thankyou`),
   Meta ve TikTok sunucu olayları (`app/lib/capi.server.ts`, Growth), WhatsApp. Marka logosu yok.
8. **Yorumlar** — App Store'daki yorumların tamamı (aşağıda).
9. **Fiyat** — aylık/yıllık düğmesi (kayan seçici). Kaynak `docs/app-store-tr.md` + `app/lib/plan.ts`.
   Ücretsiz deneme yok (K-267); SSS'de de böyle yazıyor.
10. **SSS**, **kapanış CTA**, alt bilgi.

Belirme animasyonları `IntersectionObserver` ile. `prefers-reduced-motion: reduce` diyen
ziyaretçide **hepsi kapanır**: demo telefonu okunur bir karede (2 adet + ek ürün seçili) durur,
sekmeler kendiliğinden geçmez. JavaScript kapalıysa `<noscript>` içeriği görünür kılar.
Üst barda kaydırma ilerleme çizgisi var.

## Hero'daki demo telefonu

Görsel değil, **canlı HTML** — dil seçici telefonun içini de çevirir. Yazılar gerçek blok ve
teşekkür sayfası metinleri (`extensions/cod-form/locales/*.json`, `extensions/cod-thankyou/locales/*.json`).
Akış (`kareler` dizisi, ~20 sn döngü): kampanya geri sayımı → 2 adet kartı seçilir (ara toplam
sayarak artar, tasarruf özeti açılır) → ek ürün işaretlenir (sepet tutarına göre hediye çubuğu
dolar) → "Continue to checkout / Sipariş Ver" → upsell penceresi (geri sayım akar) → "Yes, add it"
→ **Shopify ödeme sayfası** (müşteri bilgisi alanları bilerek boş çubuk: o form Shopify'ın, K-242)
→ kapıda ödeme seçilir → teşekkür sayfası (kapıda ödeme ücreti + WhatsApp onay düğmesi).
Telefon ekranda değilken ya da sekme gizliyken durur. Telefonun çevresindeki etiketler ve alttaki
adım çubuğu o anki adımda yanar (etiketler 1100 px altında gizli).

## Yorumlar bölümü (AÇIK, 24.11.2026)

Shopify App Store'daki yorumların **tamamı** (3 adet, hepsi 5 yıldız): Kupart (Türkiye, 16 Kasım 2026),
Dua Hanem (Birleşik Krallık, 14 Kasım 2026), SenTasarla (Türkiye, 16 Kasım 2026). Metinler
`apps.shopify.com/codship-cod-form-upsells/reviews?locale=tr` sayfasından **olduğu gibi** alındı
(yazım hataları dahil; kırpma, düzeltme, çeviri yok). İngilizce sayfada da Türkçe asıllarıyla
durur, altında "Türkçe yazıldı" notu var.

Yeni yorum gelince: aynı `<article class="yorum">` kalıbıyla ekle, hero rozetindeki ve bölüm
başlığındaki "5.0 · 3 reviews" sayısını (EN HTML + TR sözlük: `hero.rating`, `rev.score`) güncelle,
`tr/`, `es/`, `fr/`, `it/`, `de/`, `pl/`, `pt-br/`, `pt-pt/`, `nl/`, `cs/`, `vi/`, `th/`, `ja/`, `ko/`, `ar/`, `ro/`, `el/`, `bg/`, `ur/`, `hi/`, `id/`, `ms/`, `ru/`, `hu/`, `hr/`, `sk/`, `sl/`, `lt/`, `he/`, `da/`, `fi/`, `nb/`, `sv/`, `zh-cn/` ve `zh-tw/` sayfalarını yeniden üret (ES, FR, IT, DE, PL, PT_BR, PT_PT, NL, CS, VI, TH, JA, KO, AR, RO, EL, BG, UR, HI, ID, MS, RU, HU, HR, SK, SL, LT, HE, DA, FI, NB, SV, ZH_CN ve ZH_TW sözlüklerinde de `hero.rating`, `rev.score`). Built for Shopify rozeti **yok**; koyma.

## Bağlantılar

| Yer | Adres |
|---|---|
| Kurulum düğmeleri | `https://apps.shopify.com/codship-cod-form-upsells` (TR: `?locale=tr`, ES: `?locale=es`, FR: `?locale=fr`, IT: `?locale=it`, DE: `?locale=de`, PL: `?locale=pl`, PT-BR: `?locale=pt-BR`, PT-PT: `?locale=pt-PT`, NL: `?locale=nl`, CS: `?locale=cs`, VI: `?locale=vi`, TH: `?locale=th`, JA: `?locale=ja`, KO: `?locale=ko`, AR: `?locale=ar`, RO: `?locale=ro`, EL: `?locale=el`, BG: `?locale=bg`, UR: `?locale=ur`, HI: `?locale=hi`, ID: `?locale=id`, MS: `?locale=ms`, RU: `?locale=ru`, HU: `?locale=hu`, HR: `?locale=hr`, SK: `?locale=sk`, SL: `?locale=sl`, LT: `?locale=lt`, HE: `?locale=he`, DA: `?locale=da`, FI: `?locale=fi`, NB: `?locale=nb`, SV: `?locale=sv`, ZH-CN: `?locale=zh-CN`, ZH-TW: `?locale=zh-TW`) |
| Yorum bağlantıları | `…/codship-cod-form-upsells/reviews` (TR: `?locale=tr`, ES: `?locale=es`, FR: `?locale=fr`, IT: `?locale=it`, DE: `?locale=de`, PL: `?locale=pl`, PT-BR: `?locale=pt-BR`, PT-PT: `?locale=pt-PT`, NL: `?locale=nl`, CS: `?locale=cs`, VI: `?locale=vi`, TH: `?locale=th`, JA: `?locale=ja`, KO: `?locale=ko`, AR: `?locale=ar`, RO: `?locale=ro`, EL: `?locale=el`, BG: `?locale=bg`, UR: `?locale=ur`, HI: `?locale=hi`, ID: `?locale=id`, MS: `?locale=ms`, RU: `?locale=ru`, HU: `?locale=hu`, HR: `?locale=hr`, SK: `?locale=sk`, SL: `?locale=sl`, LT: `?locale=lt`, HE: `?locale=he`, DA: `?locale=da`, FI: `?locale=fi`, NB: `?locale=nb`, SV: `?locale=sv`, ZH-CN: `?locale=zh-CN`, ZH-TW: `?locale=zh-TW`) |
| Yasal | `https://app.cod-ship.com/{gizlilik,dpa,veri-isleme,veri-talebi}` (24.11'de 200) |

App Store'daki demo mağaza bağlantısı süreli şifre-atlama jetonu taşıdığı için siteye konmadı.

## Yerelde bakmak

```
cd site && python3 -m http.server 8765
```

Sonra `http://127.0.0.1:8765/`, `/tr/`, `/es/`, `/fr/`, `/it/`, `/de/`, `/pl/`, `/pt-br/`, `/pt-pt/`, `/nl/`, `/cs/`, `/vi/`, `/th/`, `/ja/`, `/ko/`, `/ar/`, `/ro/`, `/el/`, `/bg/`, `/ur/`, `/hi/`, `/id/`, `/ms/` ve `/ru/`. `file://` ile açma (göreli yollar).
Önizleme görüntüleri: `docs/site-yeni-onizleme/`.

## Neden Remix uygulamasının içinde değil

Uygulama (`app/`) Shopify incelemesine girer. Tanıtım sayfasının her değişikliği uygulamanın yeni
sürümünü gerektirmesin diye ayrı tutuldu.

## Yayına alırken

Statik barındırmanın herhangi biri yeter. `tr/`, `es/`, `fr/`, `it/`, `de/`, `pl/`, `pt-br/`, `pt-pt/`, `nl/`, `cs/`, `vi/`, `th/`, `ja/`, `ko/`, `ar/`, `ro/`, `el/`, `bg/`, `ur/`, `hi/`, `id/`, `ms/` ve `ru/` klasörleri (ve `gorsel/fr/`, `gorsel/it/`, `gorsel/de/`, `gorsel/pl/`, `gorsel/pt-br/`, `gorsel/pt-pt/`, `gorsel/nl/`, `gorsel/cs/`, `gorsel/vi/`, `gorsel/th/`, `gorsel/ja/`, `gorsel/ko/`, `gorsel/ar/`, `gorsel/ro/`, `gorsel/el/`, `gorsel/bg/`, `gorsel/ur/`, `gorsel/hi/`, `gorsel/id/`, `gorsel/ms/`, `gorsel/ru/`) de yüklenmeli. `cod-ship.com` GoDaddy'de;
DNS'te **MX/SPF/DKIM kayıtlarına dokunma** — mail oradan geçiyor. Yayın Gökhan onayıyla.

## Bilerek yapmadıklarımız

- **"115.000 mağaza", "dönüşümü %X artırır" gibi rakam yok.** Kanıtlanamaz iddia hem yanlış hem
  Shopify incelemesinde sorun. Sayaçlar yalnız ürün gerçeği.
- **Uygulama form toplamaz** (K-242): sitede "kapıda ödeme formu", "müşteri bilgisi toplar" yok.
- **Destek dili iddiası İngilizcede yok** (App Store listelemesinde destek dili yazmıyor);
  Türkçede eskiden beri "Türkçe yanıtlanır" duruyor.
- **Rakip metni kopyalanmadı**; yapı kategori standardı.
- **Analytics/çerez yok**, çerez bandı da gerekmiyor (dil tercihi kullanıcının kendi seçimi).
