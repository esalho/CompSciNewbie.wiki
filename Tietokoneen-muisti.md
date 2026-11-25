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

Kuvassa esimerkki prosessorin spekseistä, jossa näkyy myös kuinka paljon siinä on välimuistia.

## Keskusmuisti (RAM)

Keskusmuisti on tietokoneen työmuisti: siellä on kaikki se, mitä käynnissä olevat ohjelmat ja käyttöjärjestelmä juuri nyt käyttävät. Sitä on tyypillisesti 8–32 Gt, riippuen hieman tietokoneen käyttötarkoituksesta.

### Mitä keskusmuistissa on?

- Käyttöjärjestelmän ydin ja sen tarvitsemat tiedot (esim. ajurit, avoimien tiedostojen kirjanpito).
- Jokaisen käynnissä olevan ohjelman koodi ja data. Kun avaat selaimen, sen ohjelmakoodi ladataan levyltä RAMiin, ja jokainen välilehti varaa lisää muistia sivun tekstille, kuville ja skripteille.
- Tiedostovälimuisti: käyttöjärjestelmä pitää äskettäin luettuja tiedostoja RAMissa, jotta niiden avaaminen uudelleen olisi nopeaa. Tämä muisti vapautetaan heti, jos ohjelmat tarvitsevat sitä.

### Haihtuva muisti

RAM on **haihtuvaa** (volatile): sen sisältö häviää, kun virta katkeaa. DRAM-muistin bitit ovat pieniä sähkövarauksia, jotka vuotavat pois, joten muistipiiri joutuu virkistämään (refresh) niitä jatkuvasti, kymmeniä kertoja sekunnissa. Siksi tallentamaton Word-dokumentti katoaa, kun akku loppuu.

### Prosessit ja muistin jakaminen

Jokainen käynnissä oleva ohjelma on käyttöjärjestelmälle **prosessi**, jolla on oma, muista erotettu muistialueensa. Käyttöjärjestelmä toimii kuin kirjastonhoitaja:

- se antaa ohjelmalle muistia, kun ohjelma pyytää sitä
- se estää ohjelmia lukemasta tai sotkemasta toistensa muistia (siksi yksi kaatuva ohjelma ei yleensä kaada koko konetta)
- se ottaa muistin takaisin, kun ohjelma suljetaan.

Ohjelmoijan näkökulmasta: kun ohjelmassa luodaan muuttuja, taulukko tai olio, se varataan juuri keskusmuistista.

## Tallennusmuisti (SSD ja HDD)

Tallennusmuisti säilyttää tiedot myös ilman virtaa: käyttöjärjestelmä, asennetut ohjelmat ja omat tiedostot. Se on pysyvää (non-volatile), suurta (satoja gigatavuja – useita teratavuja) ja halpaa, mutta moninkertaisesti hitaampaa kuin RAM.

- **SSD (Solid State Drive)** tallentaa bitit flash-muistisoluihin sähkövarauksina, jotka pysyvät paikallaan ilman virtaa. Liikkuvia osia ei ole. Nykyiset NVMe-SSD:t liitetään suoraan emolevyn PCIe-väylään ja ovat selvästi vanhoja SATA-SSD:itä nopeampia.
- **HDD (kiintolevy)** tallentaa bitit magneettisesti pyöriville levyille. Lukupään pitää fyysisesti siirtyä oikeaan kohtaan ja odottaa, että levy pyörähtää paikalleen. Siksi HDD on erittäin hidas satunnaisissa hauissa.

**Tärkeä ero:** prosessori ei voi käyttää tallennusmuistin dataa suoraan. Jotta ohjelma voi käyttää tiedostoa, käyttöjärjestelmä lukee sen ensin keskusmuistiin. Tallennus taas tarkoittaa, että RAMissa oleva data kirjoitetaan takaisin levylle. Arkikielessä sanaa "muisti" käytetään usein molemmista ("puhelimessa on 128 gigaa muistia").

## Miten data kulkee tasojen välillä

Data kulkee aina portaittain: levyltä keskusmuistiin, keskusmuistista välimuistiin ja välimuistista rekistereihin. Suoraan levyltä prosessorille ei ole oikotietä.

### Esimerkki: avaat pelin
1.  Tuplaklikkaat pelin kuvaketta. Käyttöjärjestelmä luo pelille uuden prosessin ja varaa sille muistialueen.
2.  Pelin ohjelmakoodi ja ensimmäiset tiedostot (valikot, ensimmäinen kenttä) luetaan SSD:ltä keskusmuistiin. Tämä on latausruutu.
3.  Kun peli pyörii, prosessori hakee koodia ja dataa RAMista välimuistiin 64 tavun riveinä.
4.  Prosessori lataa tarvittavat arvot (esim. pelaajan sijainti ja nopeus) välimuistista rekistereihin, laskee uuden sijainnin ja kirjoittaa tuloksen takaisin.
5.  Kun siirryt uuteen kenttään, sen tiedostot luetaan taas levyltä RAMiin: uusi latausruutu.
6.  Kun tallennat pelin, tallennustiedot kirjoitetaan RAMista levylle, jotta ne säilyvät sammutuksen yli.

### Tasot rinnakkain

| Taso | Tyypillinen koko | Hakuviive | Jos L1-haku kestäisi 1s | Säilyykö ilman virtaa? |
|---|---|---|---|---|
| Rekisterit | alle 1 kt / ydin | alle 1 ns | alle sekunnin | Ei |
| L1-välimuisti | 32–64 kt / ydin | ~1 ns | 1 sekunti | Ei |
| L2-välimuisti | 0,25–2 Mt / ydin | ~4 ns | 4 sekuntia | Ei |
| L3-välimuisti | 8–64 Mt (yhteinen) | ~10–20 ns | 10–20 sekuntia | Ei |
| Keskusmuisti (RAM) | 8–32 Gt | ~80–100 ns | noin puolitoista minuuttia | Ei |
| NVMe-SSD | 256 Gt – 2 Tt | ~20–100 µs | 6 tuntia – 1 vuorokausi | Kyllä |
| HDD | 1–10 Tt | ~5–10 ms | 2–4 kuukautta | Kyllä |

Tästä näkee, miksi muistin loppuminen on niin tuntuvaa: jos data joudutaan hakemaan RAMin sijaan levyltä, haku hidastuu satoja tai tuhansia kertoja.

## Virtuaalimuisti ja sivutus: kun RAM loppuu

Kun ohjelmat tarvitsevat yhteensä enemmän muistia kuin koneessa on RAMia, käyttöjärjestelmä siirtää vähän käytettyjä osia keskusmuistista levylle. Kone ei kaadu, mutta se hidastuu selvästi.

### Virtuaalimuisti

Ohjelmat eivät käytä fyysisiä muistiosoitteita suoraan. Jokainen prosessi näkee oman virtuaalisen osoiteavaruutensa, ja prosessorin muistinhallintayksikkö (MMU) kääntää jokaisen osoitteen oikeaksi fyysiseksi osoitteeksi käyttöjärjestelmän ylläpitämien sivutaulujen avulla.

Muisti jaetaan sivuihin, tavallisesti 4 kt kokoisiin paloihin. Sivu voi sijaita joko RAMissa tai levyllä, eikä ohjelma tiedä eroa. Tämä mahdollistaa sen, että ohjelmat voivat yhteensä käyttää enemmän muistia kuin RAMia fyysisesti on.

### Sivutus vaihe vaiheelta

1.  RAM alkaa täyttyä, koska auki on paljon ohjelmia.
2.  Käyttöjärjestelmä valitsee sivuja, joita ei ole käytetty vähään aikaan (esim. pienennettynä olevan ohjelman muisti), ja kirjoittaa ne levylle sivutustiedostoon. Windowsissa se on piilotettu tiedosto C:\pagefile.sys, Linuxissa swap-osio tai -tiedosto.
3.  Vapautunut RAM annetaan ohjelmalle, joka tarvitsee sitä nyt.
4.  Kun palaat pienennettyyn ohjelmaan, sen sivuja ei löydy RAMista. Syntyy sivuvirhe (page fault): ei virhe sanan varsinaisessa merkityksessä, vaan merkki käyttöjärjestelmälle hakea sivut levyltä.
5.  Käyttöjärjestelmä lukee sivut takaisin RAMiin ja siirtää tarvittaessa jotain muuta levylle niiden tieltä. Tämä on se hetki, kun ohjelma "herää" hitaasti.

Windows yrittää ensin **pakata** vähän käytettyjä sivuja RAMin sisällä ennen kuin kirjoittaa niitä levylle. Pakkaaminen vie prosessoriaikaa, mutta on silti paljon nopeampaa kuin levylle kirjoittaminen.

### Kun sivutus karkaa käsistä: thrashing

Jos käytössä olevat ohjelmat tarvitsevat jatkuvasti enemmän muistia kuin RAMia on, käyttöjärjestelmä siirtää samoja sivuja edestakaisin levyn ja RAMin välillä. Tätä kutsutaan nimellä thrashing ("rimpuilu"). Kone käyttää suurimman osan ajastaan sivujen siirtelyyn eikä varsinaiseen työhön: hiiri nykii, ikkunat jäätyvät ja levyn käyttöaste on 100 %. HDD-koneessa tämä on erittäin tuskallista, SSD:llä lievempää, mutta selvästi tuntuvaa.

## Tilanteet, jotka vaikuttavat muistin toimintaan

Useimmat muistiongelmat johtuvat siitä, että RAM loppuu ja kone joutuu turvautumaan levyyn. Alla yleisimmät syyt arkikäytössä.

Miltä se näyttää | Mitä auttaa
-- | --
Ohjelmien välillä vaihtaminen on hidasta, levyä käytetään jatkuvasti | Vähemmän ohjelmia auki kerralla, lisää RAMia
Selain vie gigatavuja, vanhat välilehdet latautuvat uudelleen | Välilehtien sulkeminen, selaimen muistinsäästötila
Ohjelman muistinkäyttö kasvaa tunti tunnilta | Ohjelman uudelleenkäynnistys, päivitys
Kone hidastuu vähitellen, outoja häiriöitä | Uudelleenkäynnistys
Kone on hidas heti käynnistyksen jälkeen | Turhien käynnistysohjelmien poistaminen Tehtävienhallinnasta
Ilmoitus "Muisti vähissä", ohjelmat kaatuvat | Levytilan vapauttaminen
Vapaata RAMia on vähemmän kuin tarran luku lupaa | Huomioidaan, kun arvioidaan RAMin riittävyyttä
Satunnaiset kaatumiset, bluescreen, korruptoituneet tiedostot | Windowsin muistin diagnostiikka (mdsched.exe), muistipiirin vaihto

### Ohjelmoijan näkökulma: välimuistiystävällinen koodi

Myös ohjelman rakenne vaikuttaa muistin toimintaan. Koska välimuisti hakee 64 tavun rivejä, data, jota luetaan peräkkäin muistissa, on nopeaa. Hyppiminen ympäri muistia aiheuttaa jatkuvia ohilaukauksia.

**Esimerkki:** kaksiulotteinen taulukko on muistissa rivi kerrallaan. Kun se käydään läpi rivi kerrallaan, jokainen haettu välimuistirivi käytetään kokonaan. Kun se käydään läpi sarake kerrallaan, joka ikinen luku voi olla eri välimuistirivillä. Sama laskenta voi olla suurilla taulukoilla moninkertaisesti hitaampaa pelkästään läpikäyntijärjestyksen takia.

```
// Nopea: kulkee muistissa peräkkäin
for (int rivi = 0; rivi < N; rivi++)
    for (int sarake = 0; sarake < N; sarake++)
        summa += taulukko[rivi][sarake];

// Hidas: hyppää joka kierroksella toiselle riville
for (int sarake = 0; sarake < N; sarake++)
    for (int rivi = 0; rivi < N; rivi++)
        summa += taulukko[rivi][sarake];
```

## Miksi uudelleenkäynnistys auttaa

Uudelleenkäynnistys tyhjentää keskusmuistin kokonaan ja aloittaa puhtaalta pöydältä. Kaikki vuotanut muisti, jumiin jääneet prosessit ja sivutustiedostoon siirretyt sivut häviävät, ja käyttöjärjestelmä lataa vain sen, mitä käynnistys oikeasti tarvitsee.

Windows-erikoisuus: "Sammuta" ei ole sama kuin "Käynnistä uudelleen". Kun Windowsin nopea käynnistys on päällä (oletuksena useimmissa koneissa), sammutus tallentaa käyttöjärjestelmän ytimen tilan levylle ja palauttaa sen seuraavalla käynnistyksellä, vrt. lepotila. Ohjelmat suljetaan, mutta ytimen ja ajurien muisti ei tyhjenny. Vain Käynnistä uudelleen tekee täysin puhtaan käynnistyksen. Siksi "sammutin koneen eilen" ei aina korjaa ongelmaa, mutta uudelleenkäynnistys korjaa.

Myös ohjelman sulkeminen ja avaaminen uudelleen auttaa, jos ongelma on yhdessä ohjelmassa (esim. muistia vuotava selain). Koko koneen uudelleenkäynnistys on silti varmin tapa.