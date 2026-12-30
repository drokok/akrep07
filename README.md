# Akrep 07 Programlama Dili

**Türkçe yazılabilen, kodu derlemeden önce kanıtlayan bir programlama dili.**
*A programming language with Turkish and English keywords that proves code before compiling it.*

Dili kullandığınız program: **Akrep Stüdyosu**. *The app you use it with: Akrep Studio.*

Program dosyasının ve komutların adı `drokok07`, kod dosyalarının uzantısı `.dk7`. *The executable and commands are named `drokok07`; source files use `.dk7`.*

> **Araştırma sürümüdür.** Bağımsız güvenlik denetiminden geçmemiştir. Gerçek sırları, hasta verilerini veya önemli sistemleri korumak için kullanmayın.
>
> **Research release.** Not independently audited. Do not use it to protect real secrets, patient data or critical systems.

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

### Ne yapar?

Akrep 07, yazılıma duyulan güveni program çalışmadan önce güçlendirmeyi amaçlar. Yalnızca denenmiş örneklerle yetinmek yerine, kod için belirtilen sözlerin mümkün olan girdilerde tutulup tutulmadığını kanıtlamaya çalışır.

İnsan veya yapay zekâ tarafından yazılan kod için ikinci bir doğrulama yolu sunar. Olası hesaplama ve sınır hatalarının erken fark edilmesine yardımcı olur; bir sorun bulunduğunda anlaşılmasını sağlayan bir örnek gösterebilir.

Güvenlik ve şifreleme odaklı küçük parçaların geliştirilmesini, eğitim ve araştırmayı destekler. Türkçe ve İngilizce anahtar kelimelerle yazılabilir ve Akrep Stüdyosu ile kullanılabilir.

Doğrulama, ifade edilen koşullarla sınırlıdır. Bu araştırma sürümü bağımsız güvenlik denetiminin yerini almaz.

### Amacı ne?

Testler, denediğiniz durumlarda programın doğru çalıştığını gösterir. Denemediğiniz durum hakkında bir şey söylemez. Akrep 07 başka bir soru sorar: **Bu söz, mümkün olan bütün girdilerde tutuluyor mu?** Cevap "evet" değilse program üretilmez.

Bugün kodun büyük bölümünü yapay zekâ araçları yazabiliyor. Kod hızla yazılıyor, ama doğru olduğundan emin olmak zorlaşıyor. Akrep 07'nin fikri şu: kodu kim yazarsa yazsın, **derleyici kanıt ister**.

Üç şeyi tek yerde birleştirir:

1. Bellek güvenliğini destekleyen kod çıktısı.
2. Kod için ikinci bir doğrulama yolu sunar.
3. **Kuantuma dayanıklı şifreleme** için hazır, kanıtlı yapı taşları.

### Neye faydası olur?

| Sorun | Akrep 07 ne yapar? |
|---|---|
| Sayı taşar, hesap sessizce yanlış çıkar | Taşma ihtimali varsa programı üretmez |
| Program dizinin dışını okur, çöker veya veri sızdırır | Her erişimin sınır içinde kaldığını kanıtlar |
| Döngü bir adım fazla veya eksik çalışır | Döngünün her adımda neyi koruduğunu denetler |
| Şifreleme kodu, çalışma süresinden sırrı ele verir | Sırla dallanmayı ve bölmeyi dilin içinde yasaklar |
| "Bende çalışıyordu" denir, neden bozulduğu bulunamaz | Sorunu ortaya çıkaran gerçek sayıları gösterir |
| Yapay zekânın yazdığı koda güvenmek zordur | Kodu, yazdığınız sözlere göre kanıtlatırsınız |

### Neler yapılabilir?

**Uygun işler: küçük ama hatasız olması gereken parçalar**

- Şifreleme, imza ve anahtar değişimi parçaları
- Parola veya kod karşılaştırma, çalışma süresinden bilgi sızdırmadan
- Alt ve üst sınır denetimleri, birim ve oran hesapları
- Gelen veriyi güvenle okuma ve uzunluğunu denetleme
- İki sensörü karşılaştırıp yalnızca uyuşuyorsa izin veren emniyet kapıları
- Programlama, mantık ve kanıt öğretimi
- Yapay zekânın yazdığı bir fonksiyonu kanıtlatarak denetleme

Üretilen kodu uyumlu daha büyük bir projenin çekirdeği olarak kullanabilirsiniz.

**Uygun olmayan işler**

- Pencereli program, web sitesi, oyun veya veritabanı uygulaması
- Ağ ve dosya işlemlerinin ağırlıkta olduğu programlar
- Bağımsız denetim gerektiren gerçek ürünler. Bu sürüm araştırma içindir

### Bu yöntem hangi alanlarda değerli?

Hatanın bedelinin ağır olduğu yerlerde "denedik, çalıştı" yetmez. Matematiksel kanıt en çok bu alanlarda işe yarar:

| Alan | Kanıtlanabilecek örnek parçalar |
|---|---|
| Savunma ve havacılık | Sensör karşılaştırma, sınır denetimi, emniyet kapısı, güvenli haberleşme |
| Tıbbi cihazlar ve sağlık | Doz ve hız üst sınırı, alarm eşiği, ölçüm birimi çevirme, hasta verisinin korunması |
| İlaç ve laboratuvar | Karışım ve oran hesabı, cihaz sınırları, kayıtların değiştirilmediğinin denetimi |
| Ulaşım | Fren, hız ve mesafe sınırlarının denetimi |
| Enerji ve sanayi | Basınç, sıcaklık ve akım eşikleri |
| Siber güvenlik ve finans | Şifreleme, imza, anahtar değişimi, taşmasız hesap |

> **Önemli:** Tablo, yöntemin değerli olduğu alanları anlatır. Akrep 07 bu alanların hiçbiri için onaylı veya sertifikalı değildir. Bu sürümü hastada, tıbbi cihazda, silah sisteminde, araçta veya çalışan bir tesiste kullanmayın. Böyle bir kullanım, ilgili mevzuata göre ayrı doğrulama, bağımsız denetim ve onay gerektirir.

### Kimler için?

- Kanıtlı programlamayı Türkçe öğrenmek isteyenler
- Doğrulanabilir kodla çalışan geliştiriciler
- Şifreleme ve güvenlik üzerine çalışanlar
- Öğrenciler ve öğretmenler
- Yapay zekâ ile kod yazıp sonucu denetlemek isteyenler

### Nasıl çalışır?

1. Fonksiyonun sözünü yazarsınız: `gerektirir` ve `sağlar`.
2. Kodu siz veya bir yapay zekâ yazar.
3. **Kanıtla** dersiniz.
4. Kanıt geçmezse hangi satırın, hangi sayılarla bozulduğunu görürsünüz. Düzeltip yeniden denersiniz.
5. Kanıt geçerse kod çıktısını alırsınız.

### Öne çıkanlar

- **Kanıtlanmayan kod üretilmez.** Taşma, dizi sınırı ve yazdığınız sözler derlemeden önce denetlenir.
- **Sırlar için kurallar.** `gizli` işaretli veriyle dallanma, bölme, dizi sırası ve yazdırma yapılamaz.
- **Doğrulama seçenekleri.** Kod farklı yollarla incelenebilir. Bazı hazır şifreleme işlevlerinde belirli çıktı seçenekleri kullanılamaz.
- **Çıktı çeşitleri.** Üretilen kodu ve kanıt sorgularını okuyabilir, kendi araçlarınızla inceleyebilirsiniz.
- **Kuantuma dayanıklı şifreleme.** Bu alan için hazır işlevler sunar.
- **Türkçe ve İngilizce.** Hem dilin kelimeleri hem Akrep Stüdyosu iki dillidir; tek düğmeyle geçilir.

### Neyi garanti etmez?

- Yalnızca **yazdığınız** sözler kanıtlanır. Eksik veya yanlış yazılmış bir söz, eksik veya yanlış bir güven verir.
- Derleyicinin kendisi kanıtlanmış değildir. Derleyici, çözücüler, Rust ve GNAT araçları güvenilen parçalardır.
- Sabit zaman kuralları dil düzeyindedir; her işlemci ve derleyici ayarı için makine kodu güvencesi değildir.
- Üretilen DO-178C biçimindeki rapor bir çalışma belgesidir, sertifika değildir.
- Üretilen yardımcı Rust dosyasında, belleği silmek ve rastgele sayı almak için az miktarda `unsafe` kod vardır.
- Derleyicinin kaynak kodu açık olmadığı için bu iddiaların tamamını dışarıdan doğrulayamazsınız. İncelemek isteyen uzmanlar geliştiriciye ulaşabilir.

### İndirmek ve denemek

1. **Releases** bölümünden Windows paketini indirin.
2. Dosyanın SHA-256 özetini sayfadakiyle karşılaştırın.
3. Paketi bir klasöre çıkarıp **AkrepStudyosu.exe** dosyasına çift tıklayın.
4. **5. Kılavuz & 9 Ders** bölümünden Ders 1'i yükleyin ve **Kanıtla** deyin.

Program `VCRUNTIME140.dll` veya `MSVCP140.dll` bulunamadı derse Microsoft'un [Visual C++ x64 paketini](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) kurun. Yeni kurulmuş Windows'ta bulunmayabilir.

**Kanıtla & Çalıştır** için bilgisayarda Rust da kurulu olmalıdır. Program imzasız ve yeni olduğu için Windows uyarı gösterebilir veya onu engelleyebilir. Özet uyuşmuyorsa çalıştırmayın, korumayı kapatmayın.

Ayrıntılı anlatım: [Kullanım kılavuzu](KULLANIM.md)

### Kaynak kod ve iletişim

Kaynak kod bu depoda yoktur. İncelemek veya birlikte çalışmak isterseniz kim olduğunuzu ve amacınızı yazarak ulaşın: **ugurluokan@proton.me**

---

## English

### What it does

You state what a function promises. The compiler tries to prove that the promise holds for every input. If it cannot, it emits no code and shows a counterexample.

```
const LIMIT: u32 = 1_000_000;

fn safe_sum_doubled(a: u32, b: u32) -> u32
    requires a <= LIMIT and b <= LIMIT
    ensures result == (a + b) * 2
{
    let total: u32 = a + b;
    return total * 2;
}
```

### Why it exists

Tests show that a program works for the cases you tried. They say nothing about the cases you did not try. Akrep 07 asks a different question: **does the promise hold for every possible input?** If the answer is not "yes", no program is produced.

AI tools now write a lot of code, quickly. Being sure that the code is right has become the hard part. The idea here is simple: whoever writes the code, **the compiler asks for a proof**.

It brings three things together:

1. Code output that supports memory safety.
2. A second verification path for the code.
3. Proved building blocks for **post-quantum cryptography**.

### What it helps with

| Problem | What Akrep 07 does |
|---|---|
| A number overflows and the result is silently wrong | Produces no program while an overflow is possible |
| The program reads outside an array | Proves that every access stays in bounds |
| A loop runs one step too many or too few | Checks what each step of the loop must preserve |
| Cryptographic code leaks a secret through its running time | Forbids branching and dividing on secrets in the language |
| "It worked on my machine" | Shows the actual values that break the code |
| AI-written code is hard to trust | Makes you prove it against the promises you wrote |

### What you can build

**Good fit: small parts that must be right**

- Parts of encryption, signatures and key exchange
- Comparing passwords or codes without leaking through timing
- Limit checks, unit and ratio calculations
- Reading incoming data safely and checking its length
- Safety gates that compare two sensors and allow an action only if they agree
- Teaching programming, logic and proof
- Checking a function written by an AI tool

The generated code can serve as the core of a larger compatible project.

**Not a good fit**

- Desktop apps, websites, games or database applications
- Programs that are mostly networking and file handling
- Real products that need an independent audit. This is a research release

### Where this approach matters

Where mistakes are costly, "we tried it and it worked" is not enough. Mathematical proof is most useful in these fields:

| Field | Examples of parts that can be proved |
|---|---|
| Defence and aerospace | Sensor comparison, limit checks, safety gates, secure communication |
| Medical devices and health | Dose and rate limits, alarm thresholds, unit conversion, protecting patient data |
| Pharma and laboratories | Mixture and ratio calculations, device limits, checking that records were not altered |
| Transport | Brake, speed and distance limits |
| Energy and industry | Pressure, temperature and current thresholds |
| Security and finance | Encryption, signatures, key exchange, overflow-free arithmetic |

> **Important:** the table describes where the approach is valuable. Akrep 07 is not approved or certified for any of these fields. Do not use this release on patients, in medical devices, weapon systems, vehicles or running plants. Such use needs separate validation, an independent audit and approval under the applicable rules.

### Who it is for

- People who want to learn proved programming, in Turkish or English
- Developers working with verifiable code
- People working on cryptography and security
- Students and teachers
- Anyone who writes code with AI and wants to check the result

### How it works

1. You write the promise of a function: `requires` and `ensures`.
2. You, or an AI tool, write the code.
3. You press **Prove**.
4. If the proof fails, you see which line breaks and with which values. Fix it and try again.
5. If the proof passes, you get the generated code.

### Highlights

- **No proof, no code.** Overflow, array bounds and your own contracts are checked before code generation.
- **Rules for secrets.** `secret` values cannot be used in branches, division, array indices or output.
- **Verification options.** Code can be examined in different ways. Some output options are unavailable for certain built-in cryptographic functions.
- **Open output.** You can read the generated code and proof queries and check them with your own tools.
- **Post-quantum cryptography.** Built-in functions are available for this area.
- **Turkish and English.** Both the keywords and Akrep Studio come in two languages; one button switches.

### What it does not guarantee

- Only the contracts you write are proved. A missing or wrong contract gives missing or wrong assurance.
- The compiler itself is not verified. It is trusted, together with the solvers and the Rust and GNAT toolchains.
- Constant-time rules apply at the language level. They are not a machine-code guarantee for every CPU and compiler setting.
- The DO-178C style report is a working document, not a certificate.
- The generated Rust helper file contains a small amount of `unsafe` code, for wiping memory and getting random numbers.
- The compiler's source is not public, so not all of these claims can be checked from outside. Reviewers may contact the developer.

### Download

Get the Windows package from **Releases** and compare its SHA-256 hash. Extract it and double-click **AkrepStudyosu.exe**. If `VCRUNTIME140.dll` or `MSVCP140.dll` is reported missing, install Microsoft's [Visual C++ x64 package](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist); a freshly installed Windows may not have it.

**Prove & Run** also needs Rust. The program is new and unsigned, so Windows may show a warning or block it. If the hash is different, do not run it. Do not turn the protection off.

Full instructions: [User guide](GUIDE.md)

### Source code and contact

The source code is not in this repository. To review it or work together, write with who you are and your purpose: **ugurluokan@proton.me**

---

## Yörük AI: yapay zekâ ile açıklama / AI explanations

**Bilge ile geliştirilmiştir — https://bilge.gov.tr/license**
**Built with Bilge — https://bilge.gov.tr/license**

Akrep Stüdyosu'ndaki **Yörük AI** seçeneği, hataları kendi bilgisayarınızda çalışan bir dil modeline Türkçe açıklatır. TÜBİTAK BİLGEM'in geliştirdiği BİLGE modelleriyle kullanılmak üzere tasarlanmıştır.

- **İsteğe bağlıdır ve kapalı gelir.** Kanıt için gerekmez, sonucunu etkilemez.
- **Model bu pakette yoktur.** Kullanmak isteyen, modeli [bilge.gov.tr](https://bilge.gov.tr) adresinden şartlarını kabul ederek kendisi kurar.
- **Açıklamaları bir insan değil, yapay zekâ yazar.** Yanlış, eksik veya güncel olmayan bilgi verebilir; uzman görüşünün yerine geçmez. Kodun doğruluğuna model değil, kanıt karar verir.
- Kodunuz ve hata iletisi, sizin belirlediğiniz model sunucusuna gönderilir. Varsayılan ayarda bu yalnızca kendi bilgisayarınızdır.
- **TÜBİTAK veya TÜBİTAK BİLGEM bu projeyi onaylamış, desteklemiş veya denetlemiş değildir.** Aramızda bir ortaklık yoktur. BİLGE'nin hakları TÜBİTAK'a aittir.

*The optional **Yörük AI** switch asks a language model on your own computer to explain errors in Turkish. It was designed for the BİLGE models by TÜBİTAK BİLGEM. It is off by default, is not needed for proofs and never affects their result. The model is not included; install it yourself from [bilge.gov.tr](https://bilge.gov.tr) under its own terms. The explanations are written by an AI system, not a person. They can be wrong, incomplete or outdated and do not replace expert advice. TÜBİTAK and TÜBİTAK BİLGEM have not approved, sponsored or tested this project.*

## Proje sahibi / Project owner

<img src="gorseller/gelistirici.png" width="160" alt="Dr. Okan Uğurlu, ameliyathanede">

**Dr. Okan Uğurlu**, Çocuk Kalp ve Damar Cerrahisi Uzmanı (GitHub: `drokok`, ORCID: [0000-0002-3142-1743](https://orcid.org/0000-0002-3142-1743))

Akrep 07'nin fikri ve yönü ona aittir; kodu, onun yönlendirmesiyle yapay zekâ araçları yazdı. Kişisel bir araştırma projesidir; tıbbi cihaz veya tıbbi yazılım değildir.

*Idea and direction: Okan Uğurlu, MD, specialist in pediatric cardiovascular surgery. The code of Akrep 07 was written by AI tools under this direction. It is a personal research project, not a medical device or medical software.*

## Güvenlik bildirimi / Security reports

Güvenlik veya kanıt hatalarını herkese açık "issue" olarak yazmayın. Depodaki **Security → Report a vulnerability** düğmesini kullanın.
*Please use **Security → Report a vulnerability** instead of a public issue.*

## Lisans / License

Akrep 07'nin kullanımı geliştiricinin iznine bağlıdır. Kullanım ve ücret hakkında bilgi almak için geliştiriciyle iletişime geçin. Üretilen Rust ve Ada kodlarının kullanım koşulları için geliştiriciyle iletişime geçin. Kaynak kod dahil değildir, ad ve logo hakları geliştiricide kalır: [kullanım koşulları](KULLANIM-KOSULLARI.md), [gizlilik](GIZLILIK.md), [üçüncü taraf bileşenler](THIRD_PARTY.md)

*Use of Akrep 07 is subject to the developer's permission. Contact the developer for information about usage and pricing. Contact the developer for the terms of use of generated Rust and Ada code. The source is not included; name and logo rights stay with the developer: [terms of use](KULLANIM-KOSULLARI.md#akrep-07-terms-of-use), [privacy](GIZLILIK.md#english), [third-party components](THIRD_PARTY.md)*
