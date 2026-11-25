# Eli miten näytönohjain toimii?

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
