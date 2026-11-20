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