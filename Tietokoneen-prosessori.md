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

## 7. 100 % käyttöaste: hyvä vai huono asia?

Yleinen ajatus on: "Tehtävienhallinta näyttää 100 %, eli prosessori on liian huono." **Tämä ei pidä paikkaansa.**

### Prosessori on tehty laskemaan

Ajattele asiaa näin: Jos annat prosessorille ison tehtävän, esimerkiksi videon renderöinnin, **haluat, että se käyttää 100 % tehostaan**. Silloin työ valmistuu mahdollisimman nopeasti. Jos prosessori käyttäisi vain 50 %, työ kestäisi pidempään.

Käyttämätön prosessorin aika on hukattua aikaa. Siksi **100 % käyttöaste raskaan työn aikana on täysin normaalia ja jopa toivottavaa.

### Mitä prosentti oikeastaan tarkoittaa?

Prosessori ei oikeasti voi toimia "50 % teholla". Joka hetki ydin joko suorittaa jotain tai on lepotilassa. Tehtävienhallinnan prosenttiluku kertoo, **kuinka suuren osan ajasta** ytimet olivat työssä viimeisen hetken aikana. Windowsissa luvussa huomioidaan lisäksi, kuinka korkealla taajuudella prosessori toimi, joten se on suuntaa antava eikä tarkka mittaus.

### Mutta miksi kone lagaa, kun käyttöaste on 100 %?

Hyvä kysymys. Jos jokin ohjelma pitää prosessoria täystyöllistettynä, muut ohjelmat joutuvat **jonottamaan**. Käyttöjärjestelmän *ajastin* (*scheduler*) jakaa prosessorin aikaa ohjelmille pieninä palasina, mutta kun kaikki haluavat aikaa yhtä aikaa, jokainen saa vähemmän. Siksi hiiri voi nykiä tai ikkunat avautua hitaasti. Tämän takia jos kone toimii hitaasti **pitää ensisijaisesti odottaa** sen sijaan, että yrität avata jotakin ohjelmaa useamman kerran.

Eli **100 % ei ole ongelma, jos se johtuu siitä, mitä olet itse tekemässä.** Se on ongelma, jos:

- mikään ohjelmasi ei pitäisi tehdä raskasta työtä, mutta käyttöaste on silti jatkuvasti korkea
- yksi prosessi syö prosessoria ilman näkyvää syytä (jumittunut ohjelma, haittaohjelma tai kryptovaluutan louhija)
- käyttöaste on 100 % aina, vaikka kone on juuri käynnistetty eikä mitään ole auki

> **Huom:** Windows tekee usein taustatöitä heti käynnistyksen jälkeen tai kun kone on ollut käyttämättä: päivityksiä, virustorjunnan skannausta ja hakuindeksin päivitystä. Muutaman minuutin korkea käyttöaste käynnistyksen jälkeen on normaalia. Koulun koneet saattavat myös tehdä taustalla enemmän töitä verrattuna omaan kotikoneeseen, eikä olisi ennenkuulumatonta, että Windowsissa nyrjähtää jokin osa, joka voi aiheuttaa jumiutumisia. Jos koulun kone jäätyilee systemaattisesti, kerro siitä opettajalle, jotta asia voidaan kertoa IT-tuelle.

### Tärkeä vianetsintävinkki: yksi ydin täynnä

Kuvitellaan prosessori, jossa on 8 loogista suoritinta. Jos yksi ohjelma pitää **yhden** ytimen täysin varattuna, Tehtävienhallinta näyttää kokonaiskäytöksi vain noin **12–13 %** (1/8 = 12,5 %).

Kokonaisluku näyttää pieneltä, mutta ohjelma voi silti olla jumissa tai hidas, koska se ei pysty käyttämään muita ytimiä.

**Näin näet kaikki ytimet erikseen:** Tehtävienhallinta → *Suorituskyky* → *Suoritin* → napsauta kaaviota hiiren oikealla → *Muuta kaavio muotoon* → *Loogiset suorittimet*.

### Kun 100 % liittyy oikeasti muistiin

> 🧠 **Muistiyhteys:** Jos koneen RAM on täynnä, kone voi olla todella hidas, vaikka prosessorin käyttöaste on matala. Prosessori ei ole kiireinen vaan odottaa dataa levyltä. Katso siis aina Tehtävienhallinnasta **suoritin, muisti ja levy yhdessä**:
>
> | Mitä näet | Todennäköinen syy |
> |---|---|
> | Suoritin 100 %, muisti ok, levy ok | Jokin ohjelma laskee paljon. Normaalia, jos se olet sinä. |
> | Suoritin matala, muisti 90–100 %, levy korkea | RAM loppu, kone sivuttaa levylle. Sulje ohjelmia, käynnistä uudelleen tai lisää RAMia. |
> | Suoritin matala, levy 100 % | Hidas kiintolevy tai päivitykset/skannaus taustalla |
> | Suoritin korkea, vaikka mitään ei ole auki | Taustaprosessi jumissa tai haittaohjelma. Tutki Prosessit-välilehti. |
>
> Uudelleenkäynnistys auttaa usein myös prosessoriongelmiin samasta syystä kuin muistiongelmiin: se sulkee jumittuneet ja "karanneet" prosessit, jotka pyörivät taustalla turhaan.

---

## 8. Lämpö, teho ja jäähdytys

### Kaikki sähkö muuttuu lämmöksi

Prosessori ei "kuluta" sähköä samalla tavalla kuin moottori, joka tekee mekaanista työtä. **Käytännössä kaikki prosessorin käyttämä sähkö muuttuu lämmöksi.** Jos prosessori ottaa 100 wattia, se tuottaa 100 wattia lämpöä. Se on suunnilleen pienen sähköpatterin verran, mutta postimerkin kokoisella alueella.

Tämä lämpö on saatava pois, muuten prosessori kuumenee nopeasti vaurioitumislämpötilaan.

### Miksi teho kasvaa niin nopeasti taajuuden mukana

Prosessorin tehonkulutus noudattaa (yksinkertaistettuna) kaavaa:

> **Teho ≈ C × V² × f**
>
> C = piirin ominaisuuksiin liittyvä vakio, V = jännite, f = taajuus

Taajuuden nostaminen vaatii yleensä myös **jännitteen** nostamista, ja jännite on kaavassa **toisessa potenssissa**. Siksi:

- Viimeiset muutama sata megahertsiä maksavat **todella paljon** lisää tehoa ja lämpöä.
- Prosessori, joka toimii 10 % hitaammin, voi kuluttaa jopa kolmanneksen vähemmän sähköä.
- Ylikellottaminen on vaikeaa ja vaatii sitä varten kehitettyjä jäähdytysaineita ja -laitteita.

Tämä on myös syy siihen, miksi prosessoreihin alettiin lisätä ytimiä taajuuden nostamisen sijaan.

### Lämpörajoitus (thermal throttling)

Nykyprosessorit suojelevat itseään. Kun lämpötila nousee liian korkeaksi (tyypillisesti noin 95–105 °C mallista riippuen), prosessori **laskee omaa taajuuttaan**, kunnes lämpötila pysyy hallinnassa. Tätä kutsutaan **lämpörajoitukseksi** tai **kuristamiseksi** (*thermal throttling*).

Huomaa kaksi asiaa:

1. **Korkea lämpötila ei yksinään ole vika.** Monet nykyprosessorit on suunniteltu toimimaan raskaan kuorman aikana lähellä lämpörajaansa, ja ne käyttävät kaiken jäähdytyksen tarjoaman tilan hyödyksi. 90 °C pelin aikana ohuessa läppärissä voi olla täysin normaalia.
2. **Ongelma on, jos prosessori joutuu kuristamaan voimakkaasti.** Silloin kalliin prosessorin suorituskyky menee hukkaan.

### Tehokas prosessori pienessä kuoressa

Tämä on yksi tärkeimmistä asioista ymmärtää koneita valitessa ja vikoja selvittäessä.

**Prosessorin suorituskyky pitkällä aikavälillä riippuu siitä, kuinka paljon lämpöä jäähdytys pystyy poistamaan.**

Sama prosessorimalli voi toimia aivan eri tavalla eri koneissa:

| | Ohut läppäri | Paksu pelikone-läppäri | Pöytäkone |
|---|---|---|---|
| Jäähdytys pystyy poistamaan | ~15–30 W | ~45–100+ W | ~65–250+ W |
| Toiminta lyhyessä rasituksessa | Nopea (turbo) | Nopea | Nopea |
| Toiminta 10 minuutin rasituksessa | Taajuus putoaa selvästi | Pysyy melko korkeana | Pysyy korkeana |

**Käytännön seuraukset:**

- **Kalliimpi prosessori ohuessa koneessa voi olla pitkässä rasituksessa hitaampi kuin halvempi prosessori koneessa, jossa on parempi jäähdytys.** Koneen valmistaja voi myös rajoittaa prosessorin tehoa tarkoituksella (niin kutsutut *tehorajat*, *PL1/PL2*), jotta kone pysyy viileänä ja hiljaisena.
- Pienet "minikoneet" ja hyvin ohuet läppärit on suunniteltu tyypillisesti kevyeen käyttöön.
- Valmistajan ilmoittama huipputaajuus ei kerro mitään siitä, kuinka hyvin kone jäähtyy.

### Jäähdytyksen vihollisia (IT-tuen näkökulma)

Nämä ovat tyypillisiä syitä, miksi aiemmin hyvin toiminut kone alkaa yhtäkkiä hidastella:

| Ongelma | Mitä tapahtuu | Ratkaisu |
|---|---|---|
| **Pöly** tuulettimessa ja jäähdytysrivoissa | Ilma ei kulje, lämpö ei poistu | Puhdistus paineilmalla (pidä tuuletin paikallaan puhdistuksen aikana) |
| **Tukitut ilmanottoaukot** | Läppäri sängyssä, sohvalla tai sylissä | Kova ja tasainen alusta |
| **Kuivunut lämpötahna** prosessorin ja jäähdytyksen välissä | Lämpö ei siirry prosessorilta jäähdytyssiilille | Tahnan vaihto (vanhemmissa koneissa, useiden vuosien jälkeen) |
| **Rikkinäinen tai hidas tuuletin** | Ei ilmavirtaa | Tuulettimen vaihto |
| **Kuuma ympäristö** | Jäähdytys toimii huonommin, kun ilmakin on lämmintä | Viileämpi paikka |
| **Virransäästötila** tai akkukäyttö | Windows tai valmistajan ohjelma rajoittaa tehoa tarkoituksella | Tarkista Windowsin virtatila ja valmistajan oma hallintaohjelma |

**Lämpötilojen seuraaminen:** Windowsin Tehtävienhallinta näyttää näytönohjaimen lämpötilan, mutta ei yleensä prosessorin. Prosessorin lämpötilat ja taajuudet näet esimerkiksi ilmaisella *HWiNFO*-ohjelmalla, jota opettajakin on demonnut omalla koneellaan.

---

## 9. Mallinimien lukeminen

Valmistajien nimeämiskäytännöt muuttuvat usein, joten tässä on vain yleiset periaatteet.

### Intel

Esimerkkejä: *Core i5-12400F*, *Core i7-1355U*, *Core Ultra 7 155H*, *Core Ultra 9 285K*

- **Tuoteluokka:** i3 / i5 / i7 / i9 (vanhempi nimeäminen) tai Core Ultra 5 / 7 / 9 (uudempi nimeäminen). Suurempi luku on parempi **saman sukupolven sisällä**.
- **Sukupolvi:** Vanhemmissa nimissä mallinumeron alku, esim. *i5-**12**400* = 12. sukupolvi.
- **Pääte (kirjain lopussa)** kertoo paljon:

| Pääte | Merkitys |
|---|---|
| K | Pöytäkone, ylikellotettava, korkeat taajuudet |
| F | Ei integroitua grafiikkaa (tarvitsee erillisen näytönohjaimen) |
| KF | Molemmat edellä mainitut |
| U | Läppäri, matala virrankulutus, ohuet koneet |
| P | Läppäri, keskitason virrankulutus |
| H / HX | Läppäri, korkea suorituskyky, vaatii hyvän jäähdytyksen |
| V | Uudempi energiatehokas läppärisarja |

### AMD

Esimerkkejä: *Ryzen 5 7600*, *Ryzen 7 9800X3D*, *Ryzen AI 9 HX 370*

- **Tuoteluokka:** Ryzen 3 / 5 / 7 / 9. Suurempi on parempi saman sukupolven sisällä.
- **Päätteet:** X (korkeammat taajuudet), X3D (ylimääräinen välimuisti, hyvä peleihin), G (integroitu grafiikka), U / HS / HX (läppärit, kuten Intelillä).
- AMD:n läppäriprosessoreiden numerointi on ollut sekavaa: samannäköinen numero voi kätkeä alleen eri ikäisiä arkkitehtuureja. **Tarkista aina tarkka malli valmistajan sivuilta.**
### Tärkein sääntö

> **Kirjaimet ja numerot ovat vertailukelpoisia vain saman valmistajan saman sukupolven sisällä.** Kun vertaat eri vuosien tai eri valmistajien prosessoreita, katso vertailutestejä.

---

## 10. x86 ja ARM: eri prosessoriperheet

Prosessorit puhuvat eri "kieliä", eli niillä on erilainen **käskykanta** (*instruction set*). Ohjelma, joka on käännetty yhdelle käskykannalle, ei toimi suoraan toisella.

| | x86-64 | ARM |
|---|---|---|
| Valmistajia | Intel, AMD | Apple (M-sarja), Qualcomm (Snapdragon), puhelinvalmistajat |
| Missä | Useimmat Windows-PC:t ja palvelimet | Puhelimet, tabletit, uudet Macit, osa Windows-läppäreistä |
| Vahvuus | Valtava ohjelmatuki, vuosikymmenten yhteensopivuus | Erittäin hyvä energiatehokkuus, pitkä akunkesto |

ARM-pohjaisissa Windows-koneissa vanhat x86-ohjelmat toimivat yleensä **emuloinnin** avulla. Emulointi tarkoittaa, että käännös tehdään lennossa, joten osa ohjelmista voi toimia hitaammin. Esimerkiksi vanhat ajurit ja jotkin pelien huijauksenestojärjestelmät eivät välttämättä toimi lainkaan.

> 🧠 **Muistiyhteys:** Nykyiset tietokoneet ovat **64-bittisiä**. Se tarkoittaa, että prosessorin rekisterit ja muistiosoitteet ovat 64 bitin levyisiä. Vanhat 32-bittiset järjestelmät pystyivät osoittamaan vain noin 4 Gt muistia (2³² tavua), mikä oli yksi suurimmista syistä siirtyä 64 bittiin.
>
> Apple M -sarjan koneissa RAM on samassa paketissa prosessorin kanssa (*unified memory*), ja sekä prosessori että näytönohjain käyttävät samaa muistia. Siksi muistia ei voi lisätä jälkikäteen.

---

## 11. Myytit ja totuudet

| Myytti | Totuus |
|---|---|
| "Enemmän GHz = nopeampi" | Vain saman arkkitehtuurin sisällä. IPC, välimuisti ja jäähdytys vaikuttavat yhtä paljon. |
| "Enemmän ytimiä = nopeampi kaikessa" | Vain jos ohjelma osaa käyttää niitä. Peleissä ja tavallisessa käytössä 6–8 hyvää ydintä riittää useimmille. |
| "i7 on aina parempi kuin i5" | Vain saman sukupolven sisällä. Uusi i5 voittaa usein vanhan i7:n. |
| "100 % käyttöaste tarkoittaa, että prosessori on huono" | Se tarkoittaa, että prosessorilla on töitä. Raskaassa työssä se on toivottavaa. |
| "Matala käyttöaste tarkoittaa, ettei ole ongelmaa" | Yksi ydin voi olla täynnä, vaikka kokonaisluku on 12 %. Tai kone voi odottaa muistia tai levyä. |
| "Prosessori 90 °C:ssa on rikki" | Monet nykyprosessorit toimivat suunnitellusti lähellä lämpörajaansa. Ongelma on vasta voimakas kuristaminen. |
| "Sama prosessori = sama suorituskyky" | Jäähdytys ja koneen valmistajan asettamat tehorajat vaikuttavat todella paljon. |
| "Hidas kone tarvitsee paremman prosessorin" | Usein syy on liian vähäinen RAM, hidas kiintolevy, pöly tai taustaohjelmat. |

---

## 12. Vianetsintä: kun kone tuntuu hitaalta

Käy läpi tämä järjestyksessä ennen kuin päätät, että prosessori on liian heikko:

1. **Onko kone käynnistetty hiljattain uudelleen?** Tehtävienhallinta → *Suorituskyky* → *Suoritin* → **Käyttöaika**. Huomaa, että Windowsin "Sammuta" ei pikakäynnistyksen takia välttämättä nollaa käyttöaikaa, mutta **"Käynnistä uudelleen"** nollaa.
2. **Katso suoritin, muisti ja levy yhdessä**.
3. **Mikä prosessi kuormittaa?** *Prosessit*-välilehti, järjestä *Suoritin*-sarakkeen mukaan. Tunnistatko ohjelman? Kuuluuko se olla käynnissä?
4. **Onko yksi ydin täynnä?** Vaihda kaavio näyttämään loogiset suorittimet.
5. **Onko kone kuuma tai tuuletin äänekäs?** Tarkista ilmanottoaukot ja pöly. Seuraa taajuutta rasituksen aikana: jos *Nopeus* putoaa selvästi alle perusnopeuden, kone todennäköisesti kuristaa lämmön takia.
6. **Onko virransäästötila päällä tai onko kone akulla?** Kytke laturi ja tarkista virtatila.
7. **Onko taustalla päivityksiä tai virustarkistus?** Odota hetki tai tarkista Windows Update.

---

Lopuksi voinee todeta, että prosessori on todella monimutkainen vaikkakin paperilla todella yksinkertainen komponentti. Jos olet hankkimassa itsellesi tietokonetta — oli se valmiiksi kasattu tai ei — kannattaa valita osat sen perusteella mihin on sillä hetkellä varaa. Olen nuorempana ollut jopa hieman kateellinen kavereille, joilla oli mahdollisuus käyttää tehokkaita tietokoneita ja minä pelasin Gigantista ostetulla Packard Bellillä (jossa oli Intel i5 ja joku _ATI_ Radeon). Toisaalta, sen avulla pystyin pelata erilaisia pelejä kavereideni kanssa. Yritän tässä sanoa, että joku tietokone on parempi kuin se, että ei ole tietokonetta. On helppo jäädä speksien vertailun limboon, mutta käyttäessäsi tietokonetta, et todennäköisesti enää mieti gigahertsejä tai muuta sellaista.