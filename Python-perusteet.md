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