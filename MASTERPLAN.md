# MASTERPLAN — publiser KI-fondet på ki-fondet.no via GitHub CLI

> **Til Codex / utvikler:** Denne mappen (`ki-fondet-site/`) er hele nettstedet, klart
> til å publiseres som statisk side på **GitHub Pages** med egendefinert domene
> **ki-fondet.no**. Selve nettstedet er den ene fila `index.html` (selvstendig, ingen
> byggesteg). Følg stegene under i rekkefølge. Erstatt `OWNER` med GitHub-brukeren eller
> organisasjonen som skal eie repoet (f.eks. `kostol` eller `ki-fondet-org`).

---

## 0) Forutsetninger

```bash
gh --version          # GitHub CLI installert
gh auth status        # må være innlogget; ellers: gh auth login
git --version
```

- Du må kunne redigere **DNS** for `ki-fondet.no` (hos domeneregistraren). Steg 5 trenger det.
- Velg eiernavn én gang og bruk det konsekvent:

```bash
export OWNER="OWNER"          # ← sett din GitHub-bruker eller -organisasjon
export REPO="ki-fondet"
```

---

## 1) Klargjør arbeidskatalogen

Stå i `ki-fondet-site/` (mappen som inneholder `index.html`, `CNAME`, `.nojekyll`).

```bash
cd ki-fondet-site
ls index.html CNAME .nojekyll      # skal finnes alle tre
```

---

## 2) Init git + første commit

```bash
git init -b main
git add .
git commit -m "KI-fondet: initial static site"
```

---

## 3) Opprett GitHub-repo og push

**Personlig konto:**
```bash
gh repo create "$OWNER/$REPO" --public --source=. --remote=origin --push
```

> Vil du ha privat repo? Bytt `--public` med `--private`. GitHub Pages på privat repo
> krever GitHub Pro/Team/Enterprise. For et offentlig dokument er `--public` enklest.

Verifiser:
```bash
gh repo view "$OWNER/$REPO" --web
```

---

## 4) Skru på GitHub Pages (publiser fra `main` / rot)

```bash
gh api -X POST "repos/$OWNER/$REPO/pages" \
  -f "source[branch]=main" -f "source[path]=/" \
  -H "Accept: application/vnd.github+json"
```

- Får du `409 Conflict` er Pages allerede på — det er greit.
- Sjekk status (vent til `status` blir `built`):

```bash
gh api "repos/$OWNER/$REPO/pages" -q '.html_url, .status'
```

Midlertidig URL før domenet er satt: `https://OWNER.github.io/ki-fondet/`.

---

## 5) Egendefinert domene + DNS

`CNAME`-fila i repoet (`ki-fondet.no`) gjør at Pages bruker apex-domenet automatisk.
Du må i tillegg peke DNS hos registraren.

### 5a) DNS-poster (hos domeneleverandøren for ki-fondet.no)

**Apex `ki-fondet.no` → fire A-poster (GitHub Pages):**
```
A   @   185.199.108.153
A   @   185.199.109.153
A   @   185.199.110.153
A   @   185.199.111.153
```
**(anbefalt, IPv6) fire AAAA-poster:**
```
AAAA  @  2606:50c0:8000::153
AAAA  @  2606:50c0:8001::153
AAAA  @  2606:50c0:8002::153
AAAA  @  2606:50c0:8003::153
```
**`www.ki-fondet.no` → CNAME:**
```
CNAME  www   OWNER.github.io.
```

> Resultat: både `https://ki-fondet.no` og `https://www.ki-fondet.no` virker; www
> redirigeres automatisk til apex. (Vil du ha **www** som primær i stedet: endre fila
> `CNAME` i repoet til `www.ki-fondet.no`, commit/push, og la apex være A-postene over.)

### 5b) Bekreft domenet mot Pages (etter at DNS er lagt inn)

```bash
gh api -X PUT "repos/$OWNER/$REPO/pages" -f "cname=ki-fondet.no" \
  -H "Accept: application/vnd.github+json"
```

DNS-propagering tar typisk minutter–timer. Sjekk:
```bash
dig +short ki-fondet.no A
dig +short www.ki-fondet.no CNAME
```

---

## 6) Tving HTTPS

Når GitHub har utstedt sertifikat (kan ta noen minutter etter at DNS er riktig):

```bash
gh api -X PUT "repos/$OWNER/$REPO/pages" -f "https_enforced=true" \
  -H "Accept: application/vnd.github+json"
```

Får du feil om at HTTPS ikke kan tvinges ennå: vent til sertifikatet er klart
(Settings → Pages viser «… is served over HTTPS») og kjør på nytt.

---

## 7) Verifiser

```bash
curl -sI https://ki-fondet.no | head -n 1        # forvent: HTTP/2 200
```
Åpne **https://ki-fondet.no** i nettleser og sjekk:
- Hero «KI-fondet» vises, fotobånd lastes.
- NO/EN-bryteren veksler språk.
- De interaktive modulene virker (NPV-kalkulator, Big Push, fond-bygger, Argentina-tidslinje).

---

## 8) Oppdatere siden senere

Endre `index.html` (eller regenerer fra `source/` — se README), så:

```bash
git add index.html
git commit -m "Oppdater innhold"
git push
```
Pages bygger og publiserer automatisk på nytt i løpet av ~1 minutt.

---

## 9) Feilsøking

| Symptom | Tiltak |
|---|---|
| 404 på Pages-URL | Vent på første bygg; sjekk `gh api repos/$OWNER/$REPO/pages -q .status`. Sørg for at `index.html` ligger i **rot**. |
| Domenet virker ikke | Verifiser A/AAAA-poster med `dig`; `CNAME`-fila må inneholde nøyaktig `ki-fondet.no`. DNS kan ta tid. |
| «Domain does not resolve to the GitHub Pages server» | Feil/manglende A-poster, eller proxy (f.eks. Cloudflare orange-cloud) skrudd på — sett DNS-only mens sertifikat utstedes. |
| HTTPS kan ikke tvinges | Sertifikat ikke klart ennå; vent og kjør steg 6 på nytt. |
| Jekyll-feil i bygget | `.nojekyll` skal ligge i rot (den gjør at filene serveres uendret). |

---

### Sammendrag (TL;DR)
```bash
export OWNER="OWNER"; export REPO="ki-fondet"
cd ki-fondet-site
git init -b main && git add . && git commit -m "KI-fondet: initial static site"
gh repo create "$OWNER/$REPO" --public --source=. --remote=origin --push
gh api -X POST "repos/$OWNER/$REPO/pages" -f "source[branch]=main" -f "source[path]=/"
# → legg inn DNS (steg 5a), så:
gh api -X PUT "repos/$OWNER/$REPO/pages" -f "cname=ki-fondet.no"
gh api -X PUT "repos/$OWNER/$REPO/pages" -f "https_enforced=true"
```
