# F-Droid

Bu belge **Video Döngü (Android 8+, `app/`)** uygulamasının F-Droid ana deposuna başvurusu içindir.

## Durum

| Şart | Durum |
|---|---|
| Özgür lisans | ✅ MIT (`LICENSE`) |
| Benzersiz uygulama kimliği | ✅ `io.github.mehmet_cizmeci.videoloop` (v1.5 ve sonrası) |
| Yalnızca özgür bağımlılıklar | ✅ AndroidX ve Jetpack Compose (Apache-2.0) |
| Mağaza metinleri ve simge | ✅ `fastlane/metadata/android/` |
| Ekran görüntüleri | ⏳ `fastlane/metadata/android/en-US/images/phoneScreenshots/1.png`, `2.png` … |
| `v1.5` etiketi | ✅ |
| En az 6 ay açık geliştirme | ⏳ depo 26 Ekim 2026'da açıldı; süre 26 Nisan 2027'de dolar. İstisna: kullanıcısı olduğunun gösterilmesi |

Kurallar: [Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/) ·
[Quick Start Guide](https://f-droid.org/docs/Submitting_to_F-Droid_Quick_Start_Guide/)

## Başvuru

1. GitLab hesabıyla [fdroiddata](https://gitlab.com/fdroid/fdroiddata) deposunu çatallayın (fork).
2. Yeni bir dalda `metadata/io.github.mehmet_cizmeci.videoloop.yml` dosyasını aşağıdaki içerikle oluşturun.
   `commit` satırına `git rev-parse v1.5^{commit}` çıktısını yazın.
3. Çatalda çalışan CI denetimleri yeşil olunca merge request açın.

```yaml
Categories:
  - Local Media Player
  - Multimedia
License: MIT
AuthorName: mehmet-cizmeci
SourceCode: https://github.com/mehmet-cizmeci/videoloop
IssueTracker: https://github.com/mehmet-cizmeci/videoloop/issues
Changelog: https://github.com/mehmet-cizmeci/videoloop/releases

AutoName: Video Döngü

RepoType: git
Repo: https://github.com/mehmet-cizmeci/videoloop.git

Builds:
  - versionName: '1.5'
    versionCode: 7
    commit: ETIKETIN_TAM_COMMIT_KIMLIGI
    subdir: app
    gradle:
      - yes

AutoUpdateMode: Version
UpdateCheckMode: Tags
CurrentVersion: '1.5'
CurrentVersionCode: 7
```

F-Droid kendi derlediği APK'yı kendi anahtarıyla imzalar. Bu yüzden GitHub'dan kurulan sürüm ile F-Droid sürümü
birbirinin üzerine güncellenmez; birinden diğerine geçerken uygulama bir kez kaldırılıp yeniden kurulur.

## Her yeni sürümde

1. `app/build.gradle.kts` içinde `versionCode` ve `versionName` değerlerini artırın.
2. `fastlane/metadata/android/{en-US,tr-TR}/changelogs/<versionCode>.txt` ekleyin (en fazla 500 karakter).
3. `v<versionName>` etiketini gönderin. Kabulden sonra F-Droid yeni etiketi kendisi bulur.
