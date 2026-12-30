# Akrep 07 user guide

[Türkçe](KULLANIM.md)

> **Research release.** Not independently audited. Do not use it to protect real secrets, patient data or critical systems.

## 1. Install

1. The program package is not available for public download. To request access, use the [contact details in the README](README.md); the package is shared with the project owner's approval.
2. Right-click the file and choose **Extract All**. The program does not run from inside the zip file.
3. Double-click **AkrepStudyosu.exe**.

There is no installer. To remove it, delete the folder. Window settings are kept in `%LOCALAPPDATA%\AkrepStudyosu`, which you can delete too.

**If Windows shows a warning:** the program is new, so you may see "Windows protected your PC". First compare the SHA-256 hash with the one on the release page:

```
Get-FileHash .\downloaded-file.zip
```

Do not open the file if the hash is different. If a work computer blocks the program, do not turn the protection off; ask your IT team.

## 2. What you need

| Task | Needs |
|---|---|
| Writing, **Prove**, SPARK Ada code and the DO-178C report | Only this package |
| **Prove & Run** | Rust as well |
| Checking the generated Ada code and proving it a second time | GNAT, GPRbuild and GNATprove as well |
| **Yörük AI** explanations | A language model running on your own computer |

The studio opens in its own window with Chrome and in a normal window with Firefox. If neither is installed, it uses Edge. The button at the top right changes the language. Closing the window also closes the program; with Firefox this takes about three minutes.

## 3. First five minutes

1. Load Lesson 1 and press **Prove**. You see a green **PROVED**.
2. Delete the line that starts with `requires` and press **Prove** again. Now it is rejected.
3. Look at the counterexample below: these are actual values that break the code.
4. Put the line back. It is proved again.

These four steps are the whole idea: **promise, prove, see why it breaks, fix.**

## 4. Write your own function

Example: limiting a percentage to 100.

```
fn limit_percent(x: u32) -> u32
    ensures result <= 100
    ensures x <= 100 ==> result == x
{
    if x > 100 { return 100; }
    return x;
}
```

There are two promises. The first says the result never exceeds 100. The second says a valid value is left alone. With only the first one, a function that always returns 0 would also pass. **A proof is only as strong as the promise.**

Questions that help you write a good promise:

- What range must the result be in?
- How does the result relate to the inputs?
- When must nothing change?
- Could a useless function keep this promise? If so, something is missing.

## 5. Working with an AI tool

1. Give the AI this guide and the code of one lesson.
2. Write the promises (`requires`, `ensures`) **yourself**, or read them carefully.
3. Let it write the code, then press **Prove**.
4. If it fails, give the message and the counterexample back to the AI.

Do not let it weaken the promise just to make the proof pass. Keep **Forbid assumptions** on; without it, something unproved can be treated as true.

## 6. Main words

| English | Turkish | Meaning |
|---|---|---|
| `fn` | `fonk` | function |
| `let` / `var` | `değer` / `değişken` | fixed value / value that can change |
| `if` / `else` | `eğer` / `değilse` | condition |
| `for` / `while` | `her` / `döngü` | loop |
| `requires` | `gerektirir` | what must be true before the start |
| `ensures` | `sağlar` | the promise about the result |
| `invariant` | `değişmez` | what stays true on every step of a loop |
| `decreases` | `azalır` | shows that the loop must end |
| `secret` | `gizli` | data such as a key or password |

You can mix both languages in one file. The full list is in tab **5. Guide & 9 Lessons**.

## 7. Secret data

`secret` data cannot be used in a condition, as an array index, with `/` or `%`, or in printed output. These could change the running time and leak the secret. Use the constant-time `ct_select(condition, if_true, if_false)` instead of `if`.

## 8. Common situations

| What you see | What to do |
|---|---|
| "may overflow" | Set an upper limit with `requires`, or use a wider type |
| "the array bound may be exceeded" | State with `requires` or `invariant` that the index is below the length |
| "the loop invariant may not be preserved" | The `invariant` line is missing something or is wrong |
| "the promise may not hold" | Look at the counterexample. The code, the promise, or a step in between may be wrong |
| "Z3 was not found or Windows blocked it" | Keep `z3.exe` in the same folder. Your security software may have blocked it |
| Prove works, Run does not | Rust is not installed |
| `VCRUNTIME140.dll` or `MSVCP140.dll` was not found | Install Microsoft's [Visual C++ x64 package](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist). The Store version does not need it |
| A proof takes too long | Press **Stop** and split the function |

The most common messages appear in English. Rare compiler messages, and the proof report, are still in Turkish.

## 9. Questions

**Does my code leave my computer?**
Proofs run on your own computer, and the studio listens only on `127.0.0.1`. If you turn on Yörük AI, your code is sent to the model server that you chose.

**If it is proved, can it still be wrong?**
Yes. A promise you did not write is not checked. The compiler, the solver or Rust may have bugs.

**Can I use it in a product?**
You may distribute and sell the generated code in your own programs. This is a research release, though: have any code that goes into a product independently audited, and do not use it in critical systems. See the [terms of use](KULLANIM-KOSULLARI.md#akrep-07-terms-of-use).

**Does it run on Mac or Linux?**
This package is for 64-bit Windows only.

**Can I see the source code?**
It is not public. To review it, write to ugurluokan@proton.me with who you are and your purpose.
