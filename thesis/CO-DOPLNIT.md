# Co doplnit (TODO)

Všechna místa jsou v kódu označena `TODO`. V PDF jsou červeně.

1. **Název práce.** Teď je tam název semestrálního projektu. Změnit, až bude zadání bakalářky.
2. **Datum.** Teď je 17. 1. 2027 (odevzdání projektu). Pro bakalářku změnit.
3. **Zadání (PDF).** Uložit jako `zadani.pdf` a odkomentovat řádek `specification-file`.
4. **Poděkování** a **abstrakty** (psát až na konci).

## Jak přeložit

- Overleaf: nahrát celou složku `thesis/`, kompilátor pdfLaTeX. Třída `ctuthesis` tam už je.
- Doma: `latexmk -pdf bakalarka.tex` (potřebuje `biber`).

## Soubory

- `bakalarka.tex` – hlavní soubor (údaje, abstrakty, prohlášení)
- `kapitoly/` – jedna kapitola = jeden soubor
- `literatura.bib` – zdroje (jen skutečné, ověřené)
