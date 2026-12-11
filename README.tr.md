# Pitstop

[English](README.md) · **Türkçe**

> Araç yarışı hiç bırakmaz. Ağır iş pistin dışında yapılır, değişim birkaç saniye sürer. Araç çalışmazsa eski
> parçalar geri takılır.

Pitstop, kendi sunucunda çalışan web uygulamaları için bir **Claude Code skill'i**. Projeye başlarken (ya da
sonradan) Claude'a, **senin kod tabanının içine** iki şey kurmayı öğretir:

**1. Yönetim CLI'ı:** Panelde yapabildiğin her şeyi terminalden yaparsın.

```
$ myapp posts publish 42 --dry-run
yapılacak: 42 numaralı yazı yayımlanır · bildirim: hayır
$ myapp users ban 7
onay gerekiyor: --yes ile yeniden çalıştır        (çıkış 3)
$ myapp commands --json | jq '.routes[].cmd'      # yapay zekâ ajanları bunu okur
```

- **Panelin kendi sunucu kodunu** çağırır (yönetici adına çalışır). Yetki, doğrulama ve denetim kaydı tek yerde kalır.
- Her yazma işleminin `--dry-run` önizlemesi var. Silme ve toplu işlemler `--yes` ister.
- Komutlar **sunucudaki listeden (manifest)** gelir: sitede yeni bir uç açınca CLI'da kendiliğinden görünür, CLI'ı yeniden derlemek gerekmez.
- Uçbirimde okunur çıktı, boruya yazarken JSON verir. Çıkış kodları sabit; betikler ve ajanlar bunlara güvenebilir.
- **Admin panelinden eşleme**: paneldeki "CLI erişimi" kartından token üretip `myapp login`'e yapıştırırsın. Ya da
  `myapp login --device` çalıştırıp ekranda çıkan kodu panelde onaylarsın; kopyala-yapıştır gerekmez. Yenilemek
  ya da iptal etmek tek tık. Token işletim sisteminin anahtar deposunda durur, sunucu yalnız özetini tutar.

**2. Sunucuda derleme yapmadan uzaktan güncelleme.**

```
$ myapp ship --yes
derleniyor… 34 sn · yükleniyor 19,8 MB · 20261211-1402
  backing-up → handed-off → preparing → installing → starting
  tamam (site 5,9 sn kapalı kaldı)
```

- Derleme senin bilgisayarında yapılır. Küçük sunucu yalnız dosyaları değiştirir.
- Paket sha256 ile doğrulanır, hiçbir şeye dokunmadan önce veritabanı yedeklenir.
- Küçük, yerel bir **bekçi**, site açıkken hazırlığı yapar. Sonra siteyi birkaç saniye durdurur, yalnız değişen
  dosyaları kopyalar, yeni göç varsa göçü çalıştırır ve sağlık kontrolü yapar.
- Site sağlıklı açılmazsa **kendiliğinden geri döner**. Bekçi yarıda çökerse, açılınca kaldığı yerden toparlar.
- Kendini günceller (çıkış kodu 75) ve çöken siteyi yeniden açar. Elle zip kurulumu da yedek yol olarak çalışmaya devam eder.

**3. Çevresindeki her şey.** Botlar ve arka plan işçileri aynı paketle gider, yeni sürüm gelince kendilerini
yeniden başlatır. `myapp release android app.apk` mobil ya da masaüstü sürümü yayımlar, uygulamalar kendini
buradan günceller. Veri yamaları tekrar çalıştırılabilir ve sağlıklı bir gönderimden sonra uygulanır. Uzun işler
başlatılıp izlenebilir. Denetim kaydı "bunu kim değiştirdi?" sorusunu yanıtlar. Üretilen
`docs/cli-for-agents.md` de "Claude düzeltsin" demeyi güvenli kılar.

Ürettiği her şey **Türkçe ve İngilizce**: CLI yardımı, mesajlar, API hataları, bekçi günlüğü.

## Neden kütüphane değil de skill?

Her projenin oturum sistemi, paneli, veritabanı ve sunucusu farklı. Bir kütüphane bunların hepsini tahmin etmek
zorunda kalır. Skill ise depoyu okuyup parçaları senin yığınında, senin düzeninde kurar. Zor kısmı da yanında
taşır: [sözleşmeler](skills/pitstop/reference/contract.md) ve bir kere canlıyı düşürmüş
[dersler](skills/pitstop/reference/lessons.md) (webpack derlemesinde Windows yol sızıntısı, proxy'nin gövdeyi
10 MB'ta kesmesi, Cloudflare'in 100 sn sınırı, her dosya kopyasını yavaşlatan virüs tarayıcısı…).

## Kurulum

Eklenti olarak:

```
/plugin marketplace add oktayyavuz/pitstop
/plugin install pitstop@pitstop
```

Ya da klasörü kopyala:

```bash
git clone https://github.com/oktayyavuz/pitstop
cp -r pitstop/skills/pitstop ~/.claude/skills/
```

## Kullanım

Projende Claude'a şöyle bir şey söyle:

- "Bu projeye pitstop kur: yönetim CLI'ı ve uzaktan güncelleme. Sunucu Cloudflare arkasında bir Windows VDS."
- "Bu uygulamaya yönetim CLI'ı ekle" (yalnız 1. kısım)
- "Siteyi sunucuda derleme yapmadan güncellemek istiyorum" (yalnız 2. kısım)

Claude depoyu okur ve yalnız göremediklerini sorar (sunucunun işletim sistemi, önünde ne olduğu, CLI'ın adı).
Kısa bir plan yazar, sen onaylayınca kurar. Sunucuya dokunmadan önce her şeyi yerelde kanıtlar: denemeler,
taşıma testi ve geri dönmesi gereken, bilerek bozulmuş bir paket.

## İçinde ne var

```
skills/pitstop/
  SKILL.md                   Claude'un izlediği akış ve kurallar
  reference/admin-cli.md     yönetim API'si + CLI tasarımı (uç tablosu, manifest, anahtar, çıkış kodları)
  reference/remote-update.md paketle → yükle → teslim et, yığına göre notlar
  reference/watchdog.md      bekçi: gözetim + kurulum algoritması, Windows ve Linux
  reference/contract.md      dosyalar, ortam değişkenleri, aşamalar, HTTP: parçalar nasıl konuşur
  reference/beyond.md        yan programlar, uygulama sürümleri, veri yamaları, işler, asistan rehberi
  reference/first-install.md sunucuya tek elle kurulum
  reference/lessons.md       bir kere canlıyı bozmuş şeyler
```

En iyi uyum: Windows ya da Linux sunucuda Next.js (+ Prisma/SQLite). Tasarım, bir klasöre derlenen her çatıya taşınabilir.

Skill dosyaları İngilizce yazıldı (Claude en tutarlı böyle çalışıyor). Claude seninle Türkçe konuşur, ürettiği
araçlar da iki dilli olur.

## Güvenlik

- Claude anahtarını hiç görmez. Anahtarı kendi bilgisayarında üretirsin, sunucu yalnız sha256 özetini saklar.
- Canlıya gönderim her seferinde sana sorulur.
- Her hata yolu çalışan bir siteyle biter. Göçler kendiliğinden geri alınamaz, bu yüzden geri dönüş mesajı veritabanı yedeğinin adını söyler.

## Lisans

MIT
