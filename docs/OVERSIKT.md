# AI-MemeCoin-Launcher-2026 – oversikt

> **Status: tidlig prototype / plassholderkode.** Repoet inneholder ikke et fungerende produkt ennå.
> Denne filen er lagt til 2026-12-08 som standarddokumentasjon. Den beskriver hva som faktisk finnes i koden, ikke hva README-en lover.

> **Ikke finansiell rådgivning.** All data i koden er faste eksempler. Ingenting her er et investeringsgrunnlag, og ingen ekte handel utføres.

## Hva repoet er ment å bli

AI-Powered Meme Coin Launcher & Analyzer - Create and analyze meme coins in 2026

Se `README.md` for den opprinnelige produktbeskrivelsen. Funksjonene og prisene der er planer.

## Hva koden gjør i dag

`launcher.py` har `generate_meme_coin()` som returnerer faste eksempeldata (navn, symbol, tekst og risikonivå). Ingen mynt blir laget og ingen kontrakt blir publisert.

## Kjente mangler

- Ingen blokkjedekode finnes. Pakkenavnet «web3.py» i requirements.txt er trolig feil; pakken heter `web3` på PyPI.
- Lansering av kryptoaktiva kan være regulert. Sjekk gjeldende regler før noe publiseres.
- Ingen testdekning av logikk (bare syntakssjekk, se under).

## Slik kjører du

```bash
python3 -m venv .venv && source .venv/bin/activate
python launcher.py
```

Nåværende kode importerer ingen eksterne pakker, så `pip install -r requirements.txt` er ikke nødvendig for å kjøre den. Pakkene er listet for planlagt videreutvikling.

## Struktur

```
├── launcher.py
├── requirements.txt
│
├── .github/workflows/ci.yml   (ny, standardfil)
├── docs/OVERSIKT.md   (ny, standardfil)
├── tests/test_smoke.py   (ny, standardfil)
├── .gitignore   (ny, standardfil)
└── LICENSE   (ny, standardfil)
```

## Tester og CI

Røyktesten sjekker bare at filene har gyldig syntaks. Den kjører ikke koden.

```bash
python -m pip install pytest
python -m pytest -q tests
```

GitHub Actions kjører det samme ved hver push og pull request (`.github/workflows/ci.yml`).

## Veikart

- [ ] Avklare formål og juridiske rammer
- [ ] Rette requirements.txt (`web3`)
- [ ] Lage analysedelen (les-bare) før noe som publiserer

## Lisens

MIT. Se `LICENSE`.
