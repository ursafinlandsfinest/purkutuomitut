# Purkutuomitut

Rekisteri Suomen julkisista rakennuksista, jotka ovat saaneet purkutuomion. Käy katsomassa, ota kuva — ennen kuin rakennus katoaa.

🔗 **[purkutuomitut.github.io](https://KÄYTTÄJÄNIMI.github.io/purkutuomitut)**

---

## Reporakenne

```
purkutuomitut/
├── index.html        ← sivu (hakee data.json automaattisesti)
├── data.json         ← rakennusten tiedot
├── images/           ← rakennusten kuvat
│   ├── hartwall-arena.jpg
│   └── ...
└── .github/
    └── ISSUE_TEMPLATE/
        └── uusi-kohde.md
```

---

## Kuinka lisätä rakennus

### Tapa 1: GitHub Issue (helpoin)

Klikkaa sivulla **"Ilmoita uusi kohde"** tai avaa [Issue tästä](../../issues/new?template=uusi-kohde.md).

### Tapa 2: Pull Request (suositeltava — tiedot menevät suoraan sivulle)

1. Forkkaa repo
2. Lisää rivi `data.json`-tiedostoon:

```json
{
  "id": "rakennuksen-nimi-vuosi",
  "name": "Rakennuksen nimi",
  "city": "Kaupunki",
  "address": "Katuosoite, Kaupunki",
  "lat": 60.1699,
  "lng": 24.9384,
  "year_built": 1955,
  "year_verdict": 2024,
  "type": "Toimistorakennus",
  "architect": "Arkkitehdin nimi",
  "status": "pending",
  "image": "images/rakennuksen-nimi.jpg",
  "desc": "Lyhyt kuvaus rakennuksesta ja purkutuomion syistä.",
  "source": "Lähde, päivämäärä"
}
```

3. Lisää kuva `images/`-kansioon (JPG tai WebP, suositeltu koko 1200×675px)
4. Tee Pull Request

**Status-arvot:**
- `pending` — purkutuomio myönnetty, rakennus pystyssä
- `demolished` — rakennus purettu
- `saved` — purkutuomio kumottu, rakennus pelastettu

---

## Kuinka ottaa hyvä dokumentointikuva

- Kuvaa rakennus kokonaan, myös yksityiskohdat
- Merkitse kuvauspäivämäärä
- Lisää lyhyt kuvaus mitä kuvassa näkyy
- Lisensoi kuva CC BY 4.0 tai vapaampaan lisenssiin

---

## GitHub Pages -käyttöönotto

1. Mene **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main`, kansio `/root`
4. Tallenna — sivu ilmestyy osoitteeseen `https://KÄYTTÄJÄNIMI.github.io/purkutuomitut`

---

## Lisenssi

Koodi: MIT  
Kuvat: alkuperäisten kuvaajien lisenssit (mainitaan data.json:ssa)
