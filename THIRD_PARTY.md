# Üçüncü taraf bileşenler / Third-party components

## Pakette bulunanlar / Included in the package

| Bileşen / Component | Ne için? / Used for | Lisans / License | Metin / Text |
|---|---|---|---|
| Z3 5.5.0 (`z3.exe`), Microsoft | Kanıt çözücüsü / proof solver | MIT | `lisanslar/Z3-LICENSE.txt` |
| Rust standart kütüphanesi / standard library 1.100.1 | `drokok07.exe` ve `AkrepStudyosu.exe` içinde / inside both programs | MIT veya / or Apache-2.0 | `lisanslar/Rust-LICENSE-MIT`, `lisanslar/Rust-LICENSE-APACHE`, `lisanslar/Rust-COPYRIGHT-library.html` |

`z3.exe` değiştirilmeden dağıtılır. *`z3.exe` is distributed unmodified.*

Microsoft Visual C++ çalışma dosyaları: Microsoft Store sürümünde bunları Microsoft'un kendi ortak paketi (`Microsoft.VCLibs.140.00.UWPDesktop`) sağlar. Pakette `msvcp140.dll`, `vcruntime140.dll` ve `vcruntime140_1.dll` varsa Microsoft'un yeniden dağıtım koşullarına tabidir.
*Microsoft Visual C++ runtime: the Microsoft Store version uses Microsoft's own shared package. If these files are in the package, Microsoft's redistribution terms apply to them.*

## Pakette bulunmayanlar / Not included

| Bileşen / Component | Ne için? / Used for | Not / Note |
|---|---|---|
| TÜBİTAK BİLGE modelleri / models | İsteğe bağlı Yörük AI açıklaması / optional Yörük AI explanation | Bilge ile geliştirilmiştir / Built with Bilge — https://bilge.gov.tr/license |
| Rust araçları / toolchain | Kanıtla & Çalıştır / Prove & Run | Kullanıcı kurar / installed by the user |
| GNAT, GPRbuild, GNATprove | Ada kodunun ek denetimi / extra checks of the Ada code | Kullanıcı kurar / installed by the user |
| CVC5 | İsteğe bağlı ikinci çözücü / optional second solver | Kullanıcı kurar / installed by the user |

## Adlar / Names

Rust, SPARK, Ada, Z3, Microsoft, Windows, Chrome, Firefox, TÜBİTAK ve BİLGE adları sahiplerine aittir. Bu projeyi onaylamış veya desteklemiş değillerdir.
*These names belong to their owners, who have not approved or sponsored this project.*
