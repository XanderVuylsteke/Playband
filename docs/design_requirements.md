[← Terug naar hoofdpagina](../README.md)

# Overzicht van Design Requirements
> ❌ niet voldaan || ⚠️ gedeeltelijk voldaan || ✅ voldaan ||

*Stand na wave 2. Alle tests gebeurden met prototypes zonder elektronica, met vier gezinnen en over korte tijd. ✅ betekent dus "bevestigd in de test", nog niet "bewezen in dagelijks gebruik". ❌ betekent niet voldaan of nog niet getest.*

**⭐ Key Succes Criteria**
|ID|Criterium|Source|Status|
|:---|:---|:---|:---:|
|1.1|Het product verkleint het moment tussen "ik wil spelen" en "we zijn buiten samen" voor kind en ouder.|[Discovery: hoofdprobleem][disc-synthese], [Wave 2: terugblik][w2-terugblik]|⚠️|
|1.2|Een ouder kan zonder uitleg een afspraak maken, het kind terugroepen en een noodmelding opvolgen.|[Wave 2: volledig scenario][w2-scenario]|✅|
|1.3|Het digitale deel is na bevestiging van de afspraak niet meer nodig tijdens het spelen.|[Discovery: DR5][disc-dr], [Wave 2: scenario][w2-scenario]|⚠️|
|1.4|Het gezin ervaart meerwaarde ten opzichte van de eigen manier van afspreken.|[Wave 1: nut voor het gezin][w1-nut], [Wave 2: terugblik][w2-terugblik]|⚠️|
|1.5|Het kind draagt de band tijdens het spelen zonder hinder en houdt hem vrijwillig aan.|[Wave 1: draagvorm][w1-draagvorm], [Wave 2: gewicht][w2-gewicht]|⚠️|

**Functies**
|ID|Design Requirement|Source|Status|
|:---|:---|:---|:---:|
|2.1|De band is een armband. Alle vier de kinderen kiezen die vorm boven ketting, riem, ring, magneet en sleutelhanger.|[Wave 1: draagvorm][w1-draagvorm]|✅|
|2.2|Het totaalgewicht van band, sluiting, behuizing en batterij is liefst ≤ 40 g en nooit meer dan 50 g.|[Wave 2: gewicht][w2-gewicht]|⚠️|
|2.3|De band is ongeveer 20 mm breed (10 mm als alternatief). 30 mm is te breed.|[Wave 2: breedte][w2-breedte]|⚠️|
|2.4|Het materiaal op de huid is kunststof of rubber, geen stof, metaal of leer.|[Wave 2: materiaal][w2-materiaal]|✅|
|2.5|De sluiting is een horlogegesp of een stevige kliksluiting, geen klittenband.|[Wave 2: sluitingen][w2-sluiting]|⚠️|
|2.6|Het kind kan de band zelf aan- en afdoen en zelf aanspannen. De sluiting moet ook voor een negenjarige haalbaar zijn.|[Wave 1: draagvorm][w1-draagvorm], [Wave 2: sluitingen][w2-sluiting]|⚠️|
|2.7|Een vergrendeling is geen eis, maar de sluiting is stevig genoeg zodat de band niet vanzelf loskomt of achterblijft.|[Wave 2: slot][w2-slot]|⚠️|
|2.8|De band trekt de aandacht van het kind met trilling, ook als het kind niet naar het scherm kijkt.|[Wave 1: signalen][w1-signalen]|⚠️|
|2.9|Een signaal heeft een concrete betekenis (bv. huisje met pijl voor naar huis). Rood wordt niet gebruikt als gewone onderwegstatus.|[Wave 1: kleuren en symbolen][w1-symbolen]|❌|
|2.10|Het kind kan met een noodbediening met minder handelingen hulp vragen dan via bellen. Voorkeur gaat naar een grote drukknop.|[Wave 1: noodbediening][w1-nood]|⚠️|
|2.11|De band reageert meteen op de bediening. De app toont apart: geregistreerd, verstuurd en reactie van de ouder.|[Wave 1: noodbediening][w1-nood], [Wave 2: scenario][w2-scenario]|⚠️|
|2.12|Bij terugroepen ziet de ouder of het verzoek verstuurd, gezien en gevolgd door vertrek is. De ouder kan het verzoek een tweede keer sturen.|[Wave 1: signaal ouder][w1-ouder], [Wave 2: scenario][w2-scenario]|⚠️|
|2.13|Een kind kan in minder dan 10 seconden aangeven dat het beschikbaar is om te spelen.|[Discovery: DR2][disc-dr]|❌|
|2.14|Een speelverzoek bevat minstens een activiteit, tijdstip en plek.|[Discovery: DR3 en DR8][disc-dr], [Wave 2: appversies][w2-app]|⚠️|
|2.15|Een ouder kan een voorstel eenvoudig goedkeuren, wijzigen of weigeren, met alle nodige informatie in één overzicht.|[Discovery: DR4][disc-dr], [Wave 2: appversies][w2-app]|⚠️|
|2.16|Speelplekken en zones worden vooraf aangeduid, ook een tuin of de woning van een vriend. De ouder ziet een afbeelding van de zone.|[Discovery: DR7 en DR10][disc-dr], [Wave 2: appversies][w2-app]|⚠️|
|2.17|De ouderapp heeft een stappenoverzicht, batterijstand en laatste melding op het startscherm, zonder overbodige controle- of bevestigstappen (basis: appversie 1).|[Wave 2: appversies][w2-app]|⚠️|
|2.18|De ouder krijgt een melding bij het verlaten van de zone, met de duur buiten de zone. Kort over de rand gaan wordt onderscheiden van echt vertrekken.|[Wave 1: signaal ouder][w1-ouder], [Wave 2: appversies][w2-app]|❌|
|2.19|De app toont wat een locatie voorstelt en hoe recent die is. De ouder krijgt een melding bij verbindingsverlies.|[Wave 1: signaal ouder][w1-ouder], [Wave 2: appversies][w2-app]|❌|
|2.20|Een ouder kan het kind beschikbaar zetten zonder een volledige afspraak te maken.|[Wave 2: appversies][w2-app]|❌|
|2.21|Het systeem is bruikbaar voor minstens twee kinderen samen.|[Discovery: DR6][disc-dr]|❌|
|2.22|De band is onderhoudsvriendelijk: makkelijk te kuisen, niet snel stuk en niet vuilgevoelig. Opladen verloopt eenvoudig, liefst draadloos.|[Wave 2: materiaal][w2-materiaal], [Wave 2: terugblik][w2-terugblik]|⚠️|

**Veiligheid**
|ID|Design Requirement|Source|Status|
|:---|:---|:---|:---:|
|3.1|Het systeem werkt alleen met gekende contacten die een ouder heeft toegevoegd of goedgekeurd. Er zijn geen openbare profielen en geen contact met onbekenden.|[Discovery: DR1][disc-dr]|❌|
|3.2|Live tracking is geen standaard. Het systeem werkt met afgesproken plekken en zones.|[Discovery: DR9][disc-dr], [Discovery: interviews][disc-interviews]|⚠️|
|3.3|De app belooft geen hulp zolang de ouder niet bevestigd heeft dat die komt.|[Wave 1: noodbediening][w1-nood], [Wave 2: scenario][w2-scenario]|✅|
|3.4|Statusmeldingen zijn feitelijk. Een aankomstmelding geeft geen garantie dat de omgeving veilig is.|[Wave 1: signaal ouder][w1-ouder]|⚠️|
|3.5|Een noodmelding kan niet per ongeluk tijdens bewegen worden geactiveerd. De kracht en weerstand van het echte mechanisme worden getest.|[Wave 1: bedieningen][w1-nood]|❌|
|3.6|Het systeem leidt niet tot voortdurend toezicht. De ouder krijgt alleen de nodige informatie en meldingen.|[Discovery: secundaire doelgroep][disc-doelgroep], [Wave 1: signaal ouder][w1-ouder]|⚠️|
|3.7|Privacy en gegevensgebruik bij kinderen zijn onderzocht voor locatie, berichten en opgeslagen data.|[Discovery: beperkingen][disc-beperkingen]|❌|

<!-- Bronnen -->
[disc-synthese]: /reports%20and%20protocols/1.%20Discovery/Onderzoeksrapport_Discovery.pdf#page=11
[disc-dr]: /reports%20and%20protocols/1.%20Discovery/Onderzoeksrapport_Discovery.pdf#page=12
[disc-interviews]: /reports%20and%20protocols/1.%20Discovery/Onderzoeksrapport_Discovery.pdf#page=8
[disc-doelgroep]: /reports%20and%20protocols/1.%20Discovery/Onderzoeksrapport_Discovery.pdf#page=11
[disc-beperkingen]: /reports%20and%20protocols/1.%20Discovery/Onderzoeksrapport_Discovery.pdf#page=12
[w1-nut]: /reports%20and%20protocols/2.%20Definition/Wave%201/Playband%20onderzoeksrapport%20wave%201.pdf#page=11
[w1-draagvorm]: /reports%20and%20protocols/2.%20Definition/Wave%201/Playband%20onderzoeksrapport%20wave%201.pdf#page=11
[w1-signalen]: /reports%20and%20protocols/2.%20Definition/Wave%201/Playband%20onderzoeksrapport%20wave%201.pdf#page=13
[w1-symbolen]: /reports%20and%20protocols/2.%20Definition/Wave%201/Playband%20onderzoeksrapport%20wave%201.pdf#page=13
[w1-nood]: /reports%20and%20protocols/2.%20Definition/Wave%201/Playband%20onderzoeksrapport%20wave%201.pdf#page=14
[w1-ouder]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_1.pdf#page=15
[w2-gewicht]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=9
[w2-breedte]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=9
[w2-materiaal]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=10
[w2-sluiting]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=11
[w2-slot]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=11
[w2-app]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=12
[w2-scenario]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=13
[w2-terugblik]: /reports%20and%20protocols/2.%20Definition/Wave%202/Playband_onderzoeksrapport_wave_2.pdf#page=14
[← Conclusie](conclusie.md) · [Bill of Materials →](bom.md)   
