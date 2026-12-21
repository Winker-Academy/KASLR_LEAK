# KASLR Kernel Leak

PoC and research notes focused on kernel address disclosure (**KASLR bypass / info leak**), a standard step used to derive the randomized base of the kernel image before chaining further primitives.

> ⚠️ **Educational and lab use only**: run exclusively inside isolated virtual machines dedicated to research or defensive validation.

## Objectives
- Identify and validate a kernel address/pointer leak to compute the KASLR slide.
- Document the test environment, observed offsets, and reproducibility.
- Lay the groundwork for follow-up exploits.

## Credits
This work is based on the tool and research by [WinkerAcademy](https://www.winkeracademy.com/). For a deeper dive into KASLR internals and bypass techniques, check out their [curriculum](https://www.winkeracademy.com/curriculum.html).
