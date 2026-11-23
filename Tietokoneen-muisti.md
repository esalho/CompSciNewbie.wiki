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