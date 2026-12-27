# Sürüm notları / Release notes

## 0.4.2 — ilk yayın / first release

- Akrep Stüdyosu: çift tıkla açılan, Türkçe ve İngilizce çalışma ekranı.
- Dokuz ders, dokuzu da temiz bir Windows 11 sanal makinesinde kanıtlandı (hem Microsoft Store paketiyle hem indirilen ZIP ile açıldı; dersler Store paketinde, Edge penceresinde denendi).
- SPARK Ada kodu ve DO-178C biçimli rapor için ek araç gerekmez.

*Akrep Studio, a Turkish and English workspace that opens with a double click. The Microsoft Store package and the downloaded ZIP were both started on a clean Windows 11 virtual machine; all nine lessons were proved there with the Store package, in an Edge window. SPARK Ada code and the DO-178C style report need no extra tools.*

### Bilinen eksikler / Known limits

- Yalnızca 64 bit Windows. / 64-bit Windows only.
- ZIP, Microsoft'un Visual C++ x64 paketini ister; yeni kurulmuş Windows'ta bu bulunmayabilir. / The ZIP needs Microsoft's Visual C++ x64 package, which a freshly installed Windows may not have.
- Program imzasızdır; Windows uyarabilir veya engelleyebilir. / The program is unsigned; Windows may warn about it or block it.
- DO-178C raporu ve seyrek görülen derleyici iletileri Türkçedir. / The report and rare compiler messages are in Turkish.

### SHA-256

```
c907ecd1f3a507c811b90f92d5ead523f181cd0ea2f931995ce38c6e8d147baf  Akrep07-0.4.2-windows-x64.zip
68ac236f4c4bd0b1c2551debe55381ae397492bfedc6e9ee3c0bb51a91e35e95  AkrepStudyosu.exe
9de9a7351997588b0a38c650623438acdc0548e237a27e3bc88d486e91ccdc35  drokok07.exe
565ceabcee90547659368f9a929c6e66a1d42eb194f400eecf6c75daf3ced261  z3.exe
```
