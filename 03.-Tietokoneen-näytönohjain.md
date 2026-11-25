# Eli miten näytönohjain toimii?

**Tämä sivu on hieman kesken!**

Tämä sivu on jatkoa tietokoneen prosessoria ja muistia käsitteleville materiaaleille. Pyrin selventämään miten näytönohjain toimii, miten se eroaa prosessorista, kuinka näytönohjain piirtää kuvia ruudulle ja vähän myös sitä, miksi tekoälyä ajetaan nimenomaan näytönohjaimilla. Tässä tullaan sivuamaan sellaista matematiikkaa, jota ei opeteta peruskoulussa joten ei kannatta pelästyä tai ajatella, että se pitäisi osata, jotta voi ymmärtää tietokoneen toimintaa.

## 1. Mihin näytönohjain kuuluu tietokoneessa?

Olet todennäköisesti nähnyt tietokoneen esitettynä **Von Neumann -mallilla**: on prosessori (CPU), muisti (RAM) sekä syöttö- ja tulostuslaitteet. Malli on hyvä, mutta näytönohjain jää siinä helposti näkymättömiin. Teknisesti näytönohjain on "vain" tulostuslaite, joka on kytketty emolevyyn **PCIe-väylällä**.

Todellisuudessa näytönohjain on **tietokone tietokoneen sisällä**. Siinä on:

| Osa | Mitä se tekee | Vastine "isossa" tietokoneessa |
|---|---|---|
| **GPU** (grafiikkaprosessori) | Tekee laskennan | CPU |
| **VRAM** (näyttömuisti) | Säilyttää tekstuurit, mallit ja valmiit kuvat | RAM |
| **Virransyöttö** | Muuntaa virtalähteen sähkön GPU:lle sopivaksi | Emolevyn virransyöttö |
| **Jäähdytys** | Jäähdytysrivat, heat pipet ja tuulettimet | Prosessorin jäähdytin |
| **Näyttöliitännät** | HDMI, DisplayPort | – |
| **Oma ohjelmisto** | Ajuri ja firmware | Käyttöjärjestelmä ja BIOS |

```mermaid
flowchart LR
    CPU[CPU] <--> RAM[RAM]
    CPU <-->|PCIe-väylä| GPU
    subgraph Näytönohjain
        GPU[GPU] <--> VRAM[VRAM]
    end
    GPU --> Näyttö[Näyttö]
```

### Integroitu vai erillinen?

- **Integroitu näytönohjain (iGPU)** on samalla sirulla prosessorin kanssa. Se on käytössä useimmissa toimistokoneissa ja kannettavissa. Sillä **ei ole omaa muistia**, joten se lainaa sitä tavallisesta RAM-muistista.
- **Erillinen näytönohjain (dGPU)** on oma piirinsä, ja sillä on oma muisti. Pöytäkoneessa se on erillinen kortti, pelikannettavassa juotettu emolevyyn.

> 🧠 **Yhteys muistiin:** Jos koneessa on 8 Gt RAM-muistia ja integroitu näytönohjain, kaikki 8 Gt ei ole ohjelmien käytössä, koska näytönohjain varaa osan itselleen. Siksi integroidun grafiikan koneessa RAM loppuu nopeammin. Tämän näet Tehtävienhallinnasta (Suorituskyky → GPU), jossa näytönohjaimen oma muisti ja jaettu muisti näkyvät erikseen.

---

## 2. CPU vs. GPU: muutama huippukokki vai tuhat keittiöapulaista

Tämä on sivun tärkein asia. Aikaisemmin käytettiin erilaista vertauskuvaa, mutta se ei oikein skaalautunut näytönohjaimiin mielekkäästi.

**Prosessori** on kuin **muutaman huippukokin keittiö**. Kokkeja on vähän (tyypillisessä kotikoneessa 6–24 ydintä), mutta jokainen osaa mitä tahansa. He tekevät monimutkaisia, peräkkäisiä työvaiheita, tekevät päätöksiä ("jos kastike on liian suolaista, niin…") ja vaihtavat tehtävää nopeasti.

**Näytönohjain** on kuin **tuhansien keittiöapulaisten tehdas**. Jokainen apulainen on yksinkertainen ja hitaampi kuin huippukokki, mutta heitä on valtavasti: tehokkaassa pelinäytönohjaimessa on yli 10 000 laskentayksikköä. Kun tehtävänä on kuoria 100 000 perunaa, tehdas voittaa keittiön murskaavasti.

|   | CPU | GPU |
|---|---|---|
| Ytimien määrä | Muutamia tai kymmeniä | Tuhansia |
| Yhden ytimen kyvyt | Monipuolinen ja nopea | Yksinkertainen |
| Hyvä tehtävissä, joissa | Vaiheet riippuvat toisistaan ja tehdään paljon päätöksiä | Sama laskutoimitus toistetaan valtavalle määrälle dataa |
| Esimerkkejä | Käyttöjärjestelmä, selain, pelin logiikka, Excel | Kuvan piirtäminen, videon käsittely, tekoäly |

GPU:n idea on **sama käsky monelle datalle**: yksi käsky ("laske tämän pikselin väri") annetaan kerralla isolle joukolle laskentayksiköitä, ja jokainen tekee sen omalle palalleen.

> ⚠️ **Huom. "CUDA-ytimet":** Valmistajat mainostavat esim. "16 384 CUDA-ydintä". Ne eivät ole samanlaisia ytimiä kuin prosessorissa, vaan pieniä laskuyksiköitä, jotka toimivat ryhmissä. Ytimiä ei siis voi verrata CPU:n ytimiin suoraan.

### Miksi GPU ei sitten korvaa prosessoria?

Koska suurin osa ohjelmista **ei ole perunankuorintaa**. Kun avaat Wordin, tallennat tiedoston tai selain lataa sivun, tehtävät ovat peräkkäisiä: seuraava vaihe tarvitsee edellisen tuloksen. Tuhannesta apulaisesta ei ole hyötyä, jos vain yksi voi kerrallaan tehdä jotain. Siksi tarvitaan molempia.

---

## 3. Miksi kuvan piirtäminen sopii GPU:lle niin hyvin?

Lasketaan, kuinka paljon työtä yksi näyttö teettää.

- Full HD -näytössä on 1920 × 1080 = **2 073 600 pikseliä**.
- Jos peli pyörii 60 kuvaa sekunnissa (60 fps), sekunnissa lasketaan **124 416 000 pikselin** väri.
- 4K-näytöllä 144 fps:llä luku on jo noin **1,2 miljardia pikseliä sekunnissa**.
Kaksi asiaa tekee tästä täydellisen tehtävän GPU:lle:

1. **Jokaisen pikselin väri lasketaan samalla kaavalla.** Kaavaan tulevat esimerkiksi pinnan väri, valon suunta ja varjo.
2. **Pikselit eivät tarvitse toistensa tuloksia.** Vasemman yläkulman pikseli voidaan laskea yhtä aikaa oikean alakulman kanssa.
Tämä on juuri sitä perunankuorintaa: miljoonia samanlaisia, toisistaan riippumattomia tehtäviä.

---

## 4. Miten peli piirtää yhden kuvan?
 
Pelin jokainen kuva (frame) syntyy liukuhihnalla, jota kutsutaan **renderöintiputkeksi**. Yksinkertaistettuna se menee näin:
 
```mermaid
flowchart TD
    A["1. CPU: pelin logiikka<br/>Missä pelaaja ja viholliset ovat?"] --> B["2. CPU → GPU: piirtokäskyt<br/>Piirrä nämä mallit näihin paikkoihin"]
    B --> C["3. GPU: kärkipisteet<br/>3D-mallien kolmiot käännetään kameran näkökulmaan"]
    C --> D["4. GPU: rasterointi<br/>Mitkä pikselit kukin kolmio peittää?"]
    D --> E["5. GPU: pikselien värit<br/>Tekstuuri, valo, varjo"]
    E --> F["6. Valmis kuva VRAMissa → näytölle"]
```

**1. Prosessori päättää, mitä tapahtuu.** CPU laskee pelin logiikan: pelaajan liikkeen, osumat, tekoälyvastustajat ja fysiikan. Sitten se lähettää näytönohjaimelle listan piirtokäskyjä (*draw call*): "piirrä tämä hahmo tähän kohtaan, tämä talo tuohon".

**2. 3D-mallit koostuvat kolmioista.** Jokainen pelihahmo, puu ja seinä on tehty tuhansista pienistä kolmioista. Kolmion kulmia kutsutaan **kärkipisteiksi** (*vertex*), ja jokaisella on koordinaatit (x, y, z).

**3. GPU kääntää kolmiot kameran näkökulmaan.** Jokaisen kärkipisteen paikka lasketaan uudelleen sen mukaan, mihin kamera katsoo. Tämä on **vektori- ja matriisilaskentaa**, ja kärkipisteitä on miljoonia, joten taas kyse on samasta laskusta valtavalle joukolle dataa.

**4. Rasterointi: kolmioista pikseleiksi.** GPU selvittää, mitkä näytön pikselit kukin kolmio peittää. 3D-maailma muuttuu tässä 2D-ruudukoksi.

**5. Jokaiselle pikselille lasketaan väri.** Tähän käytetään **varjostimia** (*shader*). Ne ovat pieniä ohjelmia, jotka pelin tekijät ovat kirjoittaneet ja jotka ajetaan GPU:lla jokaiselle pikselille erikseen. Varjostin hakee pinnan kuvion eli **tekstuurin** VRAMista ja laskee, miten valo osuu siihen.

**6. Valmis kuva näytölle.** Valmis kuva kirjoitetaan VRAMiin (*framebuffer*), ja sieltä se lähetetään näyttökaapelia pitkin näytölle. Sen jälkeen aloitetaan alusta seuraavasta kuvasta.

![Kuution liike ja sen matriisi](https://github.com/esalho/CompSciNewbie/blob/288f3f552d723b1b974c12a2f2f4778933c37279/img/matriisi_kuutio.gif)

Matriisin kolme ensimmäistä saraketta kertovat, mihin kappaleen omat akselit osoittavat, ja neljäs sarake kertoo sen sijainnin.

### Aikaa on vähän

| Kuvataajuus | Aikaa yhdelle kuvalle |
|---|---|
| 30 fps | 33,3 ms |
| 60 fps | 16,7 ms |
| 144 fps | 6,9 ms |

Koko putki, CPU:n osuus mukaan lukien, pitää siis ehtiä 60 fps:llä alle 17 millisekunnissa, kerta toisensa jälkeen. Jos jokin kuva kestää selvästi muita pidempään, peli **nykii**, vaikka fps-mittari näyttäisi keskimäärin hyvää lukua.

### Uudemmat tekniikat lyhyesti

- **Säteenseuranta (ray tracing):** Valon kulkua simuloidaan seuraamalla "säteitä" pikseleistä maailmaan. Lopputulos on hyvin realistinen heijastuksineen ja varjoineen, mutta raskas laskea, joten uusissa GPU:issa on sitä varten omia yksiköitä.
- **Skaalaus (DLSS, FSR, XeSS):** Peli renderöidään pienemmällä resoluutiolla, ja tekoäly tai muu algoritmi skaalaa kuvan suuremmaksi. Kuvia saadaan enemmän sekunnissa, ja laatu pysyy lähes samana.

---

## 5. Näyttömuisti eli VRAM
 
> 🧠 **Yhteys muistiin:** Muisti-sivulla opimme, että prosessori tarvitsee datan nopeasti muistista, ja jos RAM loppuu, kone hidastuu. Näytönohjaimella on täsmälleen sama tilanne, ja siksi sillä on oma muisti.

### Miksi näytönohjaimella on oma muisti?

Tuhannet laskentayksiköt tarvitsevat dataa **koko ajan ja valtavasti**. Tavallinen RAM ei pysy perässä, ja PCIe-väylä prosessorin ja näytönohjaimen välillä on vielä hitaampi. Siksi kaikki tarvittava ladataan etukäteen VRAMiin, ja GPU käyttää sitä sieltä.

Suuruusluokat (kaistanleveys = kuinka paljon dataa sekunnissa ehditään siirtää):

| Mistä mihin | Kaistanleveys noin |
|---|---|
| PCIe 4.0 x16 -väylä (CPU ↔ GPU) | 32 Gt/s |
| Tavallinen DDR5-RAM (CPU ↔ RAM) | 60–100 Gt/s |
| Tehokkaan pelinäytönohjaimen VRAM (GPU ↔ VRAM) | 500–1 800 Gt/s |

VRAM on siis **monta kertaa nopeampaa** kuin tavallinen RAM. Hinta on se, että se on kalliimpaa, kuumenee enemmän ja on juotettu kiinni kortille, joten sitä ei voi lisätä jälkikäteen.

### Mitä VRAMissa on?

- **Tekstuurit:** pintojen kuviot ja värit. Ne vievät yleensä eniten tilaa.
- **3D-mallit:** kolmioiden kärkipisteet.
- **Valmiit ja keskeneräiset kuvat** (framebufferit).
- **Tekoälyssä** mallin parametrit.

### Kun VRAM loppuu

Jos pelin asetuksiin valitaan liian tarkat tekstuurit, ne eivät mahdu VRAMiin. Silloin osa datasta joudutaan pitämään tavallisessa RAMissa ja hakemaan hitaan PCIe-väylän kautta. Seurauksena on **nykimistä, tekstuurien myöhästelyä ja takkuilevaa pelikokemusta**, vaikka GPU itse olisi tehokas.

> 🧠 **Yhteys muistiin:** Ilmiö on sama kuin silloin, kun RAM loppuu ja Windows alkaa käyttää levyä (sivutustiedosto) muistin jatkeena. Nopeasta muistista joudutaan siirtymään hitaampaan, ja kaikki hidastuu.

---