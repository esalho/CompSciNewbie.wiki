# 🐍 Python cheat sheet – Ohjelmoinnin perusteet

**Tämä on vielä vähän kesken...**

Tämä sivu on tiivis muistilista ohjelmoinnin perusteita suorittavalle opiskelijalle johon on tehty lisäyksiä yleisiin virheisiin liittyen sekä kerrottu miten Pythonin syntaksi eroaa Javasta. Tässä oletetaan siis, että opiskelija jatkaisi ohjelmointia Javalla opetellen sen avulla olio-ohjelmointia. Java on valittu esimerkiksi täysin mielivaltaisesti, eikä sitä ole pakko opetella jos ei ole tarve.

Merkki | Tarkoitus
-- | --
☕ Java-silta | Miten sama asia tehdään Javassa. Hyödyllistä, jos jatkat olio-ohjelmointiin Javalla.
⚠️ Sudenkuoppa | Yleinen virhe, johon moni aloittelija kompastuu.
✅ Hyvä tapa | Käytäntö, joka tekee koodista luettavampaa ja turvallisempaa.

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
Javassa pienellä kirjoitetut tyypit ovat _primitiivejä_, kun taas isolla alkukirjaimella olevat tyypit ovat _luokkia_. Esim:

```java
public final class Integer
    extends Number
    implements Comparable<Integer>
```

✅ **Hyvä tapa:** Älä vaihda muuttujan tyyppiä kesken ohjelman (esim. `luku = "5"` ja myöhemmin `luku = 5`). Python sallii sen, mutta se tekee koodista sekavaa – ja Java ei salli sitä lainkaan.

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

⚠️ **Sudenkuoppa:** Liukuluvut eivät ole tarkkoja: `0.1 + 0.2` on `0.30000000000000004`. Älä vertaa liukulukuja `==`-operaattorilla. Sama pätee Javassa.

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