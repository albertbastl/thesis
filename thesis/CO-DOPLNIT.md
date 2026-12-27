# Co doplnit

První část (projekt) jsou kapitoly 1 až 6. Text je hotový.

1. **Poděkování.** Zatím červené TODO.
2. **Příloha B** (obsah archivu). Zatím červené TODO.
3. **Název práce.** Je tam název ze zadání projektu B261. Změnit, až ho schválí vedoucí.
4. **Prohlášení.** Ověřit znění podle aktuálních pravidel FEL.
5. **Kapitoly 7 a 8** (doporučení, závěr) jsou v `bakalarka.tex` vypnuté. Patří až do celé bakalářky.

## Co před odevzdáním ověřit

- EIP-8141 je stále návrh. Čísla v kapitolách 4 a 6 jsou z prosince 2026.
- Limit počtu podpisů leanSPHINCS je z webu ETHBEAT, ne z původní specifikace.
- Odhad 85 minut (Cozzo, Smart) je převzatý z přehledového článku, který je citován spolu s původní prací.
- U zdrojů Goldwasser a kol., Grover a SPHINCS+ ověřit DOI a stránky.

## Jak přeložit

- Overleaf: nahrát celou složku `thesis/`, kompilátor pdfLaTeX. Třída `ctuthesis` tam už je.
- Doma: `latexmk -pdf bakalarka.tex` (potřebuje `biber`).

## Soubory

- `bakalarka.tex`: hlavní soubor (údaje, abstrakty, prohlášení)
- `kapitoly/`: jedna kapitola = jeden soubor
- `literatura.bib`: zdroje
