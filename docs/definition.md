[← Terug naar hoofdpagina](../README.md)

# Definition

> **Playband**: een armband voor het kind en een ouderapp die samen buitenspelen vlotter laten verlopen (WarmTech)

Uit Discovery bleek dat een speelmoment vaak vastloopt tussen *"ik wil spelen"* en *"we zijn buiten samen"*. In Definition vertaalden we dat naar een concept, **Playband**, en toetsten we de onderdelen ervan in twee testrondes (wave 1 en wave 2) met telkens vier gezinnen.

```mermaid
flowchart LR
    D[Discovery<br/>DR1 - DR10] --> W1[Wave 1<br/>Wat is nuttig?<br/>4 gezinnen]
    W1 -->|E1 - E8| W2[Wave 2<br/>Hoe werkt het precies?<br/>4 gezinnen]
    W2 -->|E1 - E10| W3[Wave 3<br/>Echte band + gebruik thuis]
```

## Doelstellingen

In wave 1 wilden we nagaan welke onderdelen van Playband nuttig zijn en waar het concept vragen oproept. In wave 2 bouwden we voort op de gekozen armband en testten we of een gezin Playband zou verkiezen boven de eigen manier van afspreken.

**Deelvragen**

1. Welke draagvorm past kinderen van 9 tot 12 jaar tijdens het spelen?
2. Welke signalen (kleur, trilling, geluid, symbool) merkt en begrijpt een kind tijdens het spelen?
3. Is een noodbediening sneller dan bellen, en wat blijft er onduidelijk na het indrukken?
4. Welk gewicht, welke breedte, welk materiaal en welke sluiting zijn comfortabel?
5. Is er een slot nodig?
6. Welke indeling van de ouderapp is het duidelijkst?
7. Lukt een volledige speelafspraak, van afspreken tot thuiskomen, en voegt Playband iets toe voor het gezin?

## Materiaal & methoden

We werkten met **opeenvolgende, laagdrempelige prototypes** en testten telkens met een kind en een ouder samen. In beide waves gebruikten we de **Wizard of Oz-techniek**: de deelnemer bedient wat een werkend product lijkt, terwijl wij signalen en meldingen achter de schermen aansturen. Zo toetsten we gebruik en begrip zonder eerst elektronica te bouwen.

| | Wave 1 | Wave 2 |
|---|---|---|
| Deelnemers | 4 kinderen (9, 10, 11, 12 jaar) + ouder | 4 kinderen (9, 11, 11, 12 jaar) + ouder |
| Periode | 18 tot 26 november 2026 | 8 tot 16 december 2026 |
| Focus | Concept, draagvorm, signalen, nood, app | Armbandparameters, appversies, volledig scenario |
| Analyse | Per onderdeel: wat komt terug, waar verschillen gezinnen? | Idem, plus vergelijking met de huidige aanpak van het gezin |

### Prototypes en wat ze aftoetsen

| Prototype | Wat we aftoetsen | Design requirement |
|---|---|---|
| Storyboard (15 stappen) | Hele afspraak in herkenbare situatie, basis voor de testvragen | alle |
| Kartonnen draagvormen (ketting, pols, magneet, sleutelhanger, riem) | Bevestigen, blijven zitten, bewegen | 2.1-2.4, 2.5-2.7 |
| Gsm aan de pols + automatisering | Kleur, trilling en geluid opmerken tijdens het spelen | 2.8, 2.9 |
| Noodbediening (drukknop, schuifje, treklip) vs. bellen | Snelheid en onzekerheid na de hulpvraag | 2.10, 2.11, 3.3 |
| Papieren appschermen in kartonnen gsm | Volgorde en inhoud van de schermen | 2.12, 2.16, 2,18, 2.19 |
| Gewichtjes 30, 40, 50 g · bandjes 10, 20 (30) mm · materialen · 3 sluitingen | Comfort, pasvorm, zelf aan- en afdoen | 2.1-2.4, 2.5-2.7 |
| 4 bedienbare Figma-versies (stap voor stap, kaart, dashboard, chat) | Overzicht, duidelijkheid, fouten | 2.17 |
| Volledig scenario met app en nagebootste meldingen | Terugroepen, bevestigen, zelf vertrekken, SOS | 2.10, 2.11, 3.3, 2.12, 1.4 |

De tests duurden in wave 2 ongeveer 60 tot 75 minuten, verdeeld over tien onderdelen. Zie de volledige protocollen: [Protocol wave 1](/reports%20and%20protocols/2.%20Definition/Wave%201/Playband%20Invul%20protocol%20wave%201%20-%20Blanco.pdf) en [Protocol wave 2](/reports%20and%20protocols/2.%20Definition/Wave%202/Playband%20Invulprotocol%20Wave%202.pdf).

## Resultaten

> Samenvatting. Zie [rapport wave 1](/reports%20and%20protocols/2.%20Definition/Wave%201/Playband%20onderzoeksrapport%20wave%201.pdf) en [rapport wave 2](/reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf) voor het volledige detail.

### Wave 1: concept en signalen

- **Armband:** bij alle vier de kinderen de eindkeuze. De alternatieven vielen af: een ketting hangt los, een riemclip verdwijnt onder een trui, een ring hindert bij balspel.
- **Trilling** werd in alle vier de afnames opgemerkt. Geluid werd twee keer gemist en schermsignaal alleen twee keer.
- **Kleuren en symbolen** worden niet door elk kind gelijk gelezen. Rood wordt gelezen als "stop of gevaar", wat botst met rood als gewone onderwegstatus. Het huisje met pijl (B6) werd in alle afnames met naar huis gekoppeld.
- **Noodknop vs. bellen:** de knop is veel sneller, maar de kinderen vragen zich af of de ouder het gezien heeft.

| Kind | Gsm (s) | Noodknop (s) |
|---|:---:|:---:|
| RWCD | 20 | direct |
| PLHC | 45 | direct |
| JV | 21 | 5 |
| TV | 17 | 3 |

*We meten de activering van de hulpvraag, niet wanneer de ouder reageert.*

- **Nut verschilt per gezin:** terugroepen bespaart bij PLHC een verplaatsing, bij JV helpt een signaal tijdens het voetballen, de ouder van TV vindt het nu niet echt nodig.

### Wave 2: armband

| Onderdeel | Uitkomst |
|---|---|
| Gewicht | Comfort 4,75 (30 g), 4,63 (40 g), 4,00 (50 g). 50 g valt op, maar is niet storend. |
| Breedte | 10 en 20 mm scoren gelijk (4,0), 30 mm lager (2,5). |
| Materiaal | Alle vier kiezen kunststof of rubber. Stof schuift, metaal is koud. |
| Sluiting | Horlogegesp bij 3 kinderen favoriet, klik bij 1, klittenband bij niemand. |
| Slot | Geen eenduidig beeld: wat het oplost verschilt per gezin. |

```mermaid
xychart-beta
    title "Gemiddeld comfort per gewicht (1-5)"
    x-axis ["30 g", "40 g", "50 g"]
    y-axis "Score" 3 --> 5
    bar [4.75, 4.63, 4.0]
```

### Wave 2: app en scenario

Versie 1 (stap voor stap) werd door drie ouders gekozen of gedeeld gekozen en door de vierde als tweede keuze. Versie 4 (chat) werd door drie ouders als minst duidelijk ervaren omdat het aanvoelt als praten met iemand. Alle zes scenariostappen lukten bij alle gezinnen. Ouders waarderen de bevestiging dat het kind het verzoek gezien heeft. Eén ouder vindt "thuiskomen melden" overbodig.

Bij de terugblik (alleen JV en TV ingevuld) zien beide gezinnen nut, maar beperkt tot bepaalde momenten:
> *"Zouden het zeker gebruiken."* (JV)
> *"Zien het nut wel in."* (TV)

## Conclusies & implicaties

Voorkeuren zijn geen bewijs van gedrag: we testten kort, met vier gezinnen en zonder elektronica. De winst van Playband zit vooral bij **contact tijdens het spelen** en het **aanpassen van een bestaande afspraak**, niet zomaar bij méér zelfstandigheid.

**Belangrijkste designbeslissingen**

| Beslissing | Onderbouwing | Design requirement |
|---|---|---|
| Armband, 20 mm, kunststof of rubber | 4/4 kiezen armband, 20 mm als compromis tussen stevigheid en vrijheid | 2.1-2.4 |
| Totaalgewicht liefst ≤ 40 g, nooit > 50 g | Comfort daalt bij 50 g, geen echte hinder | 2.1-2.4 |
| Horlogegesp of stevige klik, geen klittenband | Niemand kiest klittenband, het komt los | 2.5-2.7, 2.22 |
| Geen slot als eis, wel stevige sluiting | Kinderen willen thuis zelf afdoen |  |
| Trilling als aandachtssignaal, gekoppeld aan een concrete boodschap | Trilling 4/4 opgemerkt, kleur en symbool verschillend gelezen | 2.8, 2.9 |
| Knop met feedback: geregistreerd, verstuurd, ouder reageert | Onzekerheid na de knop bij alle kinderen | 2.10, 2.11, 3.3, 2.12 |
| Appversie 1 als basis, aangevuld met kaart, batterij, laatste melding en zonemelding | Gekozen door de meeste ouders, elementen uit 2, 3 en 4 gemist | 2.16, 2.18, 2.19, 2.17 |
| Tweede keer terugroepen mogelijk | Gevraagd door een ouder | 2.12 |

Volledige lijst: zie de [design requirements](design_requirements.md).

**Nog open voor wave 3:** signalen op de echte band, comfort over een volledige speeldag, een gerichte vergelijking van de sluitingen (de gesp is bij jongere kinderen moeilijker) en gebruik thuis over meerdere dagen.

[← Discovery](discovery.md) · [Development →](development.md)

[← Discovery](discovery.md) · [Conclusie →](conclusie.md)   
