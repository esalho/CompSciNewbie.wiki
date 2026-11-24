# Eli miten tietokoneen muisti toimii

Käsittelemme tässä kirjoitelmassa tietokoneen eri muistien toimintaa alkaen prosessorin omista rekistereistä ja välimuistista sekä käymme läpi tavan käyttäjälle tutummat keskus- ja tallennusmuistit. Pyrin yksinkertaistamaan vaikeita asioita ja ohjaamaan aiheesta kiinnostuneemmat sellaisiin lähteisiin, joissa on esitetty tästä pois jätetyt seikat oikealla tarkkuudella.

## Tietokoneen muistihierarkia

Tietokoneessa ei ole yhtä muistia vaan kerroksittainen muistihierarkia: mitä lähempänä prosessoria muisti on, sitä nopeampi, pienempi ja kalliimpi se on. Syy on yksinkertainen: muisti, joka olisi yhtä aikaa valtava, salamannopea, halpa ja pysyvä, on mahdotonta rakentaa.

**Vertauskuva, opiskelet pöydän ääressä:**
- **Rekisterit** = Kirja, jota sillä hetkellä luet
- **Välimuisti** = Kirjapino pöydällä. Muu tarvittava tieto on käden ulottuvilla, mutta vaatii hetken aikaa, että otat kirjan pinosta ja avaat sen oikeasta kohtaa luettavaksi
- **Keskusmuisti (RAM)** = Huoneessa oleva kirjahylly. Vaatii enemmän aikaa, että voit hakea hyllystä oikean kirjan, viedä sen pöydälle ja avata sen oikeasta kohtaa luettavaksi
- **Tallennusmuisti (SSD/HDD)** = Kirjasto. Siellä käyminen vaatii suunnittelua ja aikaa, sillä et todennäköisesti halua käydä montaa kertaa päivän aikana hakemassa kirjoja yksi kerrallaan sitä mukaan kun niitä tarvitsee

Kaikki muisti tallentaa lopulta samaa asiaa: bittejä (0 ja 1). Tasot eroavat siinä, miten bitit säilytetään: rekisterit ja välimuisti transistoripiireissä (SRAM), keskusmuisti pienissä kondensaattoreissa (DRAM) ja tallennusmuisti flash-soluissa tai magneettilevyllä.

## Prosessorin oma muisti: rekisterit ja välimuisti

Prosessori voi laskea vain sillä datalla, joka on sen omissa **rekistereissä**. Kaikki muu pitää ensin tuoda sinne.

### Rekisterit
- Rekisterit ovat prosessoriytimen sisällä olevia pieniä "lokeroita", joista jokaiseen mahtuu yksi luku (nykyprosessoreissa tyypillisesti 64 bittiä).
- Niitä on vain muutamia kymmeniä ytimen kohden. Yhteensä kyse on muutamasta kilotavusta tai vähemmästä.
- Ne ovat nopein muisti: luku tai kirjoitus tapahtuu saman kellojakson aikana, jolla prosessori laskee.
- Esimerkki: kun ohjelma laskee `a + b`, prosessori lataa `a`:n ja `b`:n rekistereihin, laskee summan ja kirjoittaa tuloksen rekisteriin.

### Välimuisti (cache)

Välimuisti on prosessorin sisällä oleva nopea puskuri keskusmuistin ja rekisterien välillä. Se on olemassa, koska keskusmuistista hakeminen on prosessorin mittakaavassa hidasta: odottaessaan prosessori ehtisi tehdä satoja laskutoimituksia.

Välimuisti on jaettu tasoihin:

- **L1** – pienin ja nopein, jokaisella ytimellä oma (kymmeniä kilotavuja). Usein jaettu erikseen ohjelmakoodille ja datalle.
- **L2** – isompi ja hieman hitaampi, yleensä ytimen oma (satoja kilotavuja – muutama megatavu).
- **L3** – suurin ja hitain, kaikkien ytimien yhteinen (kymmeniä megatavuja).

### Miten välimuisti toimii käytännössä:
1.  Prosessori tarvitsee jotain muistiosoitetta ja katsoo ensin L1:stä.
2.  Jos data löytyy, kyse on **osumasta** (cache hit) ja data saadaan heti.
3.  Jos ei löydy, kyse on **ohilaukauksesta** (cache miss), ja haku jatkuu L2:sta, sitten L3:sta ja lopulta keskusmuistista.
4.  Haettu data kopioidaan matkalla välimuistiin, jotta seuraava haku on nopea.

Välimuisti ei hae yksittäisiä tavuja vaan **välimuistirivejä** (yleensä 64 tavua kerrallaan). Tämä toimii, koska ohjelmat käyttävät usein samaa dataa uudelleen (_ajallinen paikallisuus, Temporal Locality_) ja vierekkäistä dataa peräkkäin (_tilallinen paikallisuus, Spatial Locality_), esimerkiksi taulukon alkioita järjestyksessä.
Välimuistia hallitsee prosessori itse. Käyttäjä tai käyttöjärjestelmä ei päätä, mitä sinne laitetaan.

![CPU:n tietoja](https://github.com/esalho/CompSciNewbie/blob/15a855c63d59adc6145dd3759774e44166ea6ee8/img/cpu-info.png)