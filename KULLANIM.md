# Akrep 07 kullanım kılavuzu

[English](GUIDE.md)

> **Araştırma sürümüdür.** Bağımsız denetimden geçmemiştir. Gerçek sırları, hasta verilerini veya önemli sistemleri korumak için kullanmayın.

## 1. Kurulum

1. Program paketi herkese açık indirmeye sunulmaz. Erişim talebi için [README'deki iletişim bilgilerini](README.md) kullanın; paket proje sahibinin onayıyla paylaşılır.
2. Dosyaya sağ tıklayıp **Tümünü ayıkla** deyin. Program sıkıştırılmış dosyanın içinden çalışmaz.
3. **AkrepStudyosu.exe** dosyasına çift tıklayın.

Kurulum programı yoktur. Silmek için klasörü silmeniz yeterlidir. Pencere ayarları `%LOCALAPPDATA%\AkrepStudyosu` klasöründe tutulur, onu da silebilirsiniz.

**Windows uyarı gösterirse:** Program yeni olduğu için "Windows bilgisayarınızı korudu" yazısı çıkabilir. Önce dosyanın SHA-256 özetini yayın sayfasındakiyle karşılaştırın:

```
Get-FileHash .\indirdiginiz-dosya.zip
```

Özet aynı değilse açmayın. İş yeri bilgisayarınız programı engelliyorsa korumayı kapatmayın, bilgi işlem biriminize danışın.

## 2. Ne gerekir?

| İş | Gereken |
|---|---|
| Yazmak, **Kanıtla**, SPARK Ada kodu ve DO-178C raporu | Yalnızca bu paket |
| **Kanıtla & Çalıştır** | Ayrıca Rust |
| Üretilen Ada kodunu denetlemek ve ikinci kez kanıtlamak | Ayrıca GNAT, GPRbuild ve GNATprove |
| **Yörük AI** açıklaması | Kendi bilgisayarınızda çalışan bir dil modeli |

Stüdyo Chrome'da ayrı pencerede, Firefox'ta normal pencerede açılır. İkisi de yoksa Edge kullanılır. Sağ üstteki düğme dili değiştirir. Pencereyi kapatınca program da kapanır; Firefox'ta bu yaklaşık üç dakika sürer.

## 3. İlk beş dakika

1. Ders 1'i yükleyin ve **Kanıtla** deyin. Yeşil **KANITLANDI** yazısını görün.
2. `gerektirir` ile başlayan satırı silin, yeniden **Kanıtla** deyin. Bu kez reddedilir.
3. Aşağıdaki tabloda karşı örneğe bakın: kodu bozan gerçek sayılar oradadır.
4. Satırı geri koyun. Yeniden kanıtlanır.

Bu dört adım dilin bütün fikridir: **söz ver, kanıtla, bozulursa nedenini gör, düzelt.**

## 4. Kendi fonksiyonunuzu yazmak

Örnek: Bir yüzdeyi 100 ile sınırlamak.

```
fonk yuzde_sinirla(x: u32) -> u32
    sağlar sonuç <= 100
    sağlar x <= 100 ==> sonuç == x
{
    eğer x > 100 { döndür 100; }
    döndür x;
}
```

İki söz var. Birincisi sonucun 100'ü geçmeyeceğini, ikincisi uygun bir değerin değiştirilmeyeceğini söyler. Yalnızca birincisini yazsaydınız, her zaman 0 döndüren bir fonksiyon da kanıttan geçerdi. **Kanıt, yazdığınız söz kadar güçlüdür.**

İyi bir söz yazmak için kendinize sorun:

- Sonuç hangi aralıkta olmalı?
- Sonuç, girdilerle nasıl ilişkili?
- Hangi durumda hiçbir şey değişmemeli?
- Bu sözü tutan ama işe yaramayan bir fonksiyon yazılabilir mi? Yazılabiliyorsa söz eksiktir.

## 5. Yapay zekâ ile birlikte kullanmak

1. Yapay zekâya bu kılavuzu ve bir dersin kodunu verin.
2. Sözleri (`gerektirir`, `sağlar`) **siz** yazın veya dikkatle okuyun.
3. Kodu ona yazdırın, **Kanıtla** deyin.
4. Hata çıkarsa iletiyi ve karşı örneği ona geri verin.

Kanıt geçsin diye sözün zayıflatılmasına izin vermeyin. **Varsayım Yasağı** açık kalsın; kapalıyken kanıtlanmamış bir bilgi doğru sayılabilir.

## 6. Temel kelimeler

| Türkçe | İngilizce | Anlamı |
|---|---|---|
| `fonk` | `fn` | Fonksiyon |
| `değer` / `değişken` | `let` / `var` | Değişmeyen / değişebilen değer |
| `eğer` / `değilse` | `if` / `else` | Koşul |
| `her` / `döngü` | `for` / `while` | Tekrar |
| `gerektirir` | `requires` | Başlamadan önce doğru olması gereken |
| `sağlar` | `ensures` | Sonuç için verilen söz |
| `değişmez` | `invariant` | Döngünün her adımında doğru kalan |
| `azalır` | `decreases` | Döngünün biteceğini gösteren ölçü |
| `gizli` | `secret` | Anahtar veya parola gibi sır |

İki dilin kelimeleri aynı dosyada karışık kullanılabilir. Tam liste **5. Kılavuz & 9 Ders** bölümündedir.

## 7. Gizli veri

`gizli` işaretli veriyle koşul yazılamaz, dizide sıra seçilemez, `/` ve `%` yapılamaz, ekrana yazdırılamaz. Bunlar çalışma süresini değiştirip sırrı ele verebilir. Koşul yerine `seç` kullanın.

## 8. Sık karşılaşılan durumlar

| Ne görüyorsunuz? | Ne yapmalı? |
|---|---|
| "taşma olabilir" | `gerektirir` ile üst sınır koyun veya daha büyük tür kullanın |
| "dizi sınırı aşılabilir" | Sıra numarasının uzunluktan küçük olduğunu `gerektirir` veya `değişmez` ile yazın |
| "döngü değişmezi korunmayabilir" | `değişmez` satırı eksik ya da yanlış |
| "sonkoşul sağlanmayabilir" | Karşı örneğe bakın. Kod yanlış olabilir, söz yanlış olabilir, ara bilgi eksik olabilir |
| "Z3 bulunamadı veya çalıştırılamadı" | `z3.exe` aynı klasörde olmalı. Güvenlik yazılımınız engellemiş olabilir |
| Kanıtla çalışıyor, Çalıştır çalışmıyor | Rust kurulu değildir |
| `VCRUNTIME140.dll` veya `MSVCP140.dll` bulunamadı | Microsoft'un [Visual C++ x64 paketini](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) kurun. Store sürümünde gerekmez |
| Kanıt çok uzun sürüyor | **Durdur** deyin, fonksiyonu parçalara bölün |

## 9. Sık sorulan sorular

**Kodum internete gider mi?**
Kanıt kendi bilgisayarınızda yapılır. Stüdyo yalnızca `127.0.0.1` adresinde çalışır. Yörük AI'yi açarsanız kodunuz, sizin belirlediğiniz model sunucusuna gider.

**Kanıtlandıysa hata olamaz mı?**
Olabilir. Yazmadığınız söz denetlenmez. Derleyicide, çözücüde veya Rust'ta hata bulunabilir.

**Ürünümde kullanabilir miyim?**
Üretilen kodu kendi programlarınızda dağıtabilir ve satabilirsiniz. Ancak bu bir araştırma sürümüdür; ürüne girecek kodu ayrıca bağımsız olarak denetletin, kritik sistemlerde kullanmayın. Koşullar: [KULLANIM-KOSULLARI.md](KULLANIM-KOSULLARI.md)

**Mac veya Linux'ta çalışır mı?**
Bu paket yalnızca 64 bit Windows içindir.

**Kaynak kodu görebilir miyim?**
Kod açık değildir. İncelemek isterseniz kim olduğunuzu ve amacınızı ugurluokan@proton.me adresine yazın.
