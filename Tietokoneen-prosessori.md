# Eli miten prosessori toimii?

Tällä sivulla käydään läpi, mitä prosessori (suoritin, CPU, *Central Processing Unit*) oikeasti tekee, miksi isompi numero ei aina tarkoita nopeampaa konetta, miksi 100 % käyttöaste ei ole vika ja miksi tehokas prosessori pienessä kuoressa on usein huono yhdistelmä.

## 1. Mikä prosessori on?

Prosessori on tietokoneen osa, joka **suorittaa ohjelmien käskyjä**. Kaikki, mitä tietokone tekee (videon toisto, pelin fysiikka, Wordin oikoluku, hiiren osoittimen liike), on lopulta jonon pieniä käskyjä, jotka prosessori käy läpi yksi kerrallaan, todella nopeasti.

Prosessori on yllättävän "tyhmä". Se osaa vain yksinkertaisia asioita:

- laskea yhteen, vähentää, kertoa ja jakaa lukuja (eikä tämäkään onnistu ihan niin yksioikoisesti)
- verrata kahta lukua ("onko A suurempi kuin B?")
- siirtää dataa paikasta toiseen (muistista prosessoriin ja takaisin)
- hypätä toiseen kohtaan ohjelmassa (tämä mahdollistaa `if`-lauseet ja silmukat)

Prosessori ei siis ole "älykäs". Se on vain **uskomattoman nopea**: nykyprosessori voi suorittaa miljardeja käskyjä sekunnissa *jokaisessa ytimessään*.

### Opiskeluvertaus
 
Tällä sivulla käytetään vertausta opiskelusta työpöydän äärellä sillä ajatuksella, että useampi opiskelija on jakanut toisilleen eri läksytehtävät. Voi kuulostaa vähän kummalliselta, mutta sanotaan, että tehtävänä on 10 matematiikan tehtävää ja teet ne kaverin kanssa. Sinä teet viisi tehtävää ja kaverisi toiset viisi. Tai teette samoja tehtäviä samaan aikaan ja täydennätte toistenne laskuja. Ihminen kykenee paljon jännittävämpään yhteistyöhön, kuin prosessori joten tätä vertausta ei kannata ottaa ihan kirjaimellisesti.

| Opiskelussa | Tietokoneessa |
|---|---|
| Opiskelija | Prosessorin ydin |
| Läksytehtävät | Ohjelma (käskyjen jono) |
| Opiskelijan katse ja avoin kirja | Rekisterit ja L1-välimuisti |
| Työpöytä | L2- ja L3-välimuisti |
| Kodin kirjahylly | Keskusmuisti (RAM) |
| Kirjasto | SSD tai kiintolevy |
| Opiskelijoiden määrä | Ydinten määrä |
| Kuinka nopeasti opiskelija tekee tehtäviä | Kellotaajuus (GHz) |
| Kuinka taitava opiskelija on | Arkkitehtuuri ja IPC (tästä lisää myöhemmin) |
| Opiskelutilan ilmanvaihto | Jäähdytys |
 
Pidä tämä vertaus mielessä, sillä siihen palataan monta kertaa.

### Prosessorin osat lyhyesti
 
- **Ohjausyksikkö** lukee käskyn ja päättää, mitä pitää tehdä.
- **ALU** (*Arithmetic Logic Unit*) eli laskuyksikkö tekee varsinaiset laskut ja vertailut.
- **Rekisterit** ovat prosessorin sisällä olevia, todella pieniä ja todella nopeita tallennuspaikkoja. Prosessori voi laskea vain sillä datalla, joka on rekistereissä.
- **Välimuisti** (*cache*) on prosessorin sisällä olevaa pikamuistia.

> 🧠 **Muistiyhteys:** Prosessori ei voi laskea suoraan RAM-muistissa olevalla datalla. Data pitää ensin tuoda muistista rekistereihin, laskea ja viedä tulos takaisin muistiin. Siksi prosessori ja muisti ovat aina yhteistyössä, eikä kumpikaan ole hyödyllinen ilman toista. [Von Neumannin arkkitehtuuri](https://en.wikipedia.org/wiki/Von_Neumann_architecture) liittyy tähän vahvasti.
 
---

## 2. Mitä prosessori tekee: käskysykli
 
Jokainen prosessorin ydin toistaa samaa kolmen vaiheen kiertoa koko ajan, kun tietokone on päällä:
 
```mermaid
flowchart LR
    A["1. Nouda<br/>(fetch)<br/>Hae seuraava käsky muistista"] --> B["2. Tulkitse<br/>(decode)<br/>Mitä tämä käsky tarkoittaa?"]
    B --> C["3. Suorita<br/>(execute)<br/>Laske, vertaa tai siirrä dataa"]
    C --> A
```
 
1. **Nouda (fetch):** Prosessori hakee seuraavan käskyn muistista. Prosessori pitää kirjaa siitä, missä kohtaa ohjelmaa ollaan (tätä kutsutaan *ohjelmalaskuriksi*).
2. **Tulkitse (decode):** Käsky on pelkkä numerosarja. Prosessori selvittää, mitä se tarkoittaa, esimerkiksi "laske yhteen rekisterien 1 ja 2 sisällöt".
3. **Suorita (execute):** Prosessori tekee sen, mitä käsky sanoi.
Sitten sama alusta, miljardeja kertoja sekunnissa.

### Esimerkki: yksi Python-rivi
 
Kun kirjoitat Pythonissa:
 
```python
hinta = tuote + vero
```
 
prosessori tekee (hyvin yksinkertaistettuna) suunnilleen tällaisen jonon:
 
```
LATAA   R1, [tuote]     ; hae tuote-muuttujan arvo muistista rekisteriin R1
LATAA   R2, [vero]      ; hae vero-muuttujan arvo muistista rekisteriin R2
LISÄÄ   R3, R1, R2      ; laske R1 + R2, tallenna tulos rekisteriin R3
TALLENNA [hinta], R3    ; vie tulos muistiin hinta-muuttujaan
```
 
Huomaa: neljästä käskystä **kolme on datan siirtämistä** muistin ja prosessorin välillä ja vain yksi varsinaista laskemista. Oikeasti Python-rivi muuttuu vielä paljon useammaksi käskyksi, koska Python-tulkki tekee taustalla paljon työtä.
 
> 🧠 **Muistiyhteys:** Juuri tästä syystä muistin nopeus vaikuttaa niin paljon. Prosessori käyttää valtavan osan ajastaan datan odottamiseen. Tätä kutsutaan nimellä *muistimuuri* (*memory wall*): prosessorit ovat nopeutuneet vuosikymmenten aikana paljon enemmän kuin muistit.

### Liukuhihna: miksi prosessori tekee monta asiaa yhtä aikaa

Nykyprosessori ei odota, että yksi käsky on kokonaan valmis, ennen kuin aloittaa seuraavan. Se toimii kuin **pyykinpesu**:

- Huono tapa: pese, kuivaa ja viikkaa koneellinen 1, sitten vasta pese koneellinen 2.
- Hyvä tapa: kun koneellinen 1 on kuivausrummussa, koneellinen 2 on jo pesukoneessa.
Prosessori tekee samaa: kun yksi käsky on suoritusvaiheessa, seuraavaa jo tulkitaan ja sitä seuraavaa noudetaan. Tätä kutsutaan **liukuhihnaksi** (*pipeline*).

Nykyprosessorit tekevät vielä paljon monimutkaisempia temppuja:

- **Hyppyjen ennustus** (*branch prediction*): Kun ohjelmassa on `if`-lause, prosessori *arvaa* etukäteen, kumpaan suuntaan ohjelma menee, ja alkaa tehdä sitä valmiiksi. Jos arvaus menee väärin, tehty työ heitetään pois. Arvaukset osuvat yleensä oikeaan yli 95 % ajasta.
- **Epäjärjestyksessä suoritus** (*out-of-order execution*): Jos käsky joutuu odottamaan dataa muistista, prosessori suorittaa sillä välin myöhempiä käskyjä, jotka eivät ole riippuvaisia siitä datasta.
Näiden temppujen takia nykyaikainen ydin saa tehtyä **useita käskyjä yhden kellojakson aikana**. Tämä on tärkeää seuraavassa osiossa.

---

## 3. Kellotaajuus eli gigahertsit

Prosessorin sisällä on **kello**, joka tahdittaa kaiken. Jokainen "tikitys" on yksi **kellojakso**.

- 1 Hz = 1 jakso sekunnissa
- 1 GHz = 1 000 000 000 (miljardi) jaksoa sekunnissa
- 4,5 GHz = 4,5 miljardia jaksoa sekunnissa
Kellotaajuus kertoo siis, **kuinka monta kertaa sekunnissa** prosessori ottaa "askeleen". Eli vertauskuvallisesti kuinka nopeasti opiskelija tekee tehtäviä.

### Taajuus ei ole vakio

Nykyprosessorin taajuus vaihtelee koko ajan:

- **Perustaajuus** (*base clock*): taajuus, jonka valmistaja lupaa prosessorin pitävän normaalilla jäähdytyksellä pitkään kuormitettuna.
- **Turbo / boost**: suurin taajuus, johon prosessori voi nousta hetkellisesti, *jos lämpötila ja virransyöttö sallivat*. Usein vain osa ytimistä pääsee maksimitaajuuteen yhtä aikaa.
- **Lepotila**: kun kone ei tee mitään, taajuus voi pudota alle 1 GHz:iin sähkön ja lämmön säästämiseksi.
Voit nähdä tämän Windowsin Tehtävienhallinnasta (`Ctrl + Shift + Esc` → *Suorituskyky* → *Suoritin*): kohta **Nopeus** muuttuu jatkuvasti, ja kohdassa **Perusnopeus** näkyy valmistajan perustaajuus.

> ⚠️ Mainoksessa näkyvä luku on yleensä **turbotaajuus**, eli paras mahdollinen hetkellinen luku. Se ei kerro, mihin prosessori pystyy pitkän rasituksen aikana.

### Miksi taajuus ei kerro kaikkea: IPC

Tärkeä käsite on **IPC** (*Instructions Per Clock*): kuinka monta käskyä ydin saa suoritettua *yhden kellojakson aikana*.

Karkeasti:

> **Yhden ytimen nopeus ≈ kellotaajuus × IPC**

Opiskellessa oppilas voi kirjoittaa pitkiä vastaustekstejä nopeasti (korkea kellotaajuus), mutta toinen opiskelija saa sanottua saman asian paljon pienemmällä sanamäärällä (korkea IPC). Kumpi on aidosti nopeampi, riippuu kummankin _kellotaajuudesta_ sekä kyvystä _suorittaa käskyjä yhden kellojakson aikana_.

**Esimerkki historiasta:** Vuonna 2005 myytiin Intel Pentium 4 -prosessoreita, joiden taajuus oli 3,8 GHz. Nykyinen 3,0 GHz:n peruslinjan läppäriprosessori on silti **monta kertaa nopeampi** yhdelläkin ytimellä, koska sen IPC on moninkertainen. Ja sen lisäksi siinä on useita ytimiä.

**Johtopäätös:** Kahden prosessorin gigahertsejä voi verrata keskenään järkevästi vain, jos ne ovat **samaa sukupolvea ja samaa arkkitehtuuria**.

---

## 4. Ytimet ja säikeet
 
### Ytimet

Noin 20 vuotta sitten prosessoreiden taajuuden kasvattaminen törmäsi seinään: taajuuden nostaminen alkoi tuottaa liikaa lämpöä. Ratkaisuksi prosessoriin alettiin laittaa **useita ytimiä** (*core*). Jokainen ydin on käytännössä oma pieni prosessorinsa, jolla on oma käskysyklinsä.

### Säikeet (Hyper-Threading / SMT)

Monet prosessorit pystyvät ajamaan **kahta säiettä yhdellä ytimellä**. Intel kutsuu tätä nimellä *Hyper-Threading*, AMD nimellä *SMT* (*Simultaneous Multithreading*).

Idea: Kun säie 1 joutuu odottamaan dataa muistista, ydin ehtii tehdä sillä välin säikeen 2 töitä. Jos olet esimerkiksi maalannut kuvaamataidon tunnilla vesiväreillä, et todennäköisesti odota, että työsi kuivuu vaan teet jotakin muuta sen aikaa.

**Tärkeää:** Kaksi säiettä yhdellä ytimellä **ei ole yhtä hyvä kuin kaksi ydintä**. Hyöty on tyypillisesti kymmenien prosenttien luokkaa, ei kaksinkertainen. Tehtävienhallinnassa nämä näkyvät nimellä **Loogiset suorittimet**. Esimerkiksi "8 ydintä, 16 loogista suoritinta".

> 🧠 **Muistiyhteys:** Säikeistys on olemassa juuri siksi, että ytimet odottavat niin paljon muistia. Jos muisti olisi yhtä nopeaa kuin prosessori, säikeistyksestä olisi paljon vähemmän hyötyä.

### Tehoytimet ja säästöytimet (P- ja E-ytimet)

Monissa uusissa prosessoreissa (Intel, Apple, puhelinten prosessorit ja yhä useampi AMD) on **kahdenlaisia ytimiä**:

- **P-ytimet** (*Performance*): isoja, nopeita ja paljon sähköä kuluttavia. Raskaisiin tehtäviin.
- **E-ytimet** (*Efficient*): pienempiä, hitaampia ja sähköä säästäviä. Taustatehtäviin, kuten sähköpostin tarkistukseen ja päivityksiin.
Käyttöjärjestelmä päättää, millä ytimellä kukin ohjelma ajetaan. Tämän takia "16 ydintä" voi tarkoittaa esimerkiksi 6 isoa ja 10 pientä ydintä, mikä on aivan eri asia kuin 16 isoa ydintä.

### Miksi lisää ytimiä ei aina auta

Ohjelma hyötyy useasta ytimestä vain, jos sen työ **voidaan jakaa osiin**, joita tehdään samanaikaisesti.

| Tehtävä | Jakautuuko hyvin? | Miksi |
|---|---|---|
| Videon renderöinti | ✅ Erittäin hyvin | Eri kuvaruudut voi laskea eri ytimillä |
| 3D-mallinnuksen renderöinti | ✅ Erittäin hyvin | Kuva jaetaan paloihin |
| Ohjelmakoodin kääntäminen | ✅ Hyvin | Eri tiedostot voi kääntää yhtä aikaa |
| Pelit | ⚠️ Osittain | Yleensä 6–8 ydintä riittää. Peleissä yksittäisen ytimen nopeus on usein tärkeämpää |
| Selain, Office | ⚠️ Vähän | Monta välilehteä hyötyy, yksi raskas laskentataulukko ei juuri |
| Python-perusohjelma | ❌ Ei lainkaan | Tavallinen Python-ohjelma käyttää vain yhtä ydintä kerrallaan |

**Tätä kutsutaan Amdahlin laiksi:** Jos ohjelmasta vain puolet voidaan jakaa ytimille, ohjelma ei voi koskaan nopeutua yli kaksinkertaiseksi, vaikka ytimiä olisi tuhat. Hitaaksi jäävä, jakamaton osa ratkaisee.

---

## 5. Välimuisti: prosessorin oma pikamuisti

> 🧠 **Muistiyhteys:** Tämä on koko sivun tärkein muistiin liittyvä osio.

Prosessori on niin paljon nopeampi kuin RAM-muisti, että se joutuisi odottamaan jatkuvasti, jos kaikki data haettaisiin RAMista. Ratkaisu on **välimuisti** (*cache*): prosessorin sisällä on pieniä mutta erittäin nopeita muisteja, joihin tallennetaan juuri tarvittava data.

### Muistihierarkia

Mitä lähempänä ydintä muisti on, sitä nopeampi ja pienempi se on:

| Taso | Tyypillinen koko | Kuinka kauan haku kestää (noin) |
|---|---|---|
| Rekisterit | muutama sata tavua | alle 1 ns |
| L1-välimuisti | kymmeniä kilotavuja / ydin | ~1 ns |
| L2-välimuisti | 1–3 Mt / ydin | ~3–5 ns |
| L3-välimuisti | 8–100+ Mt, jaettu kaikkien ytimien kesken | ~10–20 ns |
| RAM | 8–64 Gt | ~60–100 ns |
| NVMe SSD | satoja gigatavuja | ~20–100 µs |
| Kiintolevy (HDD) | teratavuja | ~5–10 ms |

*(ns = nanosekunti = sekunnin miljardisosa, µs = mikrosekunti = sekunnin miljoonasosa, ms = millisekunti = sekunnin tuhannesosa)*

### Ihmisen aikaskaalassa

Nanosekunnit ovat mahdottomia hahmottaa. Kuvitellaan, että **L1-välimuistista haku kestäisi 1 sekunnin**. Silloin:

| Haku | Kestäisi |
|---|---|
| L1-välimuisti | 1 sekunti |
| L3-välimuisti | noin 15 sekuntia |
| RAM | noin puolitoista minuuttia |
| NVMe SSD | noin puoli vuorokautta |
| Kiintolevy | lähes kaksi kuukautta |

Tästä näkee, miksi:

- prosessori tarvitsee välimuistia, sillä muuten se odottaisi RAMia koko ajan.
- **liian vähän RAMia tekee koneesta todella hitaan.** Kun RAM loppuu, Windows siirtää dataa levylle (*sivutus*, *page file*). Prosessori ei tällöin ole kiireinen vaan **odottaa**. Tehtävienhallinnassa tämä näkyy usein niin, että levyn käyttö on korkea mutta suorittimen käyttö matala.

### Miksi välimuisti toimii

Välimuisti toimii, koska ohjelmat käyttävät dataa ennustettavasti:

- **Ajallinen paikallisuus:** Juuri käytettyä dataa käytetään todennäköisesti pian uudestaan (esim. silmukan laskurimuuttuja).
- **Tilallinen paikallisuus:** Kun ohjelma käyttää jotain kohtaa muistista, se käyttää todennäköisesti pian viereisiäkin kohtia (esim. listan seuraavaa alkiota).

Siksi prosessori ei hae muistista yhtä tavua kerrallaan, vaan aina kokonaisen "rivin" (tyypillisesti 64 tavua). Ohjelmoijalle tästä seuraa käytännön vinkki: **datan läpikäynti järjestyksessä on nopeampaa kuin hyppiminen satunnaisesti ympäri muistia.** Erilaisista tietorakenteista voisi tehdä ihan oman materiaalin, sillä ne ovat ohjelmoinnissa hyvin tärkeässä roolissa.

### Välimuistin koko näkyy myös mallinimessä

AMD:n **X3D**-prosessoreissa (esim. *Ryzen 7 9800X3D*) prosessorin päälle on pinottu ylimääräinen kerros L3-välimuistia. Taajuus ei ole niissä suurempi, mutta ne ovat peleissä usein nopeimpia prosessoreita, koska peli löytää tarvitsemansa datan useammin välimuistista. Tämä on hyvä esimerkki siitä, että **gigahertsit eivät ole ainoa mittari**.

---

## 6. Miksi isompi numero ei aina ole parempi

Prosessoreiden tekniset tiedot ovat täynnä numeroita. Tässä yhteenveto siitä, mitä kukin numero oikeasti kertoo:

| Numero | Mitä se kertoo | Miksi se ei yksinään riitä |
|---|---|---|
| GHz (taajuus) | Kellojaksoja sekunnissa | Eri arkkitehtuurit tekevät jaksossa eri määrän työtä (IPC). Turboluku on vain hetkellinen huippu. |
| Ytimien määrä | Montako asiaa voi tehdä aidosti samaan aikaan | Hyödyllinen vain, jos ohjelma osaa jakaa työn. P- ja E-ytimet eivät ole samanarvoisia. |
| Säikeiden määrä | Loogiset suorittimet | Säie ei ole yhtä hyvä kuin ydin |
| Välimuistin koko | Paljonko pikamuistia on | Hyöty riippuu ohjelmasta. Peleille hyvin tärkeää, Officelle vähemmän. |
| Mallinumero (i5 → i7, 5 → 7) | Sijoitus valmistajan *saman sukupolven* tuotteissa | Vanha i7 voi olla hitaampi kuin uusi i5 |
| TDP / teho (W) | Kuinka paljon lämpöä prosessori tuottaa ja jäähdytyksen pitää poistaa | Iso luku ei tarkoita parempaa vaan sitä, että se vaatii enemmän jäähdytystä |
| Valmistusprosessi (nm) | Valmistustekniikan sukupolvi | Nykyään lähinnä markkinointinimi, eivätkä eri valmistajien luvut ole vertailukelpoisia |

### Esimerkki: kumpi kone on parempi?

| | Kone A | Kone B |
|---|---|---|
| Prosessori | Core i7, 8. sukupolvi (2018) | Core i5 / Core Ultra 5, uusi sukupolvi |
| Turbotaajuus | 4,6 GHz | 4,5 GHz |
| Ytimet | 4 | 10–14 (P + E) |
| RAM | 8 Gt | 16 Gt |
| Levy | Kiintolevy (HDD) | NVMe SSD |

Moni valitsisi koneen A, koska "i7 on parempi kuin i5" ja "4,6 > 4,5". Kone B on kuitenkin **käytännössä joka asiassa selvästi nopeampi**: uudempi arkkitehtuuri, enemmän ytimiä, tuplasti RAMia ja SSD-levy.

> 🧠 **Muistiyhteys:** Tavallisessa koulu- ja toimistokäytössä koneen tuntuma riippuu usein enemmän **RAMin määrästä ja levyn tyypistä** kuin prosessorista. Vanhan koneen päivittäminen SSD-levyyn ja lisämuistiin voi tuntua suuremmalta parannukselta kuin prosessorin vaihto.

### Miten prosessoreita sitten kannattaa verrata?

- **Vertailutestit (benchmarkit):** Esim. *Cinebench* tai *Geekbench*. Ne kertovat sekä yhden ytimen (*single-core*) että kaikkien ytimien (*multi-core*) suorituskyvyn. Muista, että läppärin tulos riippuu myös sen jäähdytyksestä.
- **Arvostelut, joissa on testattu oikeaa käyttöä:** pelien kuvataajuus, videon renderöintiaika jne.
- **Kysy ensin: mihin konetta käytetään?** Katso taulukko alta.

| Käyttötarkoitus | Mikä on tärkeintä |
|---|---|
| Koulu, toimisto, selain | Riittävä RAM (16 Gt) ja SSD. Mikä tahansa nykyprosessori riittää. |
| Pelaaminen | Ensin näytönohjain, sitten nopeat ytimet ja iso välimuisti. 6–8 hyvää ydintä riittää. |
| Videoeditointi, 3D, ohjelmointi isoissa projekteissa | Paljon ytimiä, paljon RAMia, hyvä jäähdytys |
| Ohut ja kevyt läppäri, pitkä akunkesto | Energiatehokas prosessori (U-sarja, ARM) |

---

