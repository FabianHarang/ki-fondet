# Fotografier — kilde, lisens og bytte

Nettstedet bruker to fotografier. **Begge er bakt inn i `index.html`** (som innebygde
data/blob-bilder), så nettstedet fungerer offline uten ekstra filer. Denne fila
dokumenterer kildene, slik at dere kan laste ned full oppløsning og/eller bytte til
lisensierte motiv senere.

## 1. Hero-bånd — «Fra olje til regnekraft»
- **Motiv:** oljeplattformer i Nordsjøen (Cromarty Firth)
- **Fotograf:** Ben Wicks (@profwicks)
- **Kilde:** https://unsplash.com/photos/a-group-of-oil-rigs-in-the-ocean-Ej2FQy1W7z4
- **Full oppløsning:** https://images.unsplash.com/photo-1648555394313-494797ad48fc
- **Lisens:** Unsplash License (gratis, også kommersielt; attribusjon verdsatt, ikke påkrevd)
- Brukes også bak konklusjonen.

## 2. Datasenter-bånd
- **Motiv:** datasenter / nettverkskabler
- **Fotograf:** Taylor Vick (@tvick)
- **Kilde:** https://unsplash.com/photos/cable-network-M5tzZtFCOfs
- **Full oppløsning:** https://images.unsplash.com/photo-1558494949-ef010cbdcc31
- **Lisens:** Unsplash License

## Bytte til egne / lisensierte bilder (anbefalt for produksjon)
Designet legger en marineblå duotone-gradient *over* fotoet, så nesten hvilket som helst
bilde (varmt eller grått) trekkes inn i fargepaletten. For å bytte:

1. Legg de nye bildene i `assets/photos/` (f.eks. `hero.jpg`, `datasenter.jpg`).
2. Rediger `source/KI-fondet.dc.html`: bytt `url('https://images.unsplash.com/...')`
   i de tre fotobåndene til `url('assets/photos/hero.jpg')` osv.
3. Bygg `index.html` på nytt (se README → «Redigere innhold»).

> Tips: behold gradient-laget over fotoet (`linear-gradient(...rgba(14,29,46,...))`) —
> det er det som gir den rolige, nordiske tonen uavhengig av bildet.
