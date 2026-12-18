# Çalışma kuralları

Bu depo TUS Dinleyici sayfasını barındırır. Ana sayfa `index.html` dosyasıdır; kullanıcı onu her gün
tablette, Bluetooth kulaklıkla kullanır: https://mehmetsevketkaya2-ai.github.io/tus-dinleyici/

## Değişiklikler önce deneme sayfasına

6 Ekim 2026'da kullanıcıyla kararlaştırıldı:

1. Yeni bir özellik ya da düzeltme önce ayrı bir deneme sayfasına (`deneme.html`) konur.
   `index.html` olduğu gibi kalır.
2. Her seferinde tek değişiklik konur. Kullanıcı kendisi isterse birkaç değişiklik birlikte konabilir
   (6 Ekim: "Aynı anda hepsini yap, denemeye at; tek tek zaman alır denemesi"). Birlikte konanlar ayrı ayrı
   çıkarılabilir yazılır.
3. Kullanıcı deneme sayfasını tablette, kulaklıkla dener. Açıkça "tamam" demeden değişiklik
   `index.html` dosyasına geçmez.
4. Kullanıcı istemeden hiçbir dosya değiştirilmez. Yalnızca soru sorduysa cevap verilir, işlem
   yapılmaz.

## Neden

5 Ekim 2026'da yedi değişiklik bir günde, doğrudan `index.html` dosyasına kondu. Bunlar yalnızca
taklit bir sunucu ve kayıtlı seslerle denenebilmişti: gerçek tablet, Bluetooth kulaklık ve gerçek
Google servisi buradan denenemez. O gece oturumlarda ses gelmedi, nedeni bulunamadı ve hepsi geri
alındı; `index.html` 4 Ekim sürümüne döndü. Bir şeyin gerçekten çalıştığını yalnızca kullanıcı
kendi cihazında görebilir.

Geri alınan değişiklikler git geçmişinde duruyor (`803ebc1` … `fab7632`). Yeniden istenirse oradan,
tek tek ve deneme sayfası üzerinden alınır.

## Deneme sayfası nasıl kurulur

`deneme.html` = `index.html` + denenen tek değişiklik + şunlar: üstte sarı deneme şeridi, ayrı kayıt öneki
(`tusddeneme.`). Anahtar ve ayarları her açılışta asıl sayfanın kayıtlarından (`tusd.`) okur; notları her yeni
denemede bir kez kopyalar. Asıl sayfanın kayıtlarına hiçbir zaman yazmaz.

## Durum

- 6 Ekim 2026: **1-notlar** (Notlar bölümünde yalnızca en son not, tek satır; "Tümünü göster" ile açılır)
  deneme sayfasında denendi, kullanıcı "tamam" dedi ve `index.html` dosyasına geçti ("Sürüm: 6 Ekim 2026",
  `c1567ed`).
- 6 Ekim 2026: **2-sesyolu** (yalnızca kayıt: "Ses yolu · …" satırları ve "Ses gelmiyor" düğmesi) deneme
  sayfasında kullanıldı ve işi bitti; `index.html` dosyasına geçmedi. Gerekirse `0833bcd` sürümündeki
  `deneme.html` dosyasından geri alınır.
- 6 Ekim 2026: **4-toplu** (kullanıcının isteğiyle dört değişiklik birlikte; aşağıda) deneme sayfasında denendi,
  kullanıcı "4 Deneme tamam yayına geçebilir" dedi ve dördü birden `index.html` dosyasına geçti ("Sürüm: 6 Ekim
  2026 (2)", `9537ed8`).
- 6 Ekim 2026: **5-emir-uslup** (üç değişiklik birlikte; aşağıda: emirler, sıcak üslup, bağlantı) deneme
  sayfasında denendi, kullanıcı "Düzeldi şimdilik, son denemeyi yayına alalim" dedi ve üçü birden `index.html`
  dosyasına geçti. `index.html` artık 4 Ekim sürümü + notlar + 4-toplu + bu üç değişikliktir ("Sürüm: 6 Ekim
  2026 (3)"). Geri dönmek gerekirse önceki ana sayfalar: `9537ed8` (4-toplu), `c1567ed` (yalnız notlar).
  Emirlerle üslubu birlikte koymayı kullanıcı ayrıca istememişti; "tek tek zaman alır denemesi" sözüne
  dayanılarak konuldu ve kendisine bildirildi. Bağlantı düzeltmesi sorulunca "Ekle" dedi.
- 11 Ekim 2026: **6-notlar-ters** ("Tümünü göster"e basınca notlar yeniden eskiye, en yeni not en üstte; liste
  kapalıyken yine yalnızca en yeni not tek satır; kayıtlı sıra ve "Notları kopyala" ders sırasında, eskiden yeniye)
  deneme sayfasında denendi, kullanıcı "Tamam" dedi ve `index.html` dosyasına geçti ("Sürüm: 11 Ekim 2026").
  Öneri kullanıcının ("sondan başa doğru sıralansa daha iyi olmaz mı"); kopyalamanın ders sırasında kalması benim
  önerimdi, "Ok" dedi. Önceki ana sayfa `24736d3`. Denemeler: notes_test ve deneme_test varsayılan olarak yeni sırayı,
  `TUS_NEWEST_FIRST=0` ile eski sırayı dener.
- 20 Kasım 2026: **7-hydrogen** (iki değişiklik birlikte; aşağıda "Deneme 7-hydrogen") deneme sayfasına kondu.
  Kullanıcı Gemini 4'ü dinleyicide istedi ("Gemini 4 u koyabilir misin 3.8 yerine", "Hydrogen e geçelim"); Hydrogen
  canlı bağlantıyı (Live API) desteklemediği için üç yol soruldu, "Soru modunda (Önerilen)" seçeneğini seçti. O
  seçenek kapanan iki canlı modelin listeden çıkmasını da içeriyordu. 27 Kasım'da kullanıcı "Bu Denemeyi boşverelim"
  dedi; `index.html` dosyasına geçmedi. Gerekirse `9fe4b40` sürümündeki `deneme.html` dosyasından alınır. Kapanan iki
  model bu yüzden ana sayfanın listesinde kaldı; 18 Aralık'ta 9 ile çıkarıldı.
- 27 Kasım 2026: **8-sus-dil-itiraz** (üç değişiklik birlikte; aşağıda "Deneme 8-sus-dil-itiraz") deneme sayfasına
  kondu. Kullanıcı istekleri:
  - "söze girince hemen susmuyor ve bazen başka dilde yanıt veriyor ikisi de kesinlikle düzelsin"
  - "Beni yanlış anlayıp gereksiz düzelttiğinde 'ben de öyle dedim zaten' tarzı sözlerime karşılık tepki versin"

  Üçünü birlikte koymayı ayrıca istemedi; üçü aynı anda istendiği ve "tek tek zaman alır" sözü olduğu için birlikte
  kondu, kendisine bildirildi. 4 Aralık'ta kullanıcı "Tamam" dedi ve üçü birden `index.html` dosyasına geçti
  ("Sürüm: 4 Aralık 2026"). Önceki ana sayfa `cca8692`.
- 18 Aralık 2026: **9-gemini4live** (tek değişiklik; aşağıda "Deneme 9-gemini4live") deneme sayfasına kondu. Kullanıcı
  "gemini 4 live çıktı mı" diye sordu, sonra "Koy" dedi. Yazıya döken modelin de 4 olup olmayacağını sordu; önerim canlı
  modelin 4 Live olması, yazıya dökenin 3.8 Flash'ta kalmasıydı (Hydrogen'in ücretsiz sınırı düşük, 7-hydrogen bırakılmıştı),
  "Ok" dedi. Kapanan iki eski modelin listeden çıkması da soruldu, o an açık cevap vermedi. Aynı gün 22:47'de "Uygula ve
  kapanmış modelleri de listeden çıkar" dedi: 4 Live ve liste temizliği birlikte `index.html` dosyasına geçti ("Sürüm: 18
  Aralık 2026"). Liste temizliği deneme sayfasından geçmedi; kullanıcı ikisini birlikte uygulamayı istedi, kendisine
  bildirildi. 4 Live'ı tablette denediğini ayrıca söylemedi. Önceki ana sayfa `66600c6`. `deneme.html` şu an ana sayfayla
  aynı işi yapar (deneme kimliği yine 9-gemini4live).
- Aynı denemeye bir değişiklik eklenirken deneme kimliği aynı bırakılır: kimlik değişirse deneme sayfasındaki
  notların yerine asıl sayfanınkiler kopyalanır.

## Sırada bekleyen, kullanıcının istemediği öneriler

- Google hata vermeyi sürdürürse başka bir Gemini canlı modeline kendiliğinden geçiş (aynı anahtarla). Önerildi;
  kullanıcı henüz istemedi, yapılmadı.
- Kullanıcı başka bir API sordu (6 Ekim; NVIDIA, "başka ücretsiz API"). Verilen cevap: canlı sesli konuşma +
  Türkçe + tarayıcıdan doğrudan bağlantı + sürekli ücretsiz kullanım bir arada yalnızca Google'da bulundu.
  NVIDIA'nın canlı ses modelinde (Nemotron VoiceChat) Türkçe görünmüyor; OpenAI Realtime ücretli. Bir şey yapılmadı.
- 8 Ekim: dinleyici sorulara 4 sn içinde cevap vermiyor, sayfa soruyu yazıyla yeniden soruyordu ("Duyulur bir cevap
  gelmedi"); uzun anlatım tek "Siz:" satırında kalıyordu, yani Google aralarda hiç sıra almıyordu. Arkada müzik
  yoktu (kullanıcı). Olası nedenler: Google'ın ücretsiz katmanındaki gecikmeler; model seçimi (3.1 Flash Live'a geçmiş
  olabilir; sorulan soruya cevap gelmedi). Önerilen önlem (cevapsızlık sürerse sayfa yeni oturum açsın) istenmedi.
- 11 Ekim: model cevabın sonuna tıbbi uyarı ekliyor ("tıbbi tavsiye ya da tanı yerine geçmez…"). Sayfa uyarıyı tek
  başına gelirse çalmıyor ve notlardan ayıklıyor; cevaba eklenince sesten ayıklayamıyor. Önerilen iki önlem (kuralı
  her talimata eklenen notlara da koymak; uyarı başlayınca sesi kesmek) için kullanıcı "boşver" dedi; yapılmadı.
  Hazır talimatta bu kural var, eklenen notlarda yok: düzenlenmiş talimat kullanılıyorsa hiç olmayabilir.
- 20 Kasım: Hydrogen'i dinleyiciye bağlamanın iki yolu seçilmedi (kullanıcı soru modunu seçti). Birinci yol, tam
  zincir: sayfa sözü yazıya çevirir, Hydrogen'e sorar, cevabı seslendirir. Ücretsiz anahtarla yürümez, çünkü her
  cümle bir istek olur. İkinci yol: ses 3.8 Live'da kalır, dinleyici düzeltmeden ya da cevaptan önce Hydrogen'e
  araçla danışır; günde ~20 danışma sığar. Yalnızca konuşan model daha dikkatli olsun isteniyorsa listede zaten
  "3.8 Live Extended Thinking" var (ücretsiz, daha yavaş); kullanıcıya söylendi.

## Çözülen sorun: ses kulaklıkta kesiliyordu (sayfadan değildi)

5-6 Ekim'de dinleyicinin sesi kulaklıkta kesiliyordu: sayfa cevabı çalıyor ("Konuşuyor", sonra "Dinliyor"),
döküme yazıyor, ama duyulmuyordu. 5 Ekim gecesi Android "Arama sessize alındı, ses seviyesini artırın" uyarısı
göstermişti. 6 Ekim'deki kayıt, sayfanın sesi çıkardığını (çıkış düzeyi 0,19-0,28, bekletme yok, ses saati
yürüyor) ve sayfa tarafında hiçbir şeyin değişmediğini gösterdi.

Kullanıcı tabletin Bluetooth ayarlarında, Jabra Evolve2 55 için "Ses seviyesini telefonla senkronize et"
seçeneğini açınca ses geri geldi (kendi deyişiyle "düzeldi sanırım"). Mikrofon açıkken ses kulaklığa arama
kanalından gider; o kanalın ses düzeyi tabletle eşleşmediği için kısılı kalıyordu. Yeniden olursa önce bu ayara
ve oturum sürerken ses düzeyine bakılır.

Bu sorunda sayfa üç kez boşuna suçlandı ("Tamam" diyor; bekletme takılıyor; tabletin mikrofonuna geçiyor).
Ders: ses duyulmuyorsa önce sayfanın sesi çıkarıp çıkarmadığı ölçülür, tahminle değişiklik yapılmaz.

## Ana sayfadaki dört değişiklik (4-toplu, 6 Ekim)

Kullanıcı yalnızca 0,5 sn bekleme kullanıyor; bütün mantık yalnızca 0,5 sn'ye göre tasarlanır.
Dördü aşağıdaki sırayla üst üste uygulandı. Adımların ayrı hâlleri yalnızca git geçmişindeki deneme
sayfalarında durur (`de58890` sürümündeki `deneme.html`: yalnız 1; `e85ef1f` sürümündeki: dördü). Biri
çıkarılacaksa ilgili kod elle ayıklanır ve sonuç yine önce deneme sayfasına konur.

1. **0,5 sn sabit**: bekleme süresi hep 0,5 sn, "Sustuğunuzda kaç saniye beklesin?" ayarı yok. Kayıtlı eski
   değer okunmaz.
2. **Her soruya cevap**: talimata not eklenir (kısa sorular, "Şu peki?", "Doğru mu?" da sorudur; soruya
   "Tamam" denmez). Sayfa da güvence sağlar: söz soruyla bittiyse ve dinleyici yalnızca dolgu söz söylediyse
   ya da 4 sn hiç ses gelmediyse soru bir kez yazıyla yeniden sorulur; nedeni döküme yazılır
   ("… soru yeniden soruldu"). Ders anlatırken yalnızca açık sorular (soru işareti ya da soru eki), dinleyici
   az önce konuşmuşken soru sözcüğüyle ya da "… peki" ile biten sözler de sayılır.
3. **Kısa araya girme**: dinleyici konuşurken söylenen 1,5 sn'den kısa söz atılmaz; dinleyici cümlesini
   bitirir, söz o bitince iletilir (0,3 sn'den kısa sesler atılır). Uzun sözde eskisi gibi kalan cevap bırakılır.
   4 Aralık'tan beri ana sayfada bunun yerine 8a geçerli: dinleyici modunda kısa söz de dinleyiciyi hemen susturur.
4. **"Nerede kalmıştık?"**: talimata not eklenir (kalınan yeri tek cümleyle hatırlat, konu dışı sözleri sayma).
   "Kaldığın yerden devam et" ile başlayan ya da bağlamı kaybolan oturuma dökümün son ~1400 karakteri verilir;
   "Yeni ders"te verilmez.

Buradan gerçek Google ile denenemeyen, yalnızca kullanıcının görebileceği şeyler: dinleyici yeniden sorulana
da "Tamam" diyebilir (5 Ekim'de bir kez oldu); yeniden sorma gereksiz yerde devreye girebilir (ders sırasında
kendi kendine sorulan sorularda). Kullanıcı dördünü tablette deneyip onayladı; bunlarla ilgili bir şikâyet
bildirmedi. Bildirirse önce dökümdeki "… soru yeniden soruldu" satırlarına bakılır.

## Ana sayfadaki üç değişiklik (5-emir-uslup, 6 Ekim)

Üçü birbirinden bağımsız yazıldı. Ayrı hâlleri depoda yoktur; git geçmişindeki deneme sayfalarında yalnızca
birlikte dururlar (`328b400` sürümündeki `deneme.html`: emirler + üslup; `1cf4868` sürümündeki: üçü). Biri
çıkarılacaksa ilgili kod elle ayıklanır ve sonuç yine önce deneme sayfasına konur.

### 1. Emirler

Kullanıcı (6 Ekim): "Bir emir verirsem veya direktif onu kesin yapsin". Gösterdiği sorun: dinleyici bir cevap
verdi, kullanıcı "Devam et", "Son söylediğine devam etsene" dedi; dinleyici sustu. Üsteleyince "Rolüm gereği …
sadece yanlış bilgi olduğunda veya soru sorduğunuzda müdahale ediyorum", "anlatımı tekrar etmiyorum" dedi.

Neden: hazır talimat konuşulacak durumları tek tek sayıyor, bunların dışında "Tamam" dedirtiyor ve "tekrar etme"
diyordu; emir bu durumların arasında yoktu. Sayfa da "Tamam"ı duyurmuyor. 4 Ekim sürümünde de böyleydi; bugünkü
değişikliklerden değildir. Kullanıcı daha önce "gerekirse son dediğini tekrarla derim" demişti; dinleyicinin
emre uyup uymayacağı denenmeden varsayılmıştı.

Yapılan:
- Hazır talimatta emir beşinci durumdur ("Bu beş durumun dışında … Tamam"; "aday istemedikçe … tekrar etme").
- Her talimata (düzenlenmiş olana da) bir not eklenir: her emir yerine getirilir, "Tamam" denmez, rol anlatılmaz.
  "Devam et / son söylediğine devam et / tekrar et": dinleyici konuyla ilgili son sözünü sürdürür ya da baştan
  söyler ("sesiniz geliyor" gibi konu dışı cevabını değil). "Dur / sus / bekle"de yalnızca "Tamam" der.
- Sayfa güvencesi: söz bir emirle bittiyse ve dinleyici yalnızca dolgu ya da onay sözü söylediyse ("Tamam",
  "Tabii") ya da 4 sn hiç ses gelmediyse istek bir kez yazıyla iletilir; "devam et / tekrar et" türünde konuyla
  ilgili son söz de eklenir. Nedeni döküme yazılır ("… istek yeniden iletildi").
- Sayfa neyi emir sayar: son cümle en çok 80 karakterdir ve emir kipiyle biter ("devam et(sene)", "tekrar et",
  "tekrarla", "bir daha söyle", "açıkla", "özetle", "anlat", "say", "sırala", "örnek ver", "soru sor", "hatırlat" …;
  "tekrar eder misin?" ve tek başına "tekrar" da). Dinleyici az önce konuşmuşken "duymadım", "anlamadım" da
  "yeniden söyle" isteği sayılır. "Kontrol et", "değerlendir" gibi emirlerde kısa onay ("Evet, doğru.") cevaptır.
  "Dur / sus / bekle", olumsuzlar ("devam etme") ve anlatım cümleleri ("devam edilir", "tekrarlar") sayılmaz.
- İstek üzerine yinelenen söz notlara ikinci kez yazılmaz; yarıda kalmış not ("… …") tamamlanır.

Bilinen sınır: dinleyici konuşurken söylenen 1,5 sn'den kısa söz, kullanıcının kendi kuralıyla, dinleyici cümlesini
bitirince iletilir. Yani kısa bir "dur" onu anında susturmaz; anında susturmak için daha uzun konuşmak gerekir.
4 Aralık'tan beri geçerli değil: 8a ile kısa bir "dur" da dinleyiciyi hemen susturur.

### 2. Sıcak üslup

Kullanıcı (6 Ekim): dinleyici "daha samimi … ciddi ama … meslektaşmış gibi daha sıcakkanlı, daha doğal, beraber
çalıştığımız bir arkadaş gibi" olsun.

- Her talimata bir üslup notu eklenir: "sen" diye hitap, sıcak ve doğal ses tonu, gündelik Türkçe; ciddiyet korunur,
  övgü ve resmî kalıp yok. Yalnızca nasıl konuştuğunu değiştirir; ne zaman ve ne kadar konuşacağı değişmez.
- "Benzer ses" notundaki örnek "… mi dedin?" oldu.
- Sayfanın üç ayıklayıcısı "sen" diline göre genişletildi: nota alınmayan "… mi dedin / demiştin?" sorusu; "nerede
  kalmıştık" için verilen son bölüme alınmayan "sesin geliyor" cevabı; ders sırasında susturulan "haklısın",
  "doğru söylüyorsun" gibi onaylar (soruya cevapken çalınır).
- Soru çöz bölümünün talimatı değişmedi (oradaki kalıp sözleri sayfa tanıyor).

### 3. Bağlantı

Kullanıcı 6 Ekim 16:58'de deneme sayfasından şu ekranı gönderdi: "Durdu · Google bağlantıyı kapattı · Google'ın
yanıtı: Internal error encountered." Bu yanıtı Google'ın sunucusu verir. Canlı modellerde son haftalarda sık
bildiriliyor; kullanıcının modeli için de var (gemini-3.8-live, 3 Ekim 2026:
https://github.com/google-gemini/gemini-live-api-examples/issues/60). Bildirimlere göre bu hatadan sonra eski
oturumun geri yüklenmesi reddedilebiliyor ya da geri yüklenen oturum yeniden kapanıyor; yeni oturum açılabiliyor.

Bilinmeyenler: hata başlatırken mi çıktı, oturum sürerken mi (kullanıcı yazmadı); emirler ve üslup notlarıyla
uzayan talimatın payı var mı (bir bildirim uzun talimatta sıklaştığını söylüyor; talimat yaklaşık 3,6 bin
karakterden 6,3 bine çıktı). Bu değişiklikler ana sayfaya geçtikten sonra hata belirgin biçimde sıklaşırsa pay var
demektir; o zaman notlar kısaltılır.

Sayfadaki eksik (4 Ekim sürümünde de vardı): oturum sürerken böyle kapanınca sayfa 16 sn içinde 6 kez, hep eski
oturumu geri yükleyerek deniyor, olmazsa duruyordu; başlatırken hiç yeniden denemiyordu.

Yapılan:
- "Google'ın kendi hatası" yalnızca yanıt metninden tanınır ("internal error"). Kod yetmez: Google kota, anahtar ve
  ayar hatalarını da 1011 ile bildirebiliyor; onlar eskisi gibi ele alınır.
- Oturum sürerken: önce eski oturum geri yüklenmeye çalışılır (bağlam kaybolmasın). Google bunu da kendi hatasıyla
  reddederse, ya da geri yüklenen oturum dinleyici tek bir cevabı bile bitiremeden yine aynı hatayla kapanırsa,
  eski oturum bırakılır ve yeni oturum açılır; dinleyiciye dökümün son bölümü verilir. Durmadan önce 10 kez,
  yaklaşık 48 sn denenir.
- Başlatırken: Google kurulumu kendi hatasıyla kapatırsa 3 kez daha denenir.
- İnternet kesintisinde (yanıt gelmez) eski oturum bırakılmaz; bağlantı dönünce geri yüklenir.
- Dökümde neden yazılır: "Google bağlantıyı kapattı (Internal error encountered.). Bağlantı yenilendi."

### Buradan denenemeyen, yalnızca kullanıcının görebileceği şeyler

Dinleyici emre gerçekten uyuyor mu; yazıyla iletilen isteğe de "Tamam" diyebilir (soruda 5 Ekim'de bir kez oldu);
bir anlatım cümlesi emir sanılıp gereksiz yere istek iletilebilir; dinleyici "sen" diyor ve daha sıcak mı; daha çok
konuşmaya başladı mı (ders sırasında gereksiz tepki, uzayan cevaplar). Şikâyet gelirse önce dökümdeki
"… istek yeniden iletildi" satırlarına ve soluk ("susturuldu") satırlara bakılır.

Bağlantı: Google gerçekten hata verdiğinde sayfa kendiliğinden toparlıyor mu. Toparladıysa dökümde "Google bağlantıyı
kapattı (…). Bağlantı yenilendi." satırı olur; yine "Durdu" ekranı gelirse hata 48 sn'den uzun sürmüştür ya da
neden başkadır, o ekranın ve dökümün son satırlarının görüntüsü istenir.

Kullanıcı üçünü tablette deneyip onayladı ("Düzeldi şimdilik"). Emirlerin ve üslubun nasıl çalıştığını ayrıca
anlatmadı; Google'ın hatası bu süre içinde yeniden olup sayfanın toparlayıp toparlamadığı da bilinmiyor.

## Deneme 7-hydrogen (20 Kasım; 27 Kasım'da bırakıldı): iki değişiklik birlikte, ayrı ayrı çıkarılabilir

### 1. Soruları yazıya döken model: Gemini 4 Hydrogen

Hydrogen (`gemini-4-hydrogen`, 12 Kasım 2026) yalnızca yazı üretir, Live API'yi desteklemez. Gemini 4'ün ücretsiz
katmandaki tek modelidir. Google ücretsiz sınırları yayımlamıyor; üçüncü taraflar dakikada 5, günde 20 istek
bildiriyor. 30 sayfalık bir ekleme 10 istek tutar.

- Liste sırası: Hydrogen (önerilen), 3.8 Flash, 3.5 Flash, 3.5 Flash-Lite. Seçili model olmazsa sıradaki denenir.
- Kayıt adı `exmodel2`: eski seçim (`exmodel`) okunmaz, herkes Hydrogen'le başlar. Deneme sarmalı `exmodel2`'yi kopyalar.
- Hydrogen'e `temperature` gönderilmez (yok sayıyor; aralık dışı değer 400 verir). Düşünme düzeyi `medium`: 3.8
  Flash'ın varsayılanı bu; Hydrogen'inki `high` ve daha yavaş. Google düşünme ayarını 400 ile reddederse (iletide
  "thinking") ayar olmadan yeniden denenir.
- Bir istek 150 sn'de yanıt almazsa sıradaki modele geçilir. Önceden "Google'a ulaşılamadı" deyip duruyordu.
- 429'da günlük sınır yalnızca iletiden değil ayrıntılardan da ("PerDay") tanınır ve beklemeden sıradakine geçilir.
  Önceden ileti çoğu zaman tanınmıyor, "30 sn bekle" iki kez bekleniyordu.
- İşi yapan model durum satırına yazılır: "N soru eklendi. Yazıya döken: Gemini 4 Hydrogen." Seçili model
  kullanılamadıysa nedeni de yazılır ("Gemini 4 Hydrogen kullanılamadı: günlük ücretsiz sınır doldu."). Geçerken
  "… kullanılamadı (…); Gemini 3.8 Flash deneniyor…", sürerken "Sorular Gemini 4 Hydrogen ile yazıya dökülüyor…" yazar.
- Yerel testte `&extimeout=` (ms) süreyi kısaltır; yalnızca `?ws=` ile çalışır.

### 2. Kapanan iki canlı model listeden çıktı

`gemini-3.1-flash-live-preview` ve `gemini-2.5-flash-native-audio-preview-12-2025` 17 Kasım 2026'da Gemini API'de
kapandı; yerlerine `gemini-3.8-live` önerildi. Listede 3.8 Live ve 3.8 Live Extended Thinking kaldı.

Eksik de giderildi: listede olmayan bir model kayıtlıysa seçim kutusu 3.8 Live gösteriyor, ama oturum kayıtlı (ölü)
modelle açılıyordu. Artık 3.8 Live kullanılır. Yazı modeli için de aynısı yapıldı.

### Denemeler (sahte Google ile)

`hydrogen_test.py` depoda değildir. Yerel sunucu yazı modeli isteklerine plana göre cevap verir. Deneme sayfası ve
ana sayfa için 65 denetimin hepsi geçti. Denetlenenler:

- Hydrogen isteği: temperature yok, düşünme orta, JSON, görüntü.
- Geçişler:
  - 404 → 3.8 Flash.
  - Günlük sınır → beklemeden 3.8 Flash.
  - Dakikalık sınır → bekleyip yine Hydrogen.
  - Düşünme reddi → ayar olmadan Hydrogen.
  - Süre aşımı → 3.8 Flash.
  - Hepsi uzun sürerse → "Model çok uzun sürdü".
- Kayıt: seçim `exmodel2`'ye yazılır, eski `exmodel` okunmaz.
- Canlı model: kayıtlı 3.1 ya da 2.5 varsa kurulum mesajında `models/gemini-3.8-live` gider; Extended Thinking korunur.
- Deneme sarmalı: notlar bir kez kopyalanır, `tusd.` kayıtlarına yazılmaz.

Aynı denetimler bugünkü ana sayfada Hydrogen ve canlı model maddelerinde başarısız oluyor; yani farkı yakalıyorlar.

Yalnızca kullanıcının görebileceği şeyler:
- Gerçek Google Hydrogen isteğini kabul ediyor mu.
- Üç sayfalık bir istek ne kadar sürüyor.
- Cevap anahtarı olmayan sorularda Hydrogen'in belirlediği cevaplar doğru mu.
- Ücretsiz sınır ne zaman doluyor.

Şikâyet gelirse önce durum satırındaki "Yazıya döken: …" ve "… kullanılamadı: …" kısmına bakılır.

Ana sayfaya geçerken `deneme.html` dosyasından deneme sarmalı çıkarılır: başlık, robots, şerit, sürüm satırı,
TRIAL_ID bloğu, `tusddeneme.` öneki. Sürüm satırı yeni tarihle yazılır. Önceki ana sayfa `cca8692`.

## Ana sayfadaki üç değişiklik (8-sus-dil-itiraz, 27 Kasım; 4 Aralık'ta ana sayfaya geçti), ayrı ayrı çıkarılabilir

Kod bölümleri yama betiğinde ve sayfadaki yorumlarda şu adlarla geçer:
- **ortak** `dropRest`: susturulan cevabın Google'ın hâlâ ürettiği geri kalanı çalınmaz ve yazılmaz (`session.dropTurn`).
  Google "kesildi" ya da "bitti" deyince sıfırlanır. 8a ve 8b kullanır; ikisi birden çıkarılırsa bu da çıkar.
- **8a** hemen sus · **8b** hep Türkçe · **8c** itiraza tepki.

### 8a. Söze girince hemen sus

Neden (kodda bulundu, sahte Google'la ölçüldü):
- 4-toplu'nun 3. maddesi ("Kısa araya girme"): dinleyici ~0,2 sn'de duraklıyor, ama 1,5 sn'den kısa sözde siz susunca
  kaldığı yerden sürüyor; sözünüz o bitince iletiliyordu. Bugünkü ana sayfada 0,25 ve 0,6 sn'lik sözlerde dinleyici
  0,15-0,22 sn'de duraklayıp her seferinde yeniden konuştu.
- Duraklama cezası: bir cevapta iki kez boş yere duraklarsa sonraki cevaplarda hiç duraklamıyordu (iki modda da). Soru
  modunda üçüncü kısa seste duraklamadı; ardından gelen cevapta okuma ancak 0,47 sn'de kesildi.

Yapılan:
- Dinleyici modunda yüksek sesli söz 0,25 sn'yi (`CUT_MS`) bulunca dinleyici hemen ve tamamen susar. Sözünün kalanı
  atılır; sözünüz baştan (öncesindeki ~0,4 sn ile) hemen gönderilir. "Dur", "hı hı", "evet" gibi kısa sözler de susturur.
  0,25 sn'den kısa bir tık susturmaz. Kesilen cevabı istemek için "devam et" ya da "tekrar et" (emir mantığı).
- Duraklama cezası kaldırıldı. Soru modunda okuma eskisi gibi duraklar; 0,5 sn'den kısa seste sürer, uzunsa durur.
- Kısık sesler (eşiğin ancak üstü, sızan yankı) susturmaz. 1,5 sn'den uzun sürerse eskisi gibi gönderilir, kararı
  Google verir.
- Ölçüm (sahte Google, kulaklık gecikmesi hariç): 0,25 sn'lik sözde 0,22-0,27 sn'de, 0,6 sn'lik sözde ~0,22 sn'de
  susuyor; yeniden konuşmuyor.
- Ana sayfada 4-toplu'nun 3. maddesinin ve 5-emir-uslup'taki "Bilinen sınır"ın yerine geçti.

### 8b. Hep Türkçe

Neden: canlı model cevabın dilini her sözde yeniden seçiyor. Kısa ya da gürültülü bir söz başka dil sanılınca o dilde
cevap verebiliyor (https://github.com/openclaw/openclaw/pull/153045; Google forumunda 3.8 Live için de bildiriliyor).
Bu modellerde `speechConfig.languageCode` yok sayılıyor. Google'ın önerisi, talimata "RESPOND IN {DİL}. YOU MUST RESPOND
UNMISTAKABLY IN {DİL}." yazmak. Hazır talimatta yalnızca en sonda "Her zaman Türkçe konuş." vardı; düzenlenmiş talimatta
hiç olmayabilir. Sayfa gelen her dili çalıyordu.

Yapılan:
- `LANG_NOTE` (Google'ın kalıbı ve Türkçe açıklaması) her talimatın en başına kondu: hazır, düzenlenmiş, soru modu.
- Sayfa cevabın dökümüne bakar (`langOf`).
  - Türkçe izi: ç ğ ı ö ş ü İ harfleri ve sık Türkçe sözcükler.
  - Başka dil izi: Latin dışı yazı, "ə" ve başka dillerin sık sözcükleri. Tıpta kısaltma ya da ad olanlar listede yok:
    ALL, AS, OR, WHO, His, von, Le Fort, Non-Hodgkin, os, Y …
- Dinleyici modunda cevap, Türkçe olduğu anlaşılınca çalınır. Belli değilse en çok 1,5 sn bekletilir, sonra çalınır.
  Başka dildeyse hiç çalınmaz; döküme "susturuldu" olarak yazılır.
- Çalan bir cevap da susturulur: son 12 sözcükte en az 3 yabancı sözcük olup hiç Türkçe iz yoksa. Bu, soru modunda,
  düğmeyle sorulan cevaplarda ve cevabın ortasında dil değişirse işe yarar.
- Ardından yazıyla Türkçe söylemesi istenir (ortada kesildiyse "baştan"). Üst üste en fazla iki kez istenir; Türkçe bir
  cevap çalınınca sayaç sıfırlanır. Siz o sırada konuşuyorsanız istenmez.
- Döküme şu satır düşer: "Dinleyici Türkçe dışında bir dilde konuştu (…; duyurulmadı / hemen susturuldu); Türkçe söylemesi
  istendi." Başka dildeki söz notlara yazılmaz.

Bilinen sınırlar:
- İspanyolca, Almanca gibi dillerde yalnızca sık sözcükler tanınır; kısa ve belirsiz bir cevap çalınabilir.
- Türkçe bir cevap yalnızca ilk sözcükleri terimse 1,5 sn'ye kadar gecikir.

### 8c. İtiraza tepki

Neden: Ekim'de eklenen "benzer ses" notu (`HEARING_NOTE`) "Aday 'kromofob dedim' gibi netleştirirse yalnızca 'Tamam'
de" diyordu. Sayfa "Tamam"ı duyurmadığı için itiraz cevapsız kalıyordu. Sayfa yalnızca soruları ve emirleri yeniden
iletiyordu.

Yapılan:
- `HEARING_NOTE` değişti: netleştirme ya da itirazda "Tamam" deyip geçme, kısa bir tepki ver. Yanlış duyduysan kabul
  et ("Haklısın, yanlış duymuşum."); aday gerçekten başka bir şey söylediyse neyi duyduğunu ve doğrusunu söyle.
- Sayfa itirazı tanır (`isObjection`), ama yalnızca dinleyici az önce konuşmuşken.
  - Tanıdıkları: "ben de öyle dedim zaten", "zaten onu söyledim", "öyle dedim ya", "öyle demedim", "yanlış duydun",
    "aynısını söyledim", "X dedim", "X dedim, Y değil".
  - Tanımadıkları: "ben de öyle düşünüyorum", "hocam öyle demişti", "zaten bu yüzden …".
- İtiraza verilen kısa onay ("Haklısın.") çalınır.
- Dinleyici yalnızca "Tamam" derse ya da 4 sn ses gelmezse itiraz bir kez yazıyla iletilir: dinleyicinin son sözü,
  itiraz ve "kısa tepki ver, Tamam deme". Döküme şu satır düşer: "Dinleyici itirazınıza yalnızca “…” dedi (bu
  duyurulmaz); tepki vermesi istendi."
- Kabul cümlesi notlara yazılmaz; ardından bilgi varsa o yazılır.

### Denemeler (sahte Google ve sahte mikrofonla, gerçek zamanlı)

`live8_test.py` ve `patch_8.py` depoda değildir. Sahte mikrofon, düzeyi elle verilen bir tondur. Sahte Google cevap
sesini ve dökümünü, "kesildi" ve "bitti" mesajlarını gönderir.

Sonuçlar:
- 66 denetim deneme sayfasında da ana sayfa kopyasında da geçti.
- Her değişiklik tek başına da denendi: ortak+8a 30/30, ortak+8b 29/29, 8c 17/17.
- Aynı denetimler bugünkü ana sayfada yeni maddelerde başarısız. Eski davranış maddeleri (dolgu susturma, soruyu ve
  emri yeniden iletme, notlar) orada da geçiyor.

Yalnızca kullanıcının görebileceği şeyler:
- Tablette ve Bluetooth kulaklıkla gerçekten hemen susuyor mu (kulaklığın gecikmesi eklenir)?
- Öksürük, sandalye gibi seslerle boş yere susuyor mu?
- Dil kalıbı başka dile geçmeyi azaltıyor mu; dökümde "Türkçe dışında" satırı ne sıklıkla görünüyor?
- İtiraza tepkisi doğal mı; yeniden iletme gereksiz yerde devreye giriyor mu?

Şikâyet gelirse önce dökümdeki "Türkçe dışında", "itirazınıza" ve "susturuldu" satırlarına bakılır.

4 Aralık'ta ana sayfaya geçti: `deneme.html` dosyasından deneme sarmalı çıkarıldı, sürüm satırı "4 Aralık 2026" oldu.
Geri dönmek gerekirse önceki ana sayfa `cca8692`. Biri çıkarılacaksa ilgili kod elle ayıklanır (bölüm adları
yorumlarda geçer) ve sonuç yine önce deneme sayfasına konur.

## Ana sayfadaki iki değişiklik (9-gemini4live, 18 Aralık): canlı model Gemini 4 Live; kapanmış modeller listeden çıktı

Gemini 4 Live (`gemini-4-live`, 2 Aralık 2026) Live API'de çalışan yeni canlı modeldir; 3.8 Live ile 3.8 Live Extended
Thinking'in yerine geçer (düşünme düzeyi aynı modelde seçilir). Üçüncü taraf kaynaklara göre ücretsiz katmanda var
(dakikada 65 bin token; günlük sınır yayımlanmamış), 3.8 Live'dan 3 kattan hızlı (ilk ses 0,39 sn), cevapların çoğu dolgu
sözle başlıyor. Bilinen API farkları (üçüncü taraf deneme): proaktif ses kapatılamaz (`proactiveAudio: false` oturumu
kapatır), duygulu konuşma (`enableAffectiveDialog`) 1007 ile reddedilir, yalnızca ses çıkışı (TEXT 1007). 3.8 Live için
kapanış tarihi açıklanmadı.

Yapılan:
- Model listesinin başına "Gemini 4 Live (önerilen)" geldi; "Gemini 3.8 Live (önceki)" ve Extended Thinking yedek olarak
  kaldı.
- Seçim yeni kayıt adında (`model2`): eski seçim (`model`) okunmaz, herkes 4 Live ile başlar. Eski kayıt silinmez; önceki
  ana sayfaya dönülürse o kendi seçimini bulur.
- Kurulum mesajı değişmedi: düşünme düzeyi gönderilmez (Google'a göre en hızlı ayar), proaktif ses zaten `true` gidiyor,
  duygulu konuşma gönderilmiyordu. 4 Live bir alanı reddederse sayfanın sadeleştirme basamakları eskisi gibi çalışır.
- Yazıya döken model değişmedi (3.8 Flash).
- Deneme sarmalı (`build_deneme.py`): `model2` asıl sayfada yoksa kopyalanmaz, deneme sayfasının kendi seçimi kalır.

Denemeler (sahte Google; `test9.py` depoda değildir): 30 denetim deneme sayfasında ve ana sayfa kopyasında geçti (varsayılan
4 Live, eski kayıtta 3.8 seçiliyken de 4 Live, kurulum alanları, seçim `model2`'ye yazılır ve yeniden açılışta kalır, deneme
sayfası `tusd.` kayıtlarına yazmaz, dolguyla başlayan cevap çalınır ve notlara yazılır, 1007 retten sonra sadeleştirip 4
Live'la bağlanır). Bugünkü ana sayfada yeni maddeler başarısız, eski maddeler geçiyor. 8'in 66 denetimi deneme sayfasında
yine geçti.

Yalnızca kullanıcının görebileceği şeyler:
- Gerçek Google `gemini-4-live`'ı bu anahtarla kabul ediyor mu; ücretsiz sınıra uzun derste takılıyor mu ("Ücretsiz
  kullanım sınırına ulaşıldı").
- Gerçekten daha hızlı mı; Türkçesi ve tıbbi doğruluğu 3.8 kadar iyi mi.
- Dolgu sözler: Türkçe dolgu cevabı biraz geciktirir (ilk anlamlı söz gelince çalınır); İngilizce dolgu ("Okay, so…")
  8b'ye takılır, o cevap susturulur ve Türkçe söylemesi istenir.
- Proaktif ses hep açık: gereksiz yere araya girip girmediği.

Şikâyet gelirse önce dökümdeki "Türkçe dışında", "susturuldu" satırlarına ve durdu ekranındaki Google yanıtına bakılır;
geçici çözüm Ayarlar'dan 3.8 Live'ı seçmektir.

### Ek: kapanmış iki model listeden çıktı (doğrudan ana sayfaya, kullanıcının isteğiyle)

- `gemini-3.1-flash-live-preview` ve `gemini-2.5-flash-native-audio-preview-12-2025` seçenekleri silindi. Liste: 4 Live,
  3.8 Live, 3.8 Live Extended Thinking.
- Kayıtlı model listede yoksa seçim kutusu da oturum da 4 Live kullanır (eskiden kutu başka, oturum kayıtlı ölü modelle
  açılıyordu). `renderSettings` içinde, açılışta.
- Denemeler (`patch_9b.py`, `test9b.py` depoda değildir): kayıtlı 3.1'de oturum 4 Live ile açılır, Extended Thinking
  korunur, liste üç model. 4 Live denetimleriyle birlikte 38/38 (ana sayfa ve deneme kopyası); 8'in 66 denetimi yeni ana
  sayfada geçti. Bugünkü (4 Aralık) ana sayfada yeni maddeler başarısız.

18 Aralık'ta ana sayfaya geçti: sürüm satırı "18 Aralık 2026". Geri dönmek gerekirse önceki ana sayfa `66600c6`.
Kullanıcı yalnızca 4 Live'ı geri almak isterse Ayarlar'dan 3.8 Live'ı seçmesi yeter; kodla geri almak için `patch_9.py`
farkı elle ayıklanır (liste, `model2` kaydı) ve sonuç önce deneme sayfasına konur.
