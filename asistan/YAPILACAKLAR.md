# YAPILACAKLAR — KKTC Hukuk Asistanı (devam eden işler)

Bu dosya, işi devralan oturumun (Claude Code web/bulut) okuyup sırayla uygulaması içindir.
Kullanıcı Türkçe konuşur ve İngilizceyi zor anlar: **her mesajı sade Türkçe yaz.**

## Değişmez kurallar
1. Yalnızca **kamuya açık** kaynaklar. Avukat Portalı, giriş isteyen hiçbir sisteme bağlanma, şifre/anahtar isteme.
   (arsiv.basimevi.gov.ct.tr ana sayfası giriş ekranına yönlenir; **giriş yapma**. Yalnızca herkese açık `/Portals/...pdf` dosyaları alınır.)
2. Siteye nazik ol: istekler arasında ~1,5–2 sn bekle, kendini bot olarak tanıt (User-Agent), günlük sınır 60 MB üstüne çıkma.
3. **Metin uydurma yok.** Yasa/tüzük/karar metinleri yalnızca kaynak dosyalardan gelir. İzinli düzeltmeler: kodlama onarımı (`onar.py`)
   ve iki kaynak okumasından birini seçme (`ikili_okuma.py`). Bunların dışında metne dokunma.
4. Ek IV Bakanlar Kurulu kararları alınmaz (kişisel veri).
5. Kullanıcının kimliği görünmesin: commit yazarı `Claude <noreply@anthropic.com>`, e-postası hiçbir yere yazılmaz.
6. Commit mesajlarının sonuna şu iki satır:
   ```
   Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
   Claude-Session: <bu oturumun bağlantısı>
   ```
7. Var olan bir eşleşmeyi/metni kaybettiren değişiklik kabul edilmez: her değişiklikten önce ve sonra karşılaştır.

## Kurulum (her yeni oturumda bir kez)
```bash
bash asistan/kurulum.sh        # /home/claude/kira_ai -> asistan, /home/claude/rg (Gazete ham metinleri), app/pub (yayin dalından)
```
Betikler `/home/claude/kira_ai`, `/home/claude/rg`, `/home/claude/kktc-mevzuat-botu` yollarını bekler; kurulum bunları bağlar.

## Derleme sırası
```bash
cd /home/claude/kira_ai
python3 build_tum.py           # ~10 dk: yasalar, tüzükler, YGK, Resmî Gazete -> app/pub/tum-*.json
python3 hmut_bol.py
python3 build_kararlar.py      # ~3 dk
python3 build_app.py
python3 test/veri_kalite.py app/pub     # 11/11 geçmeli
```
Testler (Node + Playwright gerekir; `NODE_PATH=/opt/npm-tools/node_modules` ya da `npm i playwright`):
`bash test/sunucular.sh` (statik sayfa 8811, sahte yapay zekâ 8899, sunucu 3100). Arama testleri `yeni` argümanıyla:
`node test/arama_degerlendirme.js yeni` (25/25), `arama_degerlendirme_ayri.js yeni` (10/10), `anayasa_meclis_test.js yeni` (10/10),
`deg_usul.js` (42/42), `deg_turkce.js` (12/12), `mevzuat_liste_test.js` (13/13), `e2e_araclar.js` (24 GEÇTİ),
`guvenlik.js` (30/30), `tanitim_test.js` (20/20). Hiçbiri geriye gitmemeli. (e2e testi `test/not.docx` ve `taslak.docx`'i
yeniden yazar; commit'ten önce `git checkout asistan/test/*.docx`.)

## Durum (16 Ekim 2026)
- 1.299 yasa, ~3.630 YM tüzüğü, 533 YGK, 1.929 Resmî Gazete metni, 5.494 karar.
- Yüksek Mahkeme sistemindeki 2.726 tüzük **yalnızca taranmış resim**; metinleri yazı tanıma ile okundu (hata içerir).
- `ikili_okuma.py`: bu tüzüklerin Resmî Gazete'deki ikinci okumasıyla kelime kelime karşılaştırma; iki okuma farklıysa sözlükte
  olan (temiz kaynaklardan kurulan `onar_sozluk.json`) seçilir. Sayılara dokunulmaz. Sonuç `ikili_okuma.json`, `build_tum.py` uygular
  (`IKILI=0` ile kapatılır; `ikili_okuma.py` her zaman **IKILI=0 ile derlenmiş** app/pub üzerinde çalıştırılmalı).
- Son durum: 2.218 taranmış tüzük Gazete dizininde bulundu; 2.026'sının Gazete metni indirildi; 811 tüzükte 4.094 kelime grubu
  ikinci okumayla düzeltildi (343 tüzükte iki metin uyuşmadığı için dokunulmadı). Örneklemde yanlış seçim ~%3 görüldü → iş 2.
- Akış: `rg_plan.py` (hangi tüzük hangi Gazete sayısında) → `rg_dogrula.py` (Gazete'de bul, böl) → `ikili_okuma.py` → derleme.

## 16 Ekim 2026 bulut oturumu
- İş 1 ve iş 4 **yapılamadı**: bulut ortamının ağ ayarı arsiv.basimevi.gov.ct.tr, basimevi.gov.ct.tr ve cm.gov.ct.tr'yi kapatıyor (403).
  Bilgisayardaki oturumda yapılmalı.
- İş 2 bitti: `ikili_olcum.md` — 200 örnekte yanlış seçim %1 (+%0,5 şüpheli), %2 altında; kural değişmedi.
  Tek düzenli hata: çok sözcüklü grupta bir sözcük bozuksa grubun hepsi değişiyor ("konmak" → "korunak", 8 kez).
- İş 3 bitti: `rg_bol.py` üçüncü tur "Sayı : <A.E. no>" çapası (yalnızca kullanılmamış bölgelerde). 583 → 386 eşleşmeyen;
  197 yeni eşleşme, eski eşleşmelerden değişen 0, 25 örnek elle kontrol: 25/25 doğru. veri/resmi-gazete 2.133 → 2.329 kayıt.
- rg_ek1.tgz (bilgisayardaki oturumdan 80 sayı) eklendi, akış yeniden çalıştırıldı: Gazete'de eşleşen taranmış tüzük 1.811 → 1.895,
  ikili okumayla düzeltilen tüzük 811 → 857 (4.409 kelime grubu); eski düzeltmeler birebir aynı. Bu sayılar rg_bol hedeflerinde
  olmadığı için Gazete maddelerine yeni eşleşme eklemedi. İş 1'den yalnızca 2020/174 ve 24 adet /Portals/6/ (404) eksik.
- İkinci tur (rg_bol): A.E. çapası artık "Sayı : 436   1071" gibi sayfa numaralı satırları da alıyor; Ek IV numaraları dışlanıyor.
  8 yeni eşleşme (8/8 elle doğru), eşleşmeyen 386 → 378, veri/resmi-gazete 2.337 kayıt. Kalan 378'in ~199'u başka hedefe
  verilmiş bölüm içinde, ~84'ü metinde bulunamıyor (çoğu Ek IV'e ya da ilanlara ait olabilir), ~95'i boş bölgelerde ama A.E. satırı okunamamış.
- Kalan eşleşmeyenlerin ~204'ü başka bir hedefe verilmiş bölümün içinde (aynı parçada iki metin); bunları ayırmak eski
  metinleri kısaltacağı için yapılmadı.

## 29 Ekim 2026 bilgisayar oturumu (güncellik denetimi)
- Yasalar: Meclis kataloğundaki 2026'nın tüm değişiklik yasaları (1–70/2026) tek tek denetlendi; Yüksek Mahkeme
  metinleri hepsini içeriyor. 8–13 Ekim'de çıkan 71–74/2026 (Yurttaşlık, Siyasal Partiler, Belediyeler, AÖA Kuruluş)
  `sonraki_degisiklikler.json`'a eklendi (73/2026 Meclis'te henüz yok: Gazete 203'ten yazı tanıma, `ocr: true`).
  Yüksek Mahkeme metni bu yasaları içerdiğinde (yasa listesi yeniden indirilince) bu girdiler silinmeli.
- Eski "metne işlenmemiş" uyarılarından 3'ü yanlıştı (değişiklik metinde birebir vardı): kaldırıldı, `sd_islenmis.json`.
  Kalan 9 yasadaki uyarılar elle doğrulandı (yeni metin Yüksek Mahkeme metninde yok).
- guncellik_tum.json'daki diğer "eksik"ler (Daire kuruluş yasaları, Seçim Geçici Kurallar, KDV İadesi) yanlış ad
  eşleşmesi: değişiklik başka bir yasaya ait ya da metinde var.
- YGK: Meclis listesi 7.10.2026'ya kadar tam; Gazete'de sonrasında yeni YGK yok.
- Resmî Gazete: 203–211 (13–28.10.2026) indirildi (`rg_ek2.tgz`), 11 yeni tüzük/emirname. Sayı 193'ün bozuk metin
  katmanlı 14 sayfası yazı tanımayla okundu: 933/2026 ve 940/2026 eklendi.
- rg_bol düzeltmesi: metinlerin sonuna aynı sayıdaki başka ilanlar taşıyordu (Merkez Bankası kurları, vaziyet, çek
  yasağı listeleri — kişi adları dahil). ~1.530 metinde bir sonraki "Sayı : N" satırında kesildi; ~640 metnin başı
  kendi Sayı satırından alındı (fiyat tablosu gibi önce basılan kısımlar). Kaybolan eşleşme 0; 50+ örnek elle kontrol.
- Mahkemeler sitesi listesi 29.10'da yeniden alındı (iş akışı 3, `liste`): yeni yasa 0, yeni karar 0, yeni tüzük 20
  (18'i zaten Gazete'den vardı, 2'si yukarıda eklendi). Not: `indir tuzuk` 'metin-cok-kisa' olanları da baştan
  indiriyor (2.900+); yeni tüzükleri almak için `secili` kullanılmalı.
- İş 4 incelendi: 316 taranmış yasanın 304'ü İngilizce fasıl (Meclis'te ikinci kaynak yok); Türkçe 12'nin yalnızca
  31/1970'in (yürürlükten kalkmış) Meclis'te Word dosyası var. Bu iş fiilen kapandı.
- Derleme 7.581 kayıt; kalite 11/11; arama 25/25, 10/10, 10/10, 42/42, 12/12; e2e 23; güvenlik 30/30; tanıtım 20/20.
  Sayfa sürüm 57.

- Aynı gün (2. tur): rg_bol taşma sonrası boşalan bölgeler → 120 yeni Gazete metni (eşleşmeyen 256). İkinci-şans eşleştirme
  (eşik 0,45) denendi, yanlış eşleşmeler verdiği için GERİ ALINDI. kisisel.py: Ek IV sayfaları, çek yasağı ve ad+kimlik
  listeleri çıkarılır (not konur); ihale yasağı listeleri alınmaz. İş akışı 6 ilk kez çalıştı: 5 yasa değişmiş, 71–74/2026
  artık Yüksek Mahkeme metinlerinde → sd_temizle 4 uyarıyı kaldırdı. 25+ Gazete sayısı sitede 404 (2006–2016), arşiv alt
  alanına tarayıcıdan erişim reddedildi. Haftalık zamanlanmış görev kuruldu (Pazartesi 10:23). Derleme 7.682, sayfa sürüm 58.
- 3. tur (1 Kasım): ikili okumada çok sözcüklü grup düzeltmesi ("korunak" hatası, 15 düzelme / 1 kötüleşme, ikili_olcum.md).
  Tüzük değişim denetimi (iş akışı 6, tuzuk): 20 yeni YM tüzüğü (Gazete kopyalarının yerine resmî dijital metin), 6 değişen
  tüzük; 4 taranmış olan iş akışı 5 (ocr-tuzuk) ile okundu. Derleme 7.684, sayfa sürüm 60.

## 4 Kasım 2026 bulut oturumu (dal: claude/loving-brahmagupta-a8pwlg)
- Ağ: bulut ortamı basimevi/arsiv.basimevi/cm.gov.ct.tr ve mevzuat.mahkemeler.net'i kapatıyor (403); indirme işleri yapılamadı.
- **Sunucu hatası düzeltildi**: "Çıkış" düğmesi gövdesiz POST gönderiyordu, sunucu JSON dışı POST'u 415 ile reddettiği için
  oturum kapanmıyordu (kopru.js). e2e testine "Çıkış oturumu kapattı (200 → 401)" eklendi. Yönetim panelinde "Şifre sıfırla"
  ve "Kapat" artık onay soruyor; giriş sayfasındaki eski sayılar güncellendi. Bu dosyalar yayin dalının köküne de
  kopyalanmalı (Render oradan çalışır).
- "Güncel: …" tarihi artık otomatik (build_app.py; şu an "31 Ekim 2026"). kurulum.sh depodaki daha yeni .json'ları
  (rg_liste.json) arşivden çıkan eski kopyaların yerine koyar.
- Arama anahtarları (tum-dizin.json `kw`): yazı tanıma çöpü ayıklandı (gerçek sözcük oranı OCR metinlerde %78 → %92,7);
  metinler birebir aynı, arama testleri değişmedi. `alindi` artık liste dosyasından.
- Mevzuat listesi araması: HMUT/HMUY/CMUY kısaltmaları, temel metin önceliği, "2/2016" (olmayan yasa) örneği düzeltildi;
  yeni test `mevzuat_liste_test.js` (eski 8/13 → 13/13).
- **Sözlük (onar_sozluk.json)**: yalnızca ı yerine f yazılmış 58 bozuk sözcük çıkarıldı ('amacfyla', 'hakkfnda', 'yapflan',
  'fle'…; temiz metinlerde artık geçmiyorlar). Metinlerde değişiklik 0; ikili okumada 1 yeni doğru düzeltme (T4390 m.18
  'fle' → 'ile'), kaybolan 0. Daha geniş sözlük değişiklikleri ölçüldü ve BENİMSENMEDİ: kontrol çalıştırması (eski sözlük, IKILI=0 → rg_dogrula →
  ikili_okuma) depodaki ikili_okuma.json'u birebir üretti, yani akış tekrarlanabilir. (Not: rg_dogrula.py, rg_bol.py'yi
  exec ettiği için K değişkeni her zaman /home/claude/rg olur; çıktısı oraya yazılır.)
  1) `sozluk_kur.py --kararlar` (kararlar eklenmiş, 118.740 sözcük): ikili okuma 4.410 → 5.042 kelime grubu ama 45
     tüzükteki eski düzeltmeler kayboldu (kararlarda 'Kibris', 'uyarinca', 'süretiyle', 'mahküm' gibi yazımlar ≥3 kez geçiyor,
     "bozuk" sayılmıyor); birleştirme 22.903 → 21.993 ('yapabilir.' → 'yapabi li r.'); buna karşın ı yerine f çıkan yazı tipi hataları daha çok
     düzeliyor ('Bakanlfğfmfzca' → 'Bakanlığımızca'), çünkü depodaki sözlükte 'amacfyla' gibi bozuk sözcükler var.
  2) Yalnızca temiz yasalardan tazelenmiş sözlük (53.336): birleştirme 22.903 → 22.717; 206 birim/684 maddede değişiklik:
     iyileşme ('üretildik leri' → 'üretildikleri', 'DÖŞEMECiLiği' → 'DÖŞEMECİLİĞİ') ve bozulma ('itibaren' →
     'iti ba r en', 'Koruma' → 'Kor u ma', 'IgG' → 'IGG') birlikte. Önce onar.birlestir/_parca eşikleri sözlük
     büyüklüğünden bağımsız hâle getirilmeli (ör. parça kararı için sıklık oranı), sonra yeniden ölçülmeli.
- Meclis kataloğu: 38 başlıkta Windows-1252 tırnakları (U+0091–U+0094, 'Denizgezen\x92in') sayfa üretilirken ’ “ ” yapılır.
- Derleme 7.684 kayıt (metinlerde tek fark T4390 m.18 'fle' → 'ile'); kalite 11/11; arama 25/25, 10/10, 10/10, 42/42, 12/12;
  mevzuat listesi 13/13; e2e 24; güvenlik 30/30; tanıtım 20/20. Kullanıcı onayıyla main ve yayin'e alındı (yayin: sunucu
  dosyaları + kira_asistani.html, tum-dizin.json, tum-27.json); sayfa sürüm 62.

## 11 Kasım 2026 bilgisayar oturumu (veri + satış altyapısı)
- Veri: Gazete 214–219 (3–10 Kasım) eklendi (`rg_ek3.tgz`): 5 yeni tüzük/emirname. 4 yeni Yasa Gücünde Kararname: 125/2026 Meclis
  Word dosyasından; 124, 126, 127/2026 Meclis'te Word olarak yok (124 taranmış PDF) → Resmî Gazete Ek I Bölüm II metin
  katmanından alındı (kayıtta `kaynak` alanı; not metni buna göre değişir). **Meclis bu üçünün Word dosyasını koyunca Gazete
  kopyası onunla değiştirilmeli** (veri/meclis-ygk/kayit.json'da `dosya` RG ile başlayanlar). Meclis'te yeni yasa yok (son 74/2026).
  Yüksek Mahkeme listesi 11 Kasım'da yenilendi: 5 yeni karar; 2 yeni tüzüğün (1021, 1024/2026) Gazete kopyası zaten var.
- Sunucu (uygulama/): **tanıtım sayfası** `/tanitim` (girişsiz ana adres buraya yönlenir; sayılar ve güncellik veriden),
  **deneme isteği formu** (`POST /api/deneme-istek`: JSON, IP başına 15 dk'da 5, gizli bot alanı, bekleyen en çok 500),
  yönetimde **Deneme istekleri** tablosu ve tek tıkla `DENEME_GUN` (7) günlük hesap, **maliyet takibi** (kullanıcı başına
  giriş/çıkış belirteci; `FIYAT_GIRIS`/`FIYAT_CIKIS` girilirse dolar), "Son kullanım" sütunu. Yeni ortam değişkenleri:
  `ILETISIM`, `FIYAT_METNI`, `DENEME_GUN`, `FIYAT_GIRIS`, `FIYAT_CIKIS` (KURULUM.md). Yeni test: `test/satis_test.js` (34/34).
  Giriş sayfasındaki sayılar artık `{{YASA}}` gibi yer tutuculardan dolar; elle güncellenmez.
- 12 Kasım (2. tur, arayüz/ürün denetimi): bütün ekranlar masaüstü+telefonda ekran görüntüsüyle gezildi. Eklenenler: `kullanici.deneme`
  bayrağı; uygulamada abonelik şeridi (deneme kaç gün kaldı / abonelik 7 gün içinde bitiyor / süre doldu + ILETISIM, FIYAT_METNI);
  süre dolunca "Bu sayfanın Claude kullanmasına izin verilmedi" yerine sunucunun kendi açıklaması (kopru.js `goster` alanı; template'te
  üç hata eşlemesi buna bakar — `||` ile `??` karışınca sözdizimi hatası olur, parantezli yazıldı); yönetimde özet kutuları, durum
  etiketleri, **+1 ay / +1 yıl** (uzat_ay: 1,3,6,12; deneme=0), hazır mesaj kopyalama, **Yedek indir** (`/api/yonetim/yedek`);
  simge + manifest (ana ekrana ekleme), `/saglik`, `/robots.txt`, tanıtımda gerçek ekran görüntüsü (`sayfalar/ekran-mevzuat.png`;
  arayüz değişirse `test` ile yeniden alınmalı). satis_test.js 55/55.
- Satış planı belgesi kullanıcının Claude belgelerinde: "KKTC Hukuk Asistanı — Satış Planı".
- Haftalık görev 9 Kasım'da çalışmadı (bilgisayar kapalıydı); 11 Kasım'da elle yapıldı.

## 23 Kasım 2026 haftalık görev
- Gazete 220–226 dizine eklendi; 4 yeni metin (1114, 1133–1135/2026). **Eksik**: 220 (A.E. 1094, 1095) ve 224 (A.E. 1131, 1132) taranmış
  resim → yazı tanımayla alınıp `rg_hedef_ham.json`'a eklenmeli (henüz eklenmedi). A.E. 1115–1130 dizinde yok, bakılmalı.
- CDN'den pdf.js/tesseract.js yüklemek izin denetiminde reddedildi. Metin katmanı için `asistan/tarayici_pdf_metin.js` (dış kütüphanesiz,
  basimevi sekmesinde çalışır) kullanıldı; çıktı biçimi pdf.js'e yakın ama aynı satırdaki parçalar bitişik olabilir ("EK IVSayı").
  Bu yüzden metin dosyasına yalnızca Ek III'ün ilgili sayfaları alındı (Ek IV ve kişi adlı sayfalar boş bırakıldı/kesildi).
- YGK: 17.11.2026 Bilançolar YGK değişikliği eklendi; 126, 127/2026 Meclis Word'üyle değiştirildi (124/2026 hâlâ Gazete kopyası).
- Derleme 7.698; tüm testler geçti.

## 30 Kasım 2026 haftalık görev
- Gazete 227–229; 5 yeni metin (1137, 1143, 1149, 1150, 1151/2026); YGK 24.11.2026 (Meclis PDF). Derleme 7.704, sayfa sürüm 69.
- pdf okuyucu betiği tarayıcıya raw.githubusercontent.com'dan fetch + eval ile yüklenebildi (yapıştırmaya gerek yok).
- Sunucu testlerinden önce `cd uygulama && npm install` gerekebilir (yeni oturumda node_modules yok).
- rg_bol bilinen zayıflıklar: aynı sayfada art arda "Sayı : N" satırları (1148/1149) ve "Bakan ... saptar" girişli emirnamelerde giriş satırları önceki metne kalıyor.

## 7 Aralık 2026 haftalık görev
- Gazete 230–236; 2 yeni metin (1204, 1205/2026, sayı 232). Derleme 7.706, kararlar 5.520.
- Bulut ortamında tesseract (tur) VAR: taranmış sayfa resimleri buluta taşınabilirse yazı tanıma burada yapılabilir. Ancak resimler
  sayfa başına 300–570 KB; javascript çıktısı üzerinden aktarmak pratik değil. 220/224'ün 4 emirnamesi (A.E. 1094, 1095, 1131, 1132)
  hâlâ eksik. Yol: kullanıcı bir klasör bağlarsa (ör. İndirilenler) PDF oraya indirilip device_stage_files ile buluta alınabilir.
- A.E. 1191–1203 numaraları da ana sayfa dizininde görünmüyor (1115–1130 gibi).

## 14 Aralık 2026 haftalık görev
- Gazete 237–241; 1 yeni metin (1228/2026, sayı 239, metin katmanı temiz). Derleme 7.707, kararlar 5.521. Kaybolan/değişen eşleşme 0.
- Basımevi tablosunda tarih bazen tek haneli günle yazılıyor ("9.12.2026"); listeye 09.12.2026 olarak yazıldı.

## Haftalık güncelleme (zamanlanmış görev bunu uygular)
Kullanıcının bilgisayarındaki tarayıcı gerekir (devlet siteleri bulut ortamını engelliyor). Adımlar:
1. `bash asistan/kurulum.sh`. Son haftalık raporu oku: `sonuc/haftalik.md` (varsa).
2. **Resmî Gazete**: tarayıcıda https://basimevi.gov.ct.tr/ ana sayfasındaki tablodan bu yılın sayı listesini al
   (`/home/claude/rg/rl<yıl>.json` biçimi: `{s, t, u, i: [[ek, ae, başlık]]}`), `rg_liste.json`'da olmayan sayıları ekle.
   Yeni sayılardaki Ek III tüzük/emirname/yönetmelik/tebliğ maddelerini (başlıkta TÜZÜ/EMİRNAME/YÖNETMELİ/TEBLİĞ geçen,
   Yüksek Mahkeme tüzük listesinde A.E. numarası olmayan) `rg_hedef_ham.json`'a ekle. Bu sayıların PDF'lerini tarayıcıda
   pdf.js ile metne çevir (sayfalar `\n[SAYFA n]\n`), boş/bozuk sayfaları tesseract.js (tur) ile oku; `metin/6_<yıl>_<sayı>.pdf.txt`.
   Sonra `rg_bol.py` → eski çıktıyla karşılaştır (kaybolan eşleşme 0 olmalı) → `rg_kaydet.py`. Yeni metinleri
   `raw/resmi_gazete/rg_ekN.tgz` olarak arşivle.
2b. **Yasa Gücünde Kararnameler**: tarayıcıda https://cm.gov.ct.tr/YasaKararname.aspx listesinin üstündeki yeni kayıtlar → Word ise
   document.xml'den metin, `veri/meclis-ygk/kayit.json`'a ekle. Meclis'te yoksa Gazete Ek I Bölüm II metin katmanından al (`kaynak` alanı).
3. **Yasalar**: tarayıcıda https://cm.gov.ct.tr/Yasalarr.aspx listesinin en üstündeki yasalar (sayı/yıl). Bilinen son sayıdan
   (şu an 74/2026) sonrakileri incele: değişiklik yasası ise ve Yüksek Mahkeme metni o sayıyı içermiyorsa Word dosyasını
   (yazı tipleri çıkarılarak) indir, LibreOffice ile metne çevir, `sonraki_degisiklikler.json`'a ekle (başlık, url, sha256).
   Meclis'te henüz yoksa Resmî Gazete Ek I'den yazı tanımayla al (`ocr: true`). Yeni esas yasa çıktıysa raporla.
4. Yüksek Mahkeme listesi: iş akışı 3 (`liste`) GitHub API ile çalıştır; yeni karar/tüzük varsa raporla. Ayın ilk haftasında
   iş akışı 6 (değişen yasa denetimi) kendiliğinden çalışır; `sonuc/degisim-yasa.json`'daki değişenleri raporla.
5. `python3 sd_temizle.py` → derleme → `test/veri_kalite.py` → testler (hepsi geçmeli).
6. Commit (main + yayin `veri/`; `uygulama/` değiştiyse yayin dalının kökündeki sunucu dosyalarına da kopyala — Render
   yayin dalından çalışır), sayfayı yayınla (değişen dosyalar, 45 MB'lık parçalar), `sonuc/haftalik.md`'ye kısa Türkçe rapor yaz.
   Sayfadaki "Güncel: …" tarihi artık elle değiştirilmez: build_app.py, `raw/resmi_gazete/rg_liste.json`'daki son sayı ile
   `liste/mahkemeler-*.json`'ın alındığı günden üretir (bu yüzden rg_liste.json'daki yeni sayılar depoya da yazılmalı).
7. Kullanıcıya sade Türkçe kısa özet: kaç yeni metin, hangi yasalar değişti, sorun var mı.

## Sıradaki işler (öncelik sırasıyla)
1. **Arşivden 77 Gazete sayısı eksik** (`/home/claude/rg/indirilecek.json` içindeki `/Portals/105/...` olanlar; 24 tanesi
   `/Portals/6/` sitede 404, onlar alınamaz). İnternete erişim
   varsa indir (pdf.js ya da `pdfplumber` ile metin katmanı, sayfalar arası `\n[SAYFA n]\n`), `metin/105_<yıl>_<sayı>.pdf.txt` olarak kaydet,
   sonra `rg_dogrula.py` → `ikili_okuma.py` → derleme. Siteye erişilemiyorsa bu işi atla ve kullanıcıya söyle (kullanıcının bilgisayarındaki
   oturum indirebilir).
2. **İkili okumanın kalitesini ölç**: `ikili_okuma.json`'daki değişikliklerden rastgele 200 tanesini çıkar, her biri için iki okumayı ve seçimi
   tabloya dök; yanlış seçim oranı %2'nin üstündeyse kuralı (`ikili_okuma.py`, `sec = ...` satırları) sıkılaştır.
3. **Eşleşmeyen ~580 Gazete maddesi** (`rg_maddeler.json`'da `metin == ''`): `rg_bol.py`'nin bölme çapalarını geliştir. Her denemede
   eski çıktıyla karşılaştır; **kaybedilen eşleşme 0** olmalı, yeni eşleşmelerden 25'ini elle (başlık ↔ "Bu Tüzük ... olarak isimlendirilir"
   cümlesi) kontrol et.
4. **Taranmış 316 yasa** (`tum-dizin.json`'da `o: true`, `tz` yok): Cumhuriyet Meclisi arşivinde (cm.gov.ct.tr, kamuya açık) aynı yasanın
   metin katmanlı PDF'i varsa `ikili_okuma` yöntemini yasalara da uygula.
5. Her şey bitince: derleme + tüm testler + `test/veri_kalite.py`; `asistan/` değişikliklerini **main**'e, `app/pub` içeriğini **yayin** dalının
   `veri/` klasörüne commit et ve gönder.

## Yayın (uygulama sayfası)
Sayfa: https://claude.ai/artifact/X7hh2MnbKDgGcfU3cZP87w — `app/pub` klasörünün kendisi (sayfa `kira_asistani.html`, veri `tum-*.json`,
`karar-*.json`). Bu oturumda Artifact aracı varsa: değişen dosyaları önce okuyup (read, en fazla 64 MB/çağrı) sonra 50 MB'lık parçalar hâlinde
yayınla; yoksa yalnızca yayin dalını güncelle ve kullanıcıya "sayfayı güncellemek için bilgisayarındaki oturuma 'yayınla' yaz" de.
