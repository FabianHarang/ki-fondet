# KI-fondet — nettsted

Selvstendig, statisk nettsted for **KI-fondet** (arbeidsnotat av Andreas Ravndal
Kostøl og Fabian Nøst Harang). Bygges og publiseres på **https://ki-fondet.no**.

## Hva er hva

| Fil / mappe | Beskrivelse |
|---|---|
| **`index.html`** | **Hele nettstedet i én selvstendig fil** (1,6 MB). Inneholder alt: tekst, all interaktivitet, alle 7 grafene, begge fotografiene (innbakt), fonter og kjøretid. Ingen eksterne avhengigheter — fungerer offline. **Dette er filen som publiseres.** |
| `CNAME` | Knytter GitHub Pages til domenet `ki-fondet.no`. |
| `.nojekyll` | Skrur av Jekyll-prosessering på GitHub Pages (server filene som de er). |
| `MASTERPLAN.md` | Steg-for-steg-instruks for å opprette repo og publisere via GitHub CLI (`gh`). **Start her.** |
| `assets/figures-original/` | De 7 originale matplotlib-grafene (PNG) fra kildedokumentet — referanse for å verifisere at de native grafene i `index.html` viser samme tall. Brukes ikke av selve nettstedet. |
| `assets/photos-attribution.md` | Kilder, lisens og bytte­instruks for de to fotografiene. |
| `source/` | Redigerbar kilde (`KI-fondet.dc.html` + `support.js`). `index.html` er kompilert fra denne. Se «Redigere innhold» under. |

## Publisere (kort)

```bash
cd ki-fondet-site
git init -b main && git add . && git commit -m "KI-fondet: initial site"
gh repo create ki-fondet --public --source=. --remote=origin --push
```

Deretter: skru på GitHub Pages (main / root) og sett DNS. **Full oppskrift i `MASTERPLAN.md`.**

## Redigere innhold senere

`index.html` er en kompilert artefakt. To måter å endre:

1. **Små tekst-/tallrettelser:** rediger teksten direkte i `index.html` (søk på strengen, bytt den). Greit for korrektur; ikke for strukturelle endringer.
2. **Strukturelle endringer (layout, nye seksjoner, ny graf):** endre `source/KI-fondet.dc.html` og bygg `index.html` på nytt. Re-bygging gjøres i samme designmiljø som laget filen (Design Component-bundleren). Kom tilbake dit for å regenerere.

## Språk

Nettstedet er tospråklig (norsk standard). **NO / EN**-bryteren øverst til høyre veksler hele siden.
