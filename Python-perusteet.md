# 🐍 Python cheat sheet – Ohjelmoinnin perusteet

**Tämä on vielä vähän kesken...**

Tämä sivu on tiivis muistilista ohjelmoinnin perusteita suorittavalle opiskelijalle johon on tehty lisäyksiä yleisiin virheisiin liittyen sekä kerrottu miten Pythonin syntaksi eroaa Javasta. Tässä oletetaan siis, että opiskelija jatkaisi ohjelmointia Javalla opetellen sen avulla olio-ohjelmointia. Java on valittu esimerkiksi täysin mielivaltaisesti, eikä sitä ole pakko opetella jos ei ole tarve.

Merkki | Tarkoitus
-- | --
☕ Java-silta | Miten sama asia tehdään Javassa. Hyödyllistä, jos jatkat olio-ohjelmointiin Javalla.
⚠️ Sudenkuoppa | Yleinen virhe, johon moni aloittelija kompastuu.
✅ Hyvä tapa | Käytäntö, joka tekee koodista luettavampaa ja turvallisempaa.
🥸 Extra | Valikoituja selvennyksiä, hyvä tietää jne.

## 1. Ohjelman perusrakenne

```python
# Tämä on kommentti. Python ei suorita sitä.
print("Hei maailma!")
```

Python suorittaa koodin **ylhäältä alas, rivi kerrallaan**. Lohkot (esim. ehtolauseen sisältö) merkitään **sisennyksellä**, ei sulkeilla.

```python
if ika >= 18:
    print("Täysi-ikäinen")   # sisennetty = kuuluu if-lohkoon
print("Tämä tulostuu aina")  # ei sisennystä = lohkon ulkopuolella
```

⚠️ **Sudenkuoppa:** Sisennys on Pythonissa _osa kielioppia_. Käytä aina **4 välilyöntiä** (VS Code tekee tämän Tab-näppäimellä automaattisesti). Sekalaiset sisennykset aiheuttavat `IndentationError`-virheen.

☕ **Java-silta:** Javassa lohkot merkitään aaltosulkeilla `{ }` ja lauseet päätetään puolipisteellä `;`. Sisennys on Javassa "vain" luettavuutta varten – mutta tee se silti yhtä huolellisesti.

```java
// Java: koko ohjelma on aina luokan sisällä
public class Main {
    public static void main(String[] args) {
        System.out.println("Hei maailma!");
    }
}
```

---

## 2. Muuttujat ja tietotyypit

```python
nimi = "Aino"        # str   – merkkijono
ika = 17             # int   – kokonaisluku
pituus = 1.68        # float – liukuluku (desimaaliluku)
opiskelija = True    # bool  – totuusarvo (True / False)
tyhja = None         # None  – "ei arvoa"
```

Tyypin voi tarkistaa: `type(ika)` → `<class 'int'>`

**Tyyppimuunnokset:**

```python
int("42")       # 42
float("3.5")    # 3.5
str(42)         # "42"
int(3.99)       # 3  (katkaisee, ei pyöristä!)
round(3.5)      # 4
```

⚠️ **Sudenkuoppa:** `round()` pyöristää tasan puolivälissä olevat luvut _lähimpään parilliseen_: `round(2.5)` → `2`, `round(3.5)` → `4`.

☕ **Java-silta: staattinen tyypitys.** Pythonissa muuttujan tyyppi päätellään arvosta, ja saman muuttujan arvon tyyppi voi vaihtua. Javassa tyyppi **kirjoitetaan näkyviin** eikä se voi muuttua:

```java
String nimi = "Aino";
int ika = 17;
double pituus = 1.68;
boolean opiskelija = true;   // huom. pieni alkukirjain
String tyhja = null;         // Pythonin None ≈ Javan null
```

✅ **Hyvä tapa:** Älä vaihda muuttujan tyyppiä kesken ohjelman (esim. `luku = "5"` ja myöhemmin `luku = 5`). Python sallii sen, mutta se tekee koodista sekavaa – ja Java ei salli sitä lainkaan.

🥸 Python sallii ääkköset muuttujien nimissä, mutta en suosittele käyttämään niitä. Voidaan olettaa, että suuremmissa ohjelmistotaloissa on kansainvälistä toimintaa jolloin on hyvä pitäytyä sellaisissa muuttujien nimissä, jonka kuka tahansa voi millä tahansa laitteella tarvittaessa kirjoittaa.

🥸 Python myös sallii mielivaltaisen pituisia muuttujan nimiä, mutta taas suosittelen pitäytymään **mahdollisimman lyhyissä ja kuvaavissa** nimissä. Rajoittava tekijä lienee tietokoneen muisti ja voisin kuvitella, että Visual Studio Code ja kumppanit valittavat jos muuttujan nimi on liian pitkä. Eli ei kannata lähteä testaamaan rajoja, sillä ne ovat ihmiselle vaikeasti saavutettavissa ja haaskaisit vain omaa aikaasi. Sovittu pituusraja on ilmeisesti 79 merkkiä ja esimerkiksi C:n standardi takaa, että vain 63 ensimmäistä merkkiä huomioidaan. Eli nämä kannattaa aina tarkistaa kun opettelee uutta ohjelmointikieltä.

### Tyyppimerkinnät (type hints)

#### Pythonin tyypit ilman merkintöjä

Pythonissa jokaisella **arvolla** on tyyppi, mutta **muuttujalla** ei ole. Muuttuja on nimilappu, jonka voi siirtää minkä tahansa tyyppiseen arvoon:

```python
x = 5          # x viittaa int-arvoon
x = "kissa"    # nyt x viittaa str-arvoon – Python sallii tämän
```

Tätä kutsutaan **dynaamiseksi tyypitykseksi**: tyypit tarkistetaan vasta ohjelman ajon aikana, kun arvoja oikeasti käytetään.

```python
"5" + 5        # 💥 TypeError – virhe huomataan vasta tällä rivillä ajon aikana
```

#### Tyyppimerkinnät

Tyyppimerkinnällä kerrot, minkä tyyppinen arvon on *tarkoitus* olla:

```python
ika: int = 17
nimi: str = "Aino"
pituus: float = 1.68

#Tämä on käytännöllinen
def keskiarvo(luvut: list[int]) -> float:
    return sum(luvut) / len(luvut)
```

- `muuttuja: tyyppi` – muuttujan tyyppi
- `parametri: tyyppi` – parametrin tyyppi
- `-> tyyppi` – funktion paluuarvon tyyppi (`-> None`, jos funktio ei palauta mitään)

#### ⚠️ Tärkein asia: Python EI tarkista merkintöjä

```python
ika: int = "kissa"     # ohjelma toimii ilman virhettä!

def tuplaa(x: int) -> int:
    return x * 2

tuplaa("ab")           # palauttaa "abab" – ei virhettä
```

Python ohittaa merkinnät ajon aikana. Ne ovat pelkkää dokumentaatiota, **ellet käytä tarkistustyökalua**.

#### Kuka merkintöjä sitten lukee?

**1. Ihminen.** `def hae(id: int) -> str | None:` kertoo heti, mitä funktiolle annetaan ja mitä se palauttaa.

**2. VS Code.** Kun editori tietää, että `nimi` on `str`, se ehdottaa merkkijonon metodeja (`.upper()`, `.strip()`…). Saat myös varoituksia, jos laitat VS Coden asetuksista Pylancen tyyppitarkistuksen päälle:
`Settings → Python › Analysis: Type Checking Mode → basic`.
Tämän jälkeen virheelliset tyypit alleviivataan punaisella, kuten Javassa.

**3. Tarkistustyökalu**, esim. `mypy`, tarkistaa koko ohjelman ajamatta sitä:

```
pip install mypy
mypy ohjelma.py
```
```
ohjelma.py:1: error: Incompatible types in assignment
              (expression has type "str", variable has type "int")
```

#### Yleisimmät merkinnät

```python
luvut: list[int] = [1, 2, 3]
puhelin: dict[str, str] = {"Aino": "040123"}
piste: tuple[int, int] = (3, 5)
tunnisteet: set[str] = {"a", "b"}

def etsi(nimi: str) -> str | None:   # palauttaa merkkijonon TAI None
    ...

def tulosta(viesti: str) -> None:    # ei paluuarvoa
    print(viesti)
```

(`list[int]` vaatii Python 3.9:n ja `str | None` Python 3.10:n tai uudemman.)

#### Mihin merkintöjä kannattaa laittaa?

✅ **Funktioiden parametreihin ja paluuarvoihin** – niistä on eniten hyötyä.

✅ **Tyhjiin kokoelmiin**, koska niiden tyyppiä ei voi päätellä: `nimet: list[str] = []`

➖ **Tavallisiin muuttujiin yleensä ei tarvitse.** Rivillä `ika = 17` työkalut päättelevät tyypin itse, joten `ika: int = 17` on toistoa.

#### Tyyppimerkintä ei korvaa syötteen tarkistusta

```python
def aseta_ika(ika: int) -> None:
    ...

aseta_ika(input("Ikä: "))   # input palauttaa str:n – Python ei estä tätä!
```

Merkintä ei muunna eikä tarkista mitään ajon aikana. Käyttäjän syöte pitää edelleen muuntaa (`int(...)`) ja tarkistaa itse (ks. *Syötteen käsittely turvallisesti*). Jos tyyppi on pakko tarkistaa ajon aikana, siihen on `isinstance(ika, int)`.

#### ☕ Java-silta

| | Python + tyyppimerkinnät | Java |
|---|---|---|
| Merkintä | `ika: int = 17` | `int ika = 17;` |
| Pakollinen? | ei | kyllä |
| Kuka tarkistaa? | editori / mypy, jos käytät | kääntäjä, aina |
| Väärä tyyppi | ohjelma käynnistyy silti | ohjelma ei käänny |
| Muuttujan tyypin vaihto | mahdollinen | mahdoton |

Funktio näyttää lähes samalta:

```python
def keskiarvo(luvut: list[int]) -> float:
```
```java
public static double keskiarvo(ArrayList<Integer> luvut) {
```

Tyyppimerkintöjen käyttö jo Pythonissa on hyvää harjoitusta Javaa varten: joudut miettimään, mitä funktio ottaa vastaan ja mitä se palauttaa.

### ☕🥸 Javan tietotyypit: primitiivit ja oliot

Seuraava osio on puhtaasti syventävä ja tarkoitettu heille, jotka ovat kiinnostuneita oppimaan olio-ohjelmointia Javalla. Osion lukeminen ei ole siis välttämätöntä, mutta väittäisin, että on hyvä ymmärtää, että tietotyypeillä voi olla suuriakin eroja siinä miten ne ovat muistissa, miten niitä voidaan käsitellä sekä mitä erilaisia metodeja niihin voidaan kohdistaa.

Javassa tyyppejä on kahta lajia:

| | Primitiivityypit | Viittaustyypit (luokat) |
|---|---|---|
| Esimerkkejä | `int`, `double`, `boolean`, `char` | `String`, `Integer`, `ArrayList`, omat luokat |
| Kirjoitusasu | pieni alkukirjain | Iso alkukirjain |
| Muuttujassa on | itse arvo | **viittaus** olioon (osoite muistissa) |
| Voiko olla `null`? | ei | voi |
| Onko metodeja? | ei | on: `nimi.length()`, `lista.size()` |
| Vertailu | `==` | `.equals()` |

#### Primitiivityypit ja niiden kääreluokat

Primitiivityyppejä on kahdeksan, ja jokaisella on vastaava **kääreluokka** (wrapper class):

| Primitiivi | Kääreluokka | Mihin |
|---|---|---|
| `int` | `Integer` | kokonaisluvut (yleisin) |
| `long` | `Long` | isot kokonaisluvut |
| `double` | `Double` | desimaaliluvut (yleisin) |
| `float` | `Float` | desimaaliluvut, pienempi tarkkuus |
| `boolean` | `Boolean` | `true` / `false` |
| `char` | `Character` | yksi merkki: `'a'` (heittomerkit!) |
| `byte`, `short` | `Byte`, `Short` | pienet kokonaisluvut |

`String` ei ole primitiivi, vaikka sitä käytetään yhtä usein. Se on luokka. Javassa "kaikki ovat luokkia" ja esimerkiksi `String` extendaa `Object`-luokkaa. Tämä selkenee jos päätät opiskella enemmänkin ohjelmointia Javan kanssa. Tämä kuitenkin kertoo mitä metodeja `String`-luokkaan voi kohdistaa.

```java
public final class String
extends Object
implements Serializable, Comparable<String>, CharSequence, Constable, ConstantDesc
```

#### Miten ne ovat muistissa?

```java
int ika = 17;
String nimi = "Aino";
```

```
 Muuttujat (pino)              Oliot (keko)
┌─────────────────┐
│ ika  │   17     │            ┌──────────────┐
├─────────────────┤            │ String-olio  │
│ nimi │  ●───────┼──────────► │   "Aino"     │
└─────────────────┘            └──────────────┘
```

- **Primitiivimuuttujassa** on suoraan arvo `17`.
- **Viittausmuuttujassa** on vain "osoite", joka osoittaa muualla muistissa olevaan olioon.

Metodien paikalliset muuttujat ovat **pinossa** (stack), ja ne häviävät, kun metodi päättyy. Oliot ovat **keossa** (heap). Java poistaa ne automaattisesti (*roskienkeruu*, garbage collection), kun mikään viittaus ei enää osoita niihin.

#### Miten tämä näkyy koodia kirjoittaessa?

**1. Vertailu: `==` vertaa sitä, mitä muuttujassa on**

```java
int a = 5, b = 5;
a == b;                   // true – verrataan arvoja

String s1 = new String("kissa");
String s2 = new String("kissa");
s1 == s2;                 // false – kaksi ERI oliota, eri osoitteet
s1.equals(s2);            // true  – verrataan sisältöä ✅
```

**2. `null` ja NullPointerException**

Viittausmuuttuja voi olla tyhjä (`null`), primitiivi ei voi.

```java
String nimi = null;
nimi.length();            // 💥 NullPointerException – ei oliota, jolta kysyä

int luku = null;          // ❌ ei käänny
```

**3. Listoihin ja sanakirjoihin käyvät vain oliot**

```java
ArrayList<int> luvut;      // ❌ ei käänny
ArrayList<Integer> luvut;  // ✅ käytetään kääreluokkaa
```

Java muuntaa `int` ↔ `Integer` automaattisesti (*autoboxing* / *unboxing*), joten käytännössä voit kirjoittaa `luvut.add(5)` ja `int x = luvut.get(0)`.

⚠️ **Sudenkuoppa:** `Integer`-olioita ei pidä verrata `==`-operaattorilla:

```java
Integer x = 127, y = 127;
x == y;                    // true  (Java käyttää välillä -128…127 samoja olioita)
Integer p = 1000, q = 1000;
p == q;                    // false (eri oliot!)
p.equals(q);               // true ✅
```

⚠️ **Sudenkuoppa:** Jos `Integer` on `null` ja se muunnetaan `int`-tyypiksi, ohjelma kaatuu:

```java
HashMap<String, Integer> ika = new HashMap<>();
int x = ika.get("Matti");  // 💥 get palauttaa null → NullPointerException
int y = ika.getOrDefault("Matti", 0);  // ✅
```

**4. Metodille välitetään aina kopio muuttujan sisällöstä**

- Primitiivistä kopioituu **arvo**, joten metodi ei voi muuttaa kutsujan muuttujaa.
- Oliosta kopioituu **viittaus**, joten metodi voi muuttaa *samaa oliota* (vrt. cheat sheetin § 10 viittauksista).

```java
static void kasvata(int luku) { luku++; }
static void lisaa(ArrayList<Integer> lista) { lista.add(0); }

int n = 5;
kasvata(n);        // n on edelleen 5

ArrayList<Integer> l = new ArrayList<>();
lisaa(l);          // l sisältää nyt arvon 0
```

**5. Milloin käytetään?**

✅ Käytä **primitiivejä** (`int`, `double`, `boolean`) aina, kun voit. Ne ovat nopeampia, vievät vähemmän muistia, eivätkä voi olla `null`.
Käytä **kääreluokkia** (`Integer`, `Double`) vain silloin, kun on pakko: kokoelmissa kuten `ArrayList<Integer>` ja `HashMap<String, Integer>`, tai kun arvon täytyy voida olla "ei arvoa" (`null`).

### 🐍 Miten Python toteuttaa tietotyypit

Pythonissa primitiivejä ei ole: **kaikki on olioita**, myös `5` ja `True`. Siksi Pythonissa voi kirjoittaa `(5).bit_length()` ja laittaa minkä tahansa arvon listaan. Javan jako primitiiveihin ja olioihin on tehty tehokkuuden vuoksi.

---

## 3. Syöte ja tulostus

```python
nimi = input("Mikä on nimesi? ")
ika = int(input("Kuinka vanha olet? "))   # input palauttaa AINA merkkijonon

print("Hei", nimi)                 # Hei Aino   (pilkku lisää välilyönnin)
print("Hei " + nimi)               # Hei Aino   (+ yhdistää merkkijonot)
print(f"Hei {nimi}, olet {ika}")   # f-merkkijono – suositeltavin tapa
```

**f-merkkijonon muotoilu:**

```python
hinta = 4.5
print(f"Hinta: {hinta:.2f} €")   # Hinta: 4.50 €
print(f"{'Nimi':<10}|")           # tasaus vasemmalle 10 merkin levyiseen tilaan
```

**Tulostus ilman rivinvaihtoa:**

```python
print("Odota", end="")
print("...")        # Odota...
```

⚠️ **Sudenkuoppa:** `input()` palauttaa aina merkkijonon. `"5" + "5"` on `"55"`, ei `10`. Muunna luvuksi: `int(input())`.

⚠️ **Sudenkuoppa:** `print("Ikä: " + ika)` kaatuu, jos `ika` on luku (`TypeError`). Käytä f-merkkijonoa tai `str(ika)`.

☕ **Java-silta:**

```java
import java.util.Scanner;
 
Scanner lukija = new Scanner(System.in);
System.out.print("Mikä on nimesi? ");
String nimi = lukija.nextLine();
int ika = Integer.parseInt(lukija.nextLine());
 
System.out.println("Hei " + nimi);           // println = rivinvaihto lopussa
System.out.print("Ei rivinvaihtoa");         // print = ei rivinvaihtoa
System.out.printf("Hinta: %.2f €%n", 4.5);   // vastaa f-merkkijonon muotoilua
```

### 🥸 Syötteen käsittely turvallisesti

Harjoitustehtävissä voit olettaa, että käyttäjä antaa ohjelmallesi ainoastaan oikeaa dataa. Tämän osion asiat ovat syventäviä, mutta kuten arvata saattaa, on hyvä tietää miten syötettä käsitellään turvallisesti (tai että aiheeseen liittyy muutamia termejä). Jos teet omia ohjelmakokeiluja, suosittelen pohtimaan erilaisia virhetilanteita ja pyrkiä siihen, ettei ohjelma kaadu kohdatessaan virheitä vaan osaa käsitellä ne. Käyttäjältä saatu syöte on mielestäni helpoin tapa aloittaa tämänkaltainen ajattelu.

**Kultainen sääntö:** älä koskaan luota käyttäjän syötteeseen. Käyttäjä voi kirjoittaa vahingossa tai tahallaan mitä tahansa: tyhjää, välilyöntejä, kirjaimia luvun paikalle, tuhat merkkiä tai erikoismerkkejä.

Syötteen käsittelyssä on neljä vaihetta:

| Vaihe | Kysymys | Esimerkki |
|---|---|---|
| 1. Normalisointi | Miten saan syötteen yhtenäiseen muotoon? | `"  KYLLÄ "` → `"kyllä"` |
| 2. Validointi | Kelpaako syöte? | Onko ikä luku väliltä 0–120? |
| 3. Siivous | Pitääkö jotain poistaa tai rajata? | Rivinvaihdot pois, pituus max 50 |
| 4. Turvallinen käyttö | Miten syöte käytetään turvallisesti? | Ei `eval()`, SQL-parametrit |

#### 1. Normalisointi – helpottaa vertailua

```python
vastaus = input("Jatketaanko? ")

vastaus = vastaus.strip()       # poistaa välilyönnit ja rivinvaihdot alusta ja lopusta
vastaus = vastaus.casefold()    # pienet kirjaimet (kuten lower(), mutta kattavampi)

if vastaus in ("k", "kyllä", "joo"):
    print("Jatketaan!")
```

Ilman normalisointia `"Kyllä"`, `"KYLLÄ"` ja `"kyllä "` olisivat kaikki eri merkkijonoja kuin `"kyllä"`.

Ylimääräiset välilyönnit keskeltä saa pois yhdistämällä `split()` ja `join()`:

```python
def normalisoi(teksti: str) -> str:
    # split() ilman parametria pilkkoo minkä tahansa tyhjän tilan kohdalta
    # (välilyönnit, tabit, rivinvaihdot) ja jättää tyhjät pois.
    return " ".join(teksti.split()).casefold()

normalisoi("  Aino   KOSKINEN \t")   # "aino koskinen"
```

✅ **Hyvä tapa:** Normalisoi syöte **heti** sen lukemisen jälkeen, ennen kuin vertaat tai tallennat sitä.

#### 2. Validointi – hyväksy vain se, minkä tiedät hyväksi

Paras tapa on **sallittujen lista** (allowlist): määrittele, millainen syöte kelpaa, ja hylkää kaikki muu. Yritys luetella kaikki "vaaralliset" merkit epäonnistuu lähes aina, koska jokin unohtuu.

**Luvut: `try`/`except` + arvoalueen tarkistus**

```python
def lue_kokonaisluku(kysymys: str, pienin: int, suurin: int) -> int:
    while True:
        syote = input(kysymys)
        try:
            luku = int(syote)           # int() sietää välilyönnit: int(" 42 ") == 42
        except ValueError:
            print("Syötä kokonaisluku.")
            continue
        if pienin <= luku <= suurin:
            return luku
        print(f"Luvun pitää olla välillä {pienin}–{suurin}.")

ika = lue_kokonaisluku("Ikä: ", 0, 120)
```

⚠️ **Sudenkuoppa:** `isdigit()` ei ole luotettava tarkistus. `"-5".isdigit()` on `False`, vaikka `-5` on kelvollinen luku, ja `"²".isdigit()` on `True`, vaikka `int("²")` kaatuu. Käytä `try`/`except`-rakennetta.

⚠️ **Sudenkuoppa:** `float()` hyväksyy myös `"nan"`, `"inf"` ja `"1e308"`. Tarkista arvoalue aina.

**Teksti: pituus ja sallitut merkit**

```python
def kelpaa_kayttajanimeksi(nimi: str) -> bool:
    if not 3 <= len(nimi) <= 20:
        return False
    for merkki in nimi:
        if not (merkki.isalnum() or merkki == "_"):   # vain kirjaimet, numerot ja _
            return False
    return True
```

Saman voi tehdä säännöllisellä lausekkeella:

```python
import re

def kelpaa_kayttajanimeksi(nimi: str) -> bool:
    return re.fullmatch(r"[a-z0-9_]{3,20}", nimi) is not None
```

**Säännölliset lausekkeet** eli **regular expression** on hyvä opetella, vaikka sitä ei hyödyntäisi ohjelmoinnissa kovinkaan usein. Sitä käytetään esimerkiksi Linuxin komentorivillä ja se on hyvin tehokas työkalu, mutta vaatinee paljon opettelua. Kannattaa lukea: [Regular expression Wikipediassa](https://en.wikipedia.org/wiki/Regular_expression).

⚠️ **Sudenkuoppa:** Käytä `re.fullmatch`, älä `re.match`. `match` tarkistaa vain merkkijonon *alun*, joten `re.match(r"[a-z]+", "aino; rm -rf")` hyväksyisi syötteen.

**Valinnat: vertaa sallittuihin vaihtoehtoihin**

```python
SALLITUT_KOMENNOT = {"lisaa", "poista", "listaa", "lopeta"}

komento = input("Komento: ").strip().casefold()
if komento not in SALLITUT_KOMENNOT:
    print("Tuntematon komento.")
```

#### 3. Siivous – yksinkertainen sanitointi

Joskus syötettä ei haluta hylätä vaan siistiä tallennettavaksi. Esimerkiksi kun tallennat tietoja `;`-eroteltuun tiedostoon, rivinvaihto tai puolipiste syötteessä rikkoisi tiedoston rakenteen:

```python
def siivoa(teksti: str, max_pituus: int = 50) -> str:
    teksti = " ".join(teksti.split())     # rivinvaihdot ja tabit → välilyönti
    teksti = teksti.replace(";", "")      # erotinmerkki pois
    return teksti[:max_pituus]            # pituusraja

siivoa("Aino;\nKoskinen" + "x" * 100)     # "AinoKoskinen" + x-merkkejä, yhteensä 50 merkkiä
```

⚠️ **Huom:** Siivous muuttaa käyttäjän syötettä hänen huomaamattaan. Usein on parempi **hylätä** syöte ja pyytää uusi ("Nimi ei saa sisältää ;-merkkiä"). Silloin käyttäjä tietää, mitä tapahtui. Siivoa vain, jos muutos on harmiton ja odotettu.

#### 4. Turvallinen käyttö – syöte ei saa muuttua koodiksi

Injektiohyökkäykset (SQL-injektio, XSS) perustuvat siihen, että käyttäjän syöte päätyy osaksi koodia tai komentoa. Perussäännöt:

```python
# ❌ ÄLÄ KOSKAAN: eval suorittaa syötteen Python-koodina
luku = eval(input("Luku: "))     # käyttäjä voi kirjoittaa vaikka tiedostoja poistavaa koodia

# ✅ Muunna oikeaan tyyppiin
luku = int(input("Luku: "))
```

Kurkistus jatkoon (tietokannat):

```python
# ❌ Syöte suoraan SQL-lauseeseen → SQL-injektio
kursori.execute(f"SELECT * FROM kayttajat WHERE nimi = '{nimi}'")

# ✅ Parametri: tietokanta käsittelee syötteen aina pelkkänä datana
kursori.execute("SELECT * FROM kayttajat WHERE nimi = ?", (nimi,))
```

Web-sivulle tulostettaessa erikoismerkit muutetaan vaarattomiksi:

```python
import html
html.escape("<script>alert(1)</script>")   # '&lt;script&gt;alert(1)&lt;/script&gt;'
```

✅ **Muistisääntö:** *Normalisoi ja validoi heti kun syöte tulee sisään. Muunna turvalliseen muotoon vasta, kun se lähtee ulos* (tiedostoon, tietokantaan, web-sivulle). Oikea muunnos riippuu siitä, minne syöte on menossa.

☕ **Java-silta:**

```java
String vastaus = lukija.nextLine().strip().toLowerCase();  // strip() ≈ Pythonin strip()
vastaus.equalsIgnoreCase("kyllä");                         // vertailu kirjainkoosta välittämättä
nimi.matches("[a-z0-9_]{3,20}");                           // ≈ re.fullmatch (koko merkkijono)
```

JDBC:ssä SQL-parametrit tehdään `PreparedStatement`-luokalla, ja periaate on sama: syötettä ei koskaan liitetä SQL-lauseeseen merkkijonona.

---

## 4. Laskutoimitukset

| Operaattori | Merkitys | Esimerkki | Tulos |
|---|---|---|---|
| `+` `-` `*` | perusoperaatiot | `2 * 3` | `6` |
| `/` | jakolasku | `7 / 2` | `3.5` |
| `//` | kokonaislukujakolasku | `7 // 2` | `3` |
| `%` | jakojäännös | `7 % 2` | `1` |
| `**` | potenssi | `2 ** 3` | `8` |

```python
summa = 0
summa += 5    # sama kuin summa = summa + 5
summa -= 1
summa *= 2
```

**Jakojäännös on hyödyllinen:** `luku % 2 == 0` → luku on parillinen.

⚠️ **Sudenkuoppa:** Liukuluvut eivät ole tarkkoja: `0.1 + 0.2` on `0.30000000000000004`. Älä vertaa liukulukuja `==`-operaattorilla. Sama pätee Javassa. Asiasta on kerrottu enemmän luvussa 5: Ehtolauseet ja vertailu.

☕ **Java-silta – tärkeä ero jakolaskussa:**

```java
int a = 7 / 2;        // 3   ← kahden int-luvun jakolasku katkaisee AINA!
double b = 7 / 2;     // 3.0 ← ei auta, jakolasku tehtiin jo int-lukuina
double c = 7 / 2.0;   // 3.5 ← toinen luku desimaalina → oikea tulos
int d = (int) 3.99;   // 3   (tyyppimuunnos eli "cast")
```
⚠️ **Sudenkuoppa: `^` EI ole potenssi!**

```python
3 ** 2   # 9  ← potenssi
3 ^ 2    # 1  ← bittitason XOR, ei potenssi
```

Moni olettaa `^`-merkin tarkoittavan potenssia, koska Excelissä, laskimissa ja matematiikan merkinnöissä se tarkoittaa sitä. Pythonissa `^` on kuitenkin **XOR-operaattori**. Se vertaa lukujen bittejä yksi kerrallaan: tulokseen tulee 1 niissä kohdissa, joissa bitit ovat **erilaiset**.

```
3  = 0b11
2  = 0b10
     ----
XOR  0b01  = 1
```

Virhe on salakavala, koska ohjelma ei kaadu. Se vain antaa väärän tuloksen.

☕ **Java-silta:** Javassa `^` on myös XOR, ja potenssi lasketaan `Math.pow(3, 2)` (tulos on `double`-tyyppinen `9.0`).

> Halusin selventää vielä potenssilaskuasian, sillä ei olisi ensimmäinen kerta, kun joku käyttää tottumuksesta `^`-merkkiä ilmaisemaan potenssilaskua. Tämä on hyvä muistutus sille, että kannattaa aina lukea dokumentaatiota tai oppaita kun opettelee uutta ohjelmointikieltä. 

- Javassa ei ole `//`- eikä `**`-operaattoria. Potenssi: `Math.pow(2, 3)`.
- Javassa on `luku++` ja `luku--`. Pythonissa niitä ei ole – käytä `luku += 1`.
- Pythonin kokonaisluvut voivat olla mielivaltaisen suuria. Javan `int` "pyörähtää ympäri" noin 2,1 miljardin kohdalla (isommille luvuille `long`).

---

## 5. Ehtolauseet ja vertailu

```python
pisteet = int(input("Pisteet: "))
 
if pisteet >= 90:
    print("Erinomainen")
elif pisteet >= 50:
    print("Hyväksytty")
else:
    print("Hylätty")
```

**Vertailuoperaattorit:** `==` `!=` `<` `>` `<=` `>=`

⚠️ **Sudenkuoppa: liukulukujen vertailu `==`-operaattorilla**

```python
0.1 + 0.2 == 0.3       # False!
print(0.1 + 0.2)       # 0.30000000000000004
```

Tietokone tallentaa liukuluvut binäärimuodossa, eikä esim. lukua 0.1 voi esittää binäärinä tarkasti (samaan tapaan kuin 1/3 = 0.333… ei mene tasan desimaalilukuna). Laskuissa syntyy pieniä pyöristysvirheitä.

**Ratkaisu:** vertaa, ovatko luvut *riittävän lähellä* toisiaan:

```python
import math

math.isclose(0.1 + 0.2, 0.3)          # True ✅
math.isclose(x, 0.0, abs_tol=1e-9)    # nollaan verratessa tarvitaan abs_tol
```

✅ **Hyvä tapa:**
- Älä vertaa liukulukuja `==`- tai `!=`-operaattorilla. Vertailut `<` ja `>` ovat yleensä riittäviä.
- Käytä kokonaislukuja aina, kun se on mahdollista. **Rahasummat** kannattaa käsitellä sentteinä: `499` eikä `4.99`.
- Pyöristä vasta tulostaessa: `f"{summa:.2f}"`.

☕ **Java-silta:** Javan `double` toimii samoin: `0.1 + 0.2 == 0.3` on `false`. Vertailu tehdään erotuksella: `Math.abs(a - b) < 1e-9`.

<details>
<summary>💡 Miksi laskin laskee `0.1 + 0.2` oikein, mutta Python ei?</summary>

Tietokone ja laskin tallentavat luvut eri tavalla:

- **Tietokone** käyttää *binääriliukulukuja* (standardi **IEEE 754**). Ne ovat erittäin nopeita, koska prosessorissa on niitä varten oma laitteisto, mutta esim. lukua 0.1 ei voi esittää binäärinä tarkasti.
- **Laskin** laskee yleensä *kymmenjärjestelmässä* (**BCD**, binary-coded decimal). Lisäksi se laskee sisäisesti useammalla numerolla kuin näyttää ja pyöristää tuloksen näyttöön, jolloin pienet virheet jäävät piiloon.
- **Uudemmat laskimet** ja esim. Windowsin Laskin -sovellus voivat laskea **tarkasti murtoluvuilla** ja muuttaa tuloksen desimaaliluvuksi vasta lopuksi.

Kyse on siis ohjelmiston valinnasta: nopeus vai ihmisen odottama tarkkuus. Pythonissakin voi laskea "laskimen tavalla" `decimal`- ja `fractions`-moduuleilla, mutta ne ovat hitaampia kuin `float`.
</details>

<details>
<summary>📚 Termejä, joilla voit lukea lisää</summary>

| Suomeksi | Englanniksi | Mistä on kyse |
|---|---|---|
| liukuluku | floating-point number | Desimaaliluvun esitystapa tietokoneessa |
| pyöristysvirhe | rounding error | Pieni virhe, joka syntyy, kun lukua ei voi esittää tarkasti |
| kone-epsilon | machine epsilon | Pienin ero, jonka liukuluku pystyy erottamaan luvun 1 lähellä |
| BCD-koodaus | binary-coded decimal (BCD) | Jokainen kymmenjärjestelmän numero tallennetaan omiin bitteihinsä |
| desimaaliliukuluku | decimal floating point | Liukuluku kymmenjärjestelmässä (Pythonin `decimal`, Javan `BigDecimal`) |
| mielivaltaisen tarkkuuden aritmetiikka | arbitrary-precision arithmetic | Laskentaa, jonka tarkkuus kasvaa tarpeen mukaan |
| symbolinen laskenta | computer algebra system (CAS) | Laskin käsittelee lausekkeita kuten `√2` ja `1/3` tarkkoina |

Hyviä aloituspaikkoja:
- [The Floating-Point Guide](https://floating-point-gui.de/) – selkeä ja aloittelijaystävällinen
- [Python-dokumentaatio: Floating-Point Arithmetic: Issues and Limitations](https://docs.python.org/3/tutorial/floatingpoint.html)

</details>

**Loogiset operaattorit:**

```python
tyoikainen = ika >= 18 and ika < 65           # molempien oltava tosia
viikonloppu = paiva == "la" or paiva == "su"  # riittää, että toinen on tosi
vierailija = not kirjautunut                  # kääntää totuusarvon
tyoikainen = 18 <= ika < 65                   # Pythonissa vertailut voi ketjuttaa

if tyoikainen and not viikonloppu:
    print("Töihin!")
```

⚠️ **Sudenkuoppa:** `=` on sijoitus, `==` on vertailu.

⚠️ **Sudenkuoppa:** `if paiva == "la" or "su":` on **aina tosi**, koska `"su"` yksinään tulkitaan todeksi. Kirjoita vertailu kokonaan molemmille: `paiva == "la" or paiva == "su"` (tai `paiva in ("la", "su")`).

☕ **Java-silta:**

| Python | Java |
|---|---|
| `elif` | `else if` |
| `and` | `&&` |
| `or` | `\|\|` |
| `not` | `!` |
| `True` / `False` | `true` / `false` |
| `18 <= ika < 65` | `ika >= 18 && ika < 65` (ketjutus ei toimi) |

```java
if (pisteet >= 90) {
    System.out.println("Erinomainen");
} else if (pisteet >= 50) {
    System.out.println("Hyväksytty");
} else {
    System.out.println("Hylätty");
}
```

---

## 6. Silmukat

### while – toista niin kauan kuin ehto on tosi

```python
luku = 1
while luku <= 5:
    print(luku)
    luku += 1      # ⚠️ ilman tätä silmukka ei pääty koskaan
```

### while True + break – tyypillinen syötteen lukeminen

```python
while True:
    komento = input("Komento: ")
    if komento == "lopeta":
        break          # poistuu silmukasta
    if komento == "":
        continue       # hyppää seuraavaan kierrokseen
    print(f"Suoritetaan {komento}")
```

### for – käy läpi jokainen alkio

```python
for kirjain in "kissa":
    print(kirjain)

for nimi in ["Aino", "Eero", "Lumi"]:
    print(nimi)
```

### range – lukujono

```python
range(5)            # 0, 1, 2, 3, 4       (loppu EI kuulu mukaan)
range(1, 6)         # 1, 2, 3, 4, 5
range(0, 10, 2)     # 0, 2, 4, 6, 8
range(5, 0, -1)     # 5, 4, 3, 2, 1
```

```python
for i in range(1, 6):
    print(i)
```

**Indeksi ja arvo samaan aikaan:**

```python
for i, nimi in enumerate(["Aino", "Eero"]):
    print(i, nimi)     # 0 Aino, 1 Eero
```

✅ **Hyvä tapa:** Käytä `for`-silmukkaa, kun läpikäytävä joukko on tiedossa (lista, merkkijono, lukuväli). Käytä `while`-silmukkaa, kun et tiedä etukäteen, montako kierrosta tarvitaan (esim. "kysy kunnes käyttäjä kirjoittaa lopeta").

☕ **Java-silta:** Javassa on kaksi for-silmukkaa. Molemmat kannattaa tunnistaa:

```java
// "Perinteinen" for ≈ for i in range(1, 6)
for (int i = 1; i < 6; i++) {
    System.out.println(i);
}

// for-each ≈ for nimi in nimet
for (String nimi : nimet) {
    System.out.println(nimi);
}

// while toimii lähes samoin kuin Pythonissa
while (luku <= 5) {
    luku++;
}
```

---

## 7. Merkkijonot

```python
s = "Ohjelmointi"

len(s)          # 11   – pituus
s[0]            # "O"  – ensimmäinen merkki (indeksointi alkaa nollasta!)
s[-1]           # "i"  – viimeinen merkki
s[0:4]          # "Ohje" – osajono (loppuindeksi ei mukana)
s[:4]           # "Ohje"
s[4:]           # "lmointi"
s[::-1]         # "itniomlejhO" – takaperin
```

**Hyödyllisiä metodeja:**

```python
s.upper()                  # "OHJELMOINTI"
s.lower()                  # "ohjelmointi"
s.find("lmo")              # 4   (-1 jos ei löydy)
"lmo" in s                 # True
s.replace("Ohjelmointi", "Koodaus")
"  tekstiä  ".strip()      # "tekstiä"   – poistaa välilyönnit alusta ja lopusta
"a,b,c".split(",")         # ["a", "b", "c"]
"-".join(["a", "b", "c"])  # "a-b-c"
s.startswith("Oh")         # True
"123".isdigit()            # True
"ab" * 3                   # "ababab"
```

⚠️ **Sudenkuoppa:** Merkkijonot ovat **muuttumattomia**. `s.upper()` ei muuta `s`:ää vaan palauttaa uuden merkkijonon. Kirjoita `s = s.upper()`, jos haluat tallentaa muutoksen.

☕ **Java-silta:** Javan `String` on myös muuttumaton. Merkkijonojen **vertailu** toimii kuitenkin eri tavalla:

```java
String s = "Ohjelmointi";
s.length();              // len(s)
s.charAt(0);             // s[0]  → tyyppi on char, ei String
s.substring(0, 4);       // s[0:4]
s.toUpperCase();         // s.upper()
s.contains("lmo");       // "lmo" in s
s.split(",");            // palauttaa taulukon (String[])

// ⚠️ TÄRKEIN JAVA-ERO:
if (s.equals("Ohjelmointi")) { }  // ✅ oikein: vertaa sisältöä
if (s == "Ohjelmointi") { }       // ❌ vertaa sitä, onko kyseessä SAMA olio muistissa
                                  //    – voi toimia sattumalta, mutta ei luotettavasti
```

---

## 8. Funktiot

```python
def tervehdi(nimi):              # nimi on parametri
    print(f"Hei {nimi}!")

tervehdi("Aino")                 # "Aino" on argumentti

def summa(a, b):
    return a + b                 # return palauttaa arvon kutsujalle

tulos = summa(3, 4)              # tulos = 7
```

**Oletusarvoinen parametri:**

```python
def tervehdi(nimi, tervehdys="Hei"):
    print(f"{tervehdys} {nimi}!")

tervehdi("Eero")                 # Hei Eero!
tervehdi("Eero", "Moikka")       # Moikka Eero!
```

**Tyyppivihjeet (type hints)** – vapaaehtoisia, mutta erittäin hyödyllisiä:

```python
def keskiarvo(luvut: list[int]) -> float:
    return sum(luvut) / len(luvut)
```

**`print` vs. `return`** – tärkein ero ymmärtää:

```python
def tuplaa_print(x):
    print(x * 2)     # näyttää arvon ruudulla, palauttaa None

def tuplaa_return(x):
    return x * 2     # antaa arvon takaisin kutsujalle

a = tuplaa_print(5)    # tulostaa 10, mutta a on None
b = tuplaa_return(5)   # ei tulosta mitään, b on 10
```

⚠️ **Sudenkuoppa:** Funktio, jossa ei ole `return`-lausetta, palauttaa `None`. Jos tuloksesi on yllättäen `None`, tarkista, unohtuiko `return`.

⚠️ **Sudenkuoppa:** `return` lopettaa funktion suorituksen heti. Sen jälkeen olevaa koodia ei suoriteta.

✅ **Hyvä tapa:** Yksi funktio = yksi tehtävä. Funktio, joka *laskee*, palauttaa tuloksen `return`-lauseella; *tulostaminen* tehdään erikseen. Näin funktiota voi käyttää uudelleen ja testata (MOOCin testit tekevät juuri näin).

✅ **Hyvä tapa:** Funktio saa tietonsa parametreista eikä globaaleista muuttujista.

☕ **Java-silta:** Javassa funktioita kutsutaan **metodeiksi**, ja niiden kaikki tyypit on pakko kirjoittaa – aivan kuten Pythonin tyyppivihjeissä. Tottumalla tyyppivihjeisiin jo nyt Javan metodit näyttävät tutuilta:

```java
//  näkyvyys   paluutyyppi  nimi     parametrit
public static double    keskiarvo(int[] luvut) {
    int summa = 0;
    for (int luku : luvut) {
        summa += luku;
    }
    return (double) summa / luvut.length;
}

public static void tervehdi(String nimi) {   // void = ei paluuarvoa (≈ None)
    System.out.println("Hei " + nimi + "!");
}
```

Javassa ei ole oletusarvoisia parametreja; sama saavutetaan kirjoittamalla useampi samanniminen metodi eri parametreilla (*kuormittaminen*, overloading).

<details>
<summary>☕🥸 Java-silta: kuormittaminen (overloading)</summary>

Javassa samannimisiä metodeja voi olla useita, kunhan niiden **parametrit eroavat**. Tällä korvataan Pythonin oletusarvoiset parametrit:

```java
static void tervehdi(String nimi) {
    tervehdi(nimi, "Hei");            // kutsuu alempaa versiota
}

static void tervehdi(String nimi, String tervehdys) {
    System.out.println(tervehdys + " " + nimi + "!");
}

tervehdi("Eero");                     // Hei Eero!
tervehdi("Eero", "Moikka");           // Moikka Eero!
```

**Kääntäjä valitsee metodin jo käännösvaiheessa** parametrien määrän ja *muuttujien tyyppien* perusteella:

```java
static void tulosta(Object o) { System.out.println("Object"); }
static void tulosta(String s) { System.out.println("String"); }

Object o = "kissa";
tulosta(o);      // "Object" – kääntäjä näkee vain muuttujan tyypin Object
```

Älä sekoita tätä **korvaamiseen** (overriding), josta lisää olio-ohjelmoinnissa:

| | Kuormittaminen (overloading) | Korvaaminen (overriding) |
|---|---|---|
| Mitä | Sama nimi, eri parametrit | Aliluokka kirjoittaa yliluokan metodin uudelleen |
| Milloin valitaan | **käännösvaiheessa** | **ajon aikana** |
| Mihin perustuu | muuttujan tyyppi | olion todellinen tyyppi |

🐍 **Python-silta:** Pythonissa **ei ole kuormittamista**. Jos määrittelet kaksi samannimistä funktiota, jälkimmäinen korvaa edellisen:

```python
def tervehdi(nimi):
    print(f"Hei {nimi}")

def tervehdi(nimi, tervehdys):    # tämä korvaa yllä olevan!
    print(f"{tervehdys} {nimi}")

tervehdi("Eero")                  # 💥 TypeError: missing 1 required positional argument
```

Pythonissa sama asia tehdään **oletusarvoisilla parametreilla**: `def tervehdi(nimi, tervehdys="Hei"):`
</details>

---

## 9. Listat

```python
luvut = [3, 1, 4, 1, 5]
tyhja = []

luvut[0]              # 3       – ensimmäinen alkio
luvut[-1]             # 5       – viimeinen alkio
luvut[1:3]            # [1, 4]  – osalista
len(luvut)            # 5

luvut.append(9)       # lisää loppuun
luvut.insert(0, 7)    # lisää kohtaan 0
luvut.remove(1)       # poistaa ENSIMMÄISEN arvon 1
luvut.pop()           # poistaa ja palauttaa viimeisen
del luvut[0]          # poistaa kohdasta 0
4 in luvut            # True
luvut.index(4)        # indeksi, jossa arvo 4 on
luvut.count(1)        # montako kertaa arvo 1 esiintyy

sum(luvut)  max(luvut)  min(luvut)
```

**Järjestäminen:**

```python
luvut.sort()                 # järjestää listan paikallaan, palauttaa None
uusi = sorted(luvut)         # palauttaa UUDEN järjestetyn listan
sorted(luvut, reverse=True)  # suurimmasta pienimpään
```

⚠️ **Sudenkuoppa:** `luvut = luvut.sort()` → `luvut` on nyt `None`! `sort()` muuttaa listaa paikallaan eikä palauta mitään. Käytä joko `luvut.sort()` tai `luvut = sorted(luvut)`.

⚠️ **Sudenkuoppa:** `IndexError: list index out of range` – yritit hakea indeksiä, jota ei ole. Viimeinen indeksi on `len(lista) - 1`.

⚠️ **Sudenkuoppa:** Älä poista alkioita listasta samalla kun käyt sitä läpi `for`-silmukalla – alkioita jää käsittelemättä. Käy läpi kopio (`for x in lista[:]:`) tai rakenna uusi lista.

**Listan läpikäynti ja suodatus:**

```python
parilliset = []
for luku in luvut:
    if luku % 2 == 0:
        parilliset.append(luku)
```

**Sisäkkäiset listat (matriisi):**

```python
matriisi = [[1, 2, 3],
            [4, 5, 6]]
matriisi[1][2]    # 6  (rivi 1, sarake 2)

for rivi in matriisi:
    for alkio in rivi:
        print(alkio)
```

☕ **Java-silta:** Pythonin listaa vastaa Javassa **`ArrayList`**. Javassa on lisäksi kiinteän kokoinen **taulukko** (array).

```java
import java.util.ArrayList;

ArrayList<Integer> luvut = new ArrayList<>();   // <Integer> = alkioiden tyyppi
luvut.add(3);              // append
luvut.get(0);              // luvut[0]
luvut.set(0, 10);          // luvut[0] = 10
luvut.size();              // len(luvut)
luvut.contains(4);         // 4 in luvut
luvut.remove(0);           // ⚠️ int-argumentilla poistaa INDEKSIN, ei arvoa!
 
int[] taulukko = {3, 1, 4};     // taulukko: koko ei voi muuttua
taulukko.length;                // huom. ei sulkeita
```

Kaikki alkiot ovat Javassa samaa tyyppiä. Pythonissa `[1, "kissa", True]` on sallittu, mutta ✅ **hyvä tapa** on pitää listan alkiot samantyyppisinä Pythonissakin.

Tietorakenteista ja algoritmeista voisi tehdä oman materiaalin, jossa selitetään miten listat, sanakirjat ym. toimivat ja millaisia operaatioita niihin voidaan kohdistaa sekä kuinka tehokkaita nämä operaatiot ovat. Näin alkutaipaleella on hyvä pitäytyä itselle selkeissä ja helpoissa tietorakenteissa (ja niiden omissa operaatioissa, järjestäminen ym.) ja tutustua yksityiskohtiin myöhemmin, kun ohjelmointi alkaa sujua.

---

## 10. Viittaukset – miksi lista muuttui?

Tämä on yksi tärkeimmistä asioista ymmärtää – ja **toimii samoin Javassa**.

```python
a = [1, 2, 3]
b = a            # b EI ole kopio – a ja b viittaavat SAMAAN listaan
b.append(4)
print(a)         # [1, 2, 3, 4]  ← myös a muuttui!

c = a[:]         # tämä on kopio (myös: a.copy() tai list(a))
c.append(5)
print(a)         # [1, 2, 3, 4]  ← a ei muuttunut
```

**Funktio voi muuttaa sille annettua listaa:**

```python
def lisaa_nolla(lista):
    lista.append(0)      # muuttaa alkuperäistä listaa

luvut = [1, 2]
lisaa_nolla(luvut)
print(luvut)             # [1, 2, 0]
```

Muuttumattomat arvot (`int`, `float`, `str`, `bool`, tuple) eivät voi muuttua tällä tavalla – niistä tehdään aina uusi arvo.

**Muistisääntö:** muuttuja on **nimilappu**, joka on kiinnitetty arvoon. `b = a` kiinnittää toisen nimilapun samaan listaan; se ei tee uutta listaa.

☕ **Java-silta:** Javassa *kaikki oliot* (`ArrayList`, `String`, omat luokat…) toimivat viittausten kautta täsmälleen näin. Kun ymmärrät tämän Pythonissa, ymmärrät sen myös Javassa – ja olio-ohjelmoinnissa se on keskeistä. Javan alkeistyypit (`int`, `double`, `boolean`, `char`) taas kopioituvat aina.

---

## Lisälukemistoa

Aloittaessani oman ohjelmointitaipaleeni, hyödynsin aktiivisesti suomen- ja englanninkielistä kirjallisuutta. Listaan tähän valikoidusti ne kirjat, joista oli minulle hyötyä Ohjelmoinnin perusteet ja Olio-ohjelmoinnin perusteet -kurssien suorittamisessa. Joitakin painoksia näistä teoksista saattaa löytyä krjastoista ja suosittelen hyödyntämään niitä mahdollisimman paljon.

- **Python Crash Course**, Eric Matthes
- **Python 3 -ohjelmointi**, Jussi Kasurinen
