# Video Döngü 🎬🔒

Seçtiğiniz klasördeki videoları **karışık sırayla, sürekli döngüde** oynatan, **çocuk kilitli** bir Android uygulaması.
Eski tabletleri çocuklar için bir "video ekranına" dönüştürmek amacıyla yapıldı: tablet şarja takılınca video başlar,
çocuk kilidi aktifken çocuk uygulamadan çıkamaz, videoyu değiştiremez, ayarları kurcalayamaz.

Proje iki ayrı uygulamadan oluşur:

| Uygulama | Klasör | Android sürümü | Paket adı | İndir |
|---|---|---|---|---|
| **Video Döngü (Android 4+)** | `app_legacy/` | Android 4.4 KitKat ve üstü | `io.github.mehmet_cizmeci.videoloop.legacy` | [Releases](../../releases) → `VideoDongu-Android4.4+.apk` |
| **Video Döngü** | `app/` | Android 8.0 Oreo ve üstü | `io.github.mehmet_cizmeci.videoloop` | [Releases](../../releases) → `VideoDongu-Android8+.apk` |

> **Hangisini kurmalıyım?** Cihazınız Android 8 veya daha yeniyse **Android 8+** sürümünü kurun.
> Android 4.4 – 7.x cihazlar için **Android 4+** sürümünü kurun. İki uygulama aynı cihaza birlikte de kurulabilir.

---

## ✨ Özellikler

- **Sürekli oynatma:** Seçilen klasördeki tüm videolar karışık sırayla oynatılır; liste bitince yeniden karıştırılıp baştan başlar.
- **Desteklenen biçimler:** `.mp4`, `.mkv`, `.3gp`, `.webm`, `.mov`, `.avi` (cihazın oynatabildiği kodekler).
- **Açılışta otomatik başlama:** Cihaz açıldığında uygulama kendiliğinden açılır ve oynatmaya başlar.
- **Şarj davranışı:**
  - 🔌 Şarj takılınca ekran açılır ve video kaldığı yerden devam eder.
  - 🔋 Şarj çıkarılınca 30 saniyelik geri sayım başlar; süre dolunca video durur ve ekran kapanır (cihaz yöneticisi yetkisi gerekir).
- **Ekran açık kalır**, kilit ekranının üstünde de görüntülenir.
- **Güç tuşu:** Güç tuşuna kısa basılıp ekran kapatılınca video duraklar; ekran açılınca kaldığı yerden devam eder.
- **Kumanda / kulaklık desteği:** Bluetooth/USB kumanda veya kulaklıktaki medya tuşları
  (oynat/duraklat, sonraki, önceki, durdur) **çocuk kilidi aktifken de** çalışır.
- **Duraklatma kalıcıdır:** Duraklatılan video; kilitlendiğinde, ekran açıldığında veya pencere değiştiğinde kendiliğinden başlamaz.
- **🔒 Çocuk kilidi** (ayrıntılar aşağıda).
- **Kontroller (kilit açıkken):** oynat/duraklat, önceki/sonraki video, ilerleme çubuğu, ses ve parlaklık düğmeleri, klasör değiştirme.
- **Hareketler (kilit açıkken):** ekranın sol/sağ yarısına çift dokunma = önceki/sonraki video;
  sol yarıda yukarı-aşağı kaydırma = ses, sağ yarıda = parlaklık.
- **Sistem optimizasyonu (isteğe bağlı):** İlk açılışta sorulur; kabul edilirse arka plandaki gereksiz uygulamalar kapatılarak eski cihazlarda takılma azaltılır.

---

## 🔒 Çocuk Kilidi

Uygulama **kilitli başlar**. Kilit aktifken:

- Video **tam ekrandır ve her şeyin üstünde durur**; küçülmez, üzerine hiçbir kontrol gelmez.
- Ekrana yapılan dokunmalar, kaydırmalar ve çift dokunmalar **hiçbir şey yapmaz** (sadece "Çocuk Kilidi AKTİF" yazısı görünür).
- **Geri ◁**, **Ana Ekran ○** ve **Son Uygulamalar ▢** tuşları videoyu kapatamaz.
- Bildirim paneli kapatılır.
- Kumandanın medya tuşları ve ses tuşları çalışmaya devam eder.

### Kilidi açmak
Ekrana **art arda 5 kez** hızlıca dokunun (dokunuşlar arası en fazla yarım saniye). Kilit açılınca kontroller görünür.
Birden fazla parmakla dokunma sayılmaz, böylece çocuğun avuç içiyle basması kilidi açmaz.

### Kilit açıkken
Üst çubukta **⚙ Ayarlar** (video klasörü, otomatik kilit süresi, sistem optimizasyonu, izinler, telefon ayarları) ve
**✕ Çıkış** düğmeleri vardır. *Çık*: video durur, şarj takılınca veya cihaz açılınca uygulama yine başlar.
*Tamamen kapat*: arka plan hizmeti de durur.

### Tekrar kilitlemek
Kilit açıkken sağ üstteki **"🔓 Kilitle"** düğmesine dokunun (kontroller gizliyse önce bir kez ekrana dokunup gösterin)
ya da ekrana art arda 5 kez dokunun.

### Otomatik kilit
Kilit açıkken ekrana veya kumandaya **30 saniye** (Ayarlar'dan 1 dk / 5 dk / kapalı yapılabilir) dokunulmazsa çocuk kilidi kendiliğinden devreye girer
("30 sn dokunulmadı" yazısı görünür). Her dokunuş ya da tuş bu süreyi yeniden başlatır.
Klasör seçici veya başka bir pencere açıkken otomatik kilit beklemeye alınır.

### Nasıl çalışıyor?
| | Android 4+ sürümü | Android 8+ sürümü |
|---|---|---|
| Tam ekran üst pencere | ✅ Tüm uygulamaların, ana ekranın ve Son Uygulamalar'ın üstünde | ✅ Tüm uygulamaların üstünde |
| Ekran sabitleme (Screen pinning) | — (Android 4.4'te yok) | — (v1.4'ten itibaren kullanılmaz) |
| Gereken izin | Kurulumda otomatik verilir | "Diğer uygulamaların üzerinde göster" (uygulama ilk açılışta ister) |

---

## 📲 Kurulum

1. Bu sayfanın sağındaki **Releases** bölümünden cihazınıza uygun APK'yı indirin.
2. Cihazda **bilinmeyen kaynaklardan uygulama yüklemeye** izin verin
   (Android 8+: indirme yaptığınız uygulama için *Ayarlar → Uygulamalar → Özel uygulama erişimi → Bilinmeyen uygulamaları yükle*;
   Android 4.4: *Ayarlar → Güvenlik → Bilinmeyen kaynaklar*).
3. APK'yı açıp yükleyin.

> **İmza:** v1.2 ve önceki APK'lar Android'in hata ayıklama (debug) anahtarıyla imzalıdır. Sonraki sürümden (v1.3) itibaren
> APK'lar kalıcı **yayın anahtarıyla** imzalanır; bundan sonraki tüm sürümler birbirinin üzerine güncelleme olarak kurulabilir.
> Cihazınızda v1.2 veya öncesi varsa, v1.3'ü kurmadan önce eski uygulamayı **bir kez kaldırın** (imza değiştiği için Android
> "Uygulama yüklenmedi" der). Yayın sertifikası SHA-256 parmak izi:
> `d5:b4:81:9f:d5:03:7c:74:fa:4b:17:19:08:4d:b9:6b:00:cd:d2:ed:2d:67:af:bb:50:e3:0a:c0:55:b3:10:e3`
> ([doğrulama ve ayrıntılar](docs/IMZALAMA.md)). Uygulama Google Play'de değildir; Play Protect bir uyarı gösterebilir.

> **v1.4 ve öncesinden geçiş:** v1.5'te uygulamanın paket adı değişti (`com.example.videoloop` →
> `io.github.mehmet_cizmeci.videoloop`). Android bunu ayrı bir uygulama sayar: v1.5'i kurun, izinleri ve klasörü yeniden
> verin, sonra eski uygulamayı kaldırın (önce *Ayarlar → Güvenlik → Cihaz yöneticisi uygulamaları* bölümünden devre dışı
> bırakın). İkisi birlikte açık kalmamalıdır.

### İlk açılışta
1. **Sistem optimizasyonu** sorusuna Evet/Hayır deyin.
2. **Cihaz yöneticisi** yetkisini etkinleştirin (şarj çıkarılınca ekranı kapatabilmek için).
3. **Android 8+:** "Diğer uygulamaların üzerinde göster" iznini açın (tam ekran çocuk kilidi için).
4. **Video klasörünü seçin** (kilit bu aşamada devreye girmez, klasörü rahatça seçebilirsiniz).

Bu adımlardan sonra videolar oynamaya başlar ve çocuk kilidi aktif olur.

---

## 🔑 İzinler

| İzin | Neden |
|---|---|
| Cihaz yöneticisi (`BIND_DEVICE_ADMIN`, `force-lock`) | Şarj çıkarılınca ekranı kilitleyip cihazı uyutmak |
| Diğer uygulamaların üzerinde göster (`SYSTEM_ALERT_WINDOW`) | Kilitliyken videoyu her şeyin üstünde tam ekran göstermek |
| Açılışta başlama (`RECEIVE_BOOT_COMPLETED`) | Cihaz açılınca uygulamayı otomatik başlatmak |
| Ön plan servisi (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`) | Şarj takılma/çıkarılma olaylarını arka planda dinlemek ("Video Döngü çalışıyor" bildirimi) |
| Ekranı açık tutma (`WAKE_LOCK`) | Şarj takılınca ekranı uyandırmak |
| Arka plan uygulamalarını kapatma (`KILL_BACKGROUND_PROCESSES`) | İsteğe bağlı sistem optimizasyonu |
| Durum çubuğu (`EXPAND_STATUS_BAR`) | Kilitliyken bildirim panelini kapatmak (Android 11 ve öncesi) |
| Depolama okuma (sadece Android 4+ sürümü) | Video klasörünü okumak |

Uygulama **internet izni istemez**; hiçbir veri toplamaz veya göndermez.

---

## 🎞️ Video biçimleri (önemli)

Video Döngü, videoları cihazın **kendi video çözücüsüyle** oynatır. Cihaz bir videonun biçimini çözemiyorsa
**ses gelir ama görüntü gelmez** (ekran siyah kalır). Bu durum uygulamadan değil, videonun biçiminden kaynaklanır.

- **AV1:** YouTube son yıllarda videoları çoğunlukla AV1 biçiminde sunuyor. **Android 9 ve öncesi AV1 oynatamaz.**
- **1080p ve 60 fps:** Eski ve düşük güçlü cihazlar (ör. MediaTek MT6737 işlemcili telefonlar, eski tabletler)
  1080p'yi veya 60 fps'i kaldıramayabilir.
- **Her cihazda çalışan biçim:** **H.264 (MP4), en fazla 720p, en fazla 30 fps, AAC ses.**

**En kolay yol:** ücretsiz [Video Müzik İndirici](https://github.com/mehmet-cizmeci/video-muzik-indirici) (2.1 ve üstü)
varsayılan **Android uyumlu** modunda videoları zaten H.264 / 720p / 30 fps MP4 olarak indirir ve dosya adlarındaki
emojileri temizler. Elinizdeki videoları aynı uygulamanın **MP4 Dönüştürücü** penceresiyle tek tıkla bu biçime çevirebilirsiniz
(orijinallere dokunmaz).

Başka bir indirici kullanıyorsanız **H.264 / MP4 ve 720p** seçin. Komut satırından dönüştürmek için
ücretsiz [ffmpeg](https://ffmpeg.org/) ile:

```bash
ffmpeg -i girdi.mp4 -map 0:v:0 -map 0:a:0? -vf "scale=-2:'min(720,ih)',fps=30,format=yuv420p" -c:v libx264 -profile:v main -level 3.1 -preset veryfast -crf 23 -c:a aac -b:a 128k -movflags +faststart cikti.mp4
```

**Dosya adlarında emoji:** Android 4.4 cihazlarda indirilen bazı dosyaların adındaki emojiler bozuk kodlanabiliyor ve
Android 8.1, böyle tek bir dosya yüzünden bütün klasörü listeleyemiyor (klasör seçicide "İçerik şu anda yüklenemiyor").
Bu durumda o dosyaların adından emojileri silin (Video Müzik İndirici'nin **Adları düzelt** seçeneği bunu kendiliğinden yapar).

---

## ⚠️ Bilinen sınırlamalar

- **Android 4.4:** Alttan yukarı kaydırınca alttaki 3 sistem düğmesi bir an görünebilir; Android 4.4 normal bir uygulamanın
  bu çubuğun üstüne çıkmasına izin vermez. Düğmelere basılsa bile video yerinden oynamaz.
- **Android 4.4:** Kilitliyken Ana Ekran'a basıldıysa, kilit açıldıktan sonra uygulamanın öne gelmesi Android kuralı gereği
  en fazla 5 saniye gecikebilir.
- **Android 8+:** Ekran sabitleme kullanılmaz (onay penceresi çıkmasın diye). "Diğer uygulamaların üzerinde göster" izni
  verilmezse çocuk Ana Ekran tuşuyla uygulamadan çıkabilir; izni mutlaka verin (kilit açıkken ⚙ Ayarlar → Üstte gösterme izni).
- **Android 12+:** Bildirim paneli video penceresinin üstüne çekilebilir; panel açılsa da video yerinde kalır.
- **Android 8+:** "Diğer uygulamaların üzerinde göster" izni verilmezse kilit, ekran sabitleme ve dokunma engeliyle çalışmaya devam eder.
- Android 12 ve üstünde uygulamalar bildirim panelini kendileri kapatamaz; bu sürümlerde paneli ekran sabitleme engeller.

---

## 📝 Sürüm geçmişi

### v1.5
- Paket adı `io.github.mehmet_cizmeci.videoloop` oldu; eski sürümün üzerine güncellenmez (bkz. [Kurulum](#-kurulum)).
- Proje MIT lisansıyla lisanslandı.
- F-Droid için mağaza bilgileri ve derleme ayarları eklendi ([ayrıntılar](docs/FDROID.md)).

### v1.4
- **Araç / Bluetooth kontrolü (Android 8+):** Araç multimedya sistemi, Bluetooth kulaklık ve kumandadan oynat, duraklat,
  sonraki ve önceki komutları artık çalışıyor (çocuk kilidi aktifken de). Araç ekranında video adı görünür.
- **"Ekran sabitlendi" penceresi kaldırıldı:** Uygulama artık ekran sabitleme kullanmıyor; ekranın yarısını kaplayan
  "Hayır, teşekkürler / Anladım" penceresi hiç çıkmaz. Kilit, tam ekran video penceresiyle sağlanır
  ("Diğer uygulamaların üzerinde göster" izni verilmelidir).
- **Kilit açıkken Ayarlar ve Çıkış:** üst çubukta **⚙ Ayarlar** (klasör, otomatik kilit süresi 30 sn / 1 dk / 5 dk / kapalı,
  sistem optimizasyonu, üstte gösterme izni, telefon ayarları) ve **✕ Çıkış** (Çık / Tamamen kapat) düğmeleri.
- **Ortadaki düğmeler ekrana göre ölçeklenir:** oynat/duraklat düğmesi ekranın kısa kenarına göre boyutlanır
  (dikey ve yatayda); ekran döndürülünce video baştan başlamaz.
- Üst ve alt kontrol çubukları saat ve gezinme çubuğunun altında kalmıyor.

### v1.3
- APK'lar artık kalıcı yayın anahtarıyla imzalı (bkz. [Kurulum](#-kurulum); v1.2'den geçerken eski uygulamayı bir kez kaldırın).
- Düzeltme: Bazı cihazlarda (ör. MediaTek işlemcili telefonlar) çocuk kilidi aktifken **ses gelip görüntü gelmemesi** giderildi.
- Video klasörü tek sorguyla listeleniyor; 50+ videolu klasörler çok daha hızlı açılıyor.
- Klasör okunamazsa "video bulunamadı" yerine nedenini anlatan bir uyarı gösteriliyor.
- Android 8+: Klasör seçici dahili depolamayı gösterecek ve son seçilen klasörde açılacak şekilde başlatılıyor.
- Dar ekranlı telefonlarda alttaki düğme sırası artık yana kaydırılabiliyor (📁 klasör düğmesi ekran dışında kalmıyor).
- README'ye "Video biçimleri" bölümü eklendi (AV1 / 1080p / 60 fps uyarısı).

### v1.2
- Android 4.4: Kumandanın medya tuşları, kumandayla video değiştirildikten sonra da çalışıyor (önceki sürümde tuşlar başka uygulamalara gidebiliyordu).
- HP Slate 7 HD tablette test edildi.

### v1.1
- Güç tuşuyla ekran kapatılınca video artık arka planda oynamaya devam etmiyor; ekran açılınca kaldığı yerden devam ediyor.
- Kumanda medya tuşları çocuk kilidi aktifken de çalışıyor.
- Duraklatılan video, çocuk kilidi tekrar açıldığında kendiliğinden başlamıyor.
- Yeni: Kilit açıkken 30 saniye dokunulmazsa çocuk kilidi otomatik olarak devreye giriyor.
- Düzeltme: Video yüklenirken duraklatılırsa yüklenince kendiliğinden başlamıyor.
- Düzeltme: Hiçbir video açılamadığında (örn. hafıza kartı hazır değilken) uygulama çökmüyor; 10 saniye sonra yeniden deniyor.

### v1.0
- İlk sürüm: sürekli video döngüsü, çocuk kilidi (5 dokunuşla açma), şarj davranışı, açılışta başlama.

---

## 🛠️ Kaynak koddan derleme

Gereksinimler: Android Studio (Gradle ve JDK 17+ ile birlikte gelir), Android SDK 34.

```bash
git clone https://github.com/mehmet-cizmeci/videoloop.git
cd videoloop
./gradlew :app:assembleDebug :app_legacy:assembleDebug
```

APK'lar şu klasörlerde oluşur:
- `app/build/outputs/apk/debug/app-debug.apk` (Android 8+)
- `app_legacy/build/outputs/apk/debug/app_legacy-debug.apk` (Android 4.4+)

Yayın (release) APK'ları için:

```bash
./gradlew assembleRelease
```

Çıktılar `app/build/outputs/apk/release/` ve `app_legacy/build/outputs/apk/release/` klasörlerindedir. Yayın anahtarı
(`%USERPROFILE%\.imza\videoloop-imza.properties`) bilgisayarda varsa APK'lar onunla imzalanır, yoksa imzasız çıkar (denemek için `assembleDebug` kullanın).
Anahtar ve parolalar depoda **bulunmaz**. Ayrıntılar: [Dijital İmza Rehberi](docs/IMZALAMA.md).

### Proje yapısı
```
videoloop/
├── app/                 Android 8+ sürümü (klasör seçimi: Storage Access Framework)
│   └── src/main/java/com/example/videoloop/
│       ├── MainActivity.kt      Oynatıcı, kontroller, çocuk kilidi
│       ├── VideoLoopService.kt  Şarj olaylarını dinleyen ön plan servisi
│       ├── BootReceiver.kt      Açılışta başlatma
│       ├── PowerReceiver.kt     Şarj takılma/çıkarılma
│       └── AdminReceiver.kt     Cihaz yöneticisi
└── app_legacy/          Android 4.4+ sürümü (dahili klasör seçici)
    └── src/main/java/com/example/videoloop/legacy/   (aynı yapı)
```

Her iki uygulamanın arayüzü kodla oluşturulur (XML yerleşim dosyası yoktur).

---

## 📄 Lisans

[MIT](LICENSE) © 2026 mehmet-cizmeci
