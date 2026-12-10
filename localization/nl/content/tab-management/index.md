---
description: "Orden tabbladen en bladwijzers in je Spaces, bepaal wanneer Phi inactieve tabbladen archiveert en zet pagina's terug vanuit de Geschiedenis."
---

# Tabbladen en bladwijzers beheren

In Phi kun je meerdere items selecteren en ze als één batch behandelen. Klik met de rechtermuisknop op de selectie voor batchacties, of versleep de selectie om gewone tabbladen, Split Views, bladwijzers en bladwijzermappen te herordenen zonder elk item apart te verplaatsen.

## Meerdere items selecteren

Bouw een selectie op met een van deze toetsen:

- **Klik met de Command-toets (⌘) ingedrukt** op een tabblad of bladwijzer om dat item aan de selectie toe te voegen of eruit te halen. Het actieve tabblad doet automatisch mee, dus met Command ingedrukt op een ander tabblad klikken selecteert ze allebei.
- **Klik met de Shift-toets ingedrukt** op een ander item om de aaneengesloten reeks tussen dat item en je startpunt te selecteren.

In de zijbalk kan een reeks zichtbare tabbladen, bladwijzers, bladwijzermappen en de inhoud van uitgeklapte groepen of mappen bevatten. Items die verborgen zitten in een ingeklapte groep of map doen niet mee. Een Split View telt als één zichtbaar item, zodat alle deelvensters bij elkaar blijven.

In de lay-out Comfortabel werken dezelfde klikken met Command en Shift voor tabbladen in de horizontale tabbladstrook. Meerdere bladwijzers selecteren kan via de zijbalk in de lay-outs Gebalanceerd en Prestaties.

## Met de selectie werken

Klik met de rechtermuisknop op een gemarkeerd item om het batchmenu te openen. Phi past de beschikbare acties aan op wat je hebt geselecteerd, dus sommige acties verschijnen alleen bij tabbladen, bij bladwijzers of bij een geschikte mix.

| Actie                                           | Wat het doet                                                                                  |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **Dupliceer tabbladen**                         | Opent kopieën van de geselecteerde pagina's in de huidige Space.                              |
| **Kopieer links**                               | Kopieert de URL's van de geselecteerde pagina's als lijst.                                    |
| **Open als split**                              | Zet twee tot vier geschikte items uit de selectie naast elkaar.                               |
| **Voeg toe aan bladwijzers / Voeg toe aan map** | Bewaart geselecteerde tabbladen, of ordent geselecteerde bladwijzers op de gekozen plek.      |
| **Voeg tabbladen toe aan nieuwe groep**         | Maakt een Tabbladgroep van geschikte geselecteerde items.                                     |
| **Verplaats tabbladen naar groep**              | Verplaatst geschikte geselecteerde items naar een bestaande Tabbladgroep.                     |
| **Verplaats naar Space**                        | Brengt de selectie over naar een andere Space en haalt deze weg uit de huidige Space.         |
| **Kloon naar Space**                            | Maakt een kopie in een andere Space en laat de oorspronkelijke selectie staan waar die staat. |
| **Sluit tabbladen / Sluit andere tabbladen**    | Sluit de geselecteerde gewone tabbladen, of juist elk gewoon tabblad buiten de selectie.      |
| **Verwijder bladwijzers/mappen/items**          | Verwijdert de geselecteerde bewaarde items definitief, na bevestiging.                        |

## Versleep meerdere items om ze te ordenen

Heb je een selectie gemaakt, versleep dan een willekeurig gemarkeerd item om de hele selectie te verplaatsen. Het sleepvoorbeeld laat zien hoeveel zichtbare items er meegaan. Begin je te slepen met een item dat niet geselecteerd is, dan laat Phi de batch los en verplaatst alleen dat item.

Waar je de selectie neerzet, bepaalt wat er gebeurt:

- **Binnen de tabbladlijst:** herschik geselecteerde tabbladen samen, of laat ze in een Tabbladgroep vallen.
- **Binnen het bladwijzergebied:** herschik geselecteerde bladwijzers en mappen, of laat ze op een map vallen om ze erin te verplaatsen.
- **Van tabbladen naar bladwijzers:** laat geselecteerde tabbladen los in het bladwijzergebied of op een bladwijzermap om ze daar te bewaren.
- **Van bladwijzers naar tabbladen:** laat geselecteerde bladwijzerpagina's los in de tabbladlijst of een Tabbladgroep om ze als tabbladen te openen en te ordenen.
- **Met een gemengde selectie:** tabbladen en bladwijzers kunnen samen verhuizen wanneer de bestemming elk geselecteerd item aankan.

Split Views blijven tijdens het slepen bij elkaar. Een selectie met een bladwijzermap blijft in het bladwijzergebied; Phi weigert bestemmingen in de tabbladlijst of een Tabbladgroep die de map niet kunnen behouden, in plaats van de selectie op te splitsen.

## Items verplaatsen of klonen naar een andere Space

Gebruik **Verplaats naar Space** wanneer de geselecteerde items de huidige Space moeten verlaten. Gebruik **Kloon naar Space** wanneer je dezelfde tabbladen of bladwijzers in beide Spaces wilt.

Beide acties kunnen overweg met een geschikte mix van gewone tabbladen, Split Views, bladwijzers en bladwijzermappen. Phi houdt splitpanelen bij elkaar en behoudt de ordening van bladwijzers bij het overbrengen van de selectie. Kies de bestemming in het submenu van de actie.

De huidige Space en Incognito-Spaces worden niet als bestemming aangeboden. De acties voor overbrengen naar een Space zijn ook niet beschikbaar terwijl je in Incognito browst.

## Multi-selectie verlaten

Druk op **Escape**, of klik normaal op een item om ernaar over te schakelen en de multi-selectie te verlaten. In de zijbalk maakt een klik op een leeg gebied de selectie ook leeg. De meeste batchacties heffen de selectie na afloop automatisch op.

## Inactieve tabbladen automatisch archiveren {#automatically-archive-inactive-tabs}

Open **Instellingen → Profielen**, selecteer een Profiel en stel **Archiveer tabbladen na** in op **12 uur**, **1 dag**, **3 dagen**, **7 dagen** of **30 dagen**. De standaardwaarde is **Uit**. Deze instelling geldt voor gewone tabbladen in alle Spaces van dat Profiel. Kiosk-vensters hebben [een eigen instelling](/nl/kiosk/#automatically-archive-inactive-kiosk-windows).

De wachttijd begint zodra je archivering inschakelt. Gebruik je het tabblad daarna opnieuw, dan begint de wachttijd opnieuw te lopen. Phi controleert de tabbladen regelmatig. Het actieve tabblad, vastgezette tabbladen en pagina's die je op de plek van hun bladwijzer hebt geopend, blijven open. Een tabblad blijft ook open zolang het geluid afspeelt, de microfoon of camera gebruikt of het scherm deelt. Bij het archiveren slaat Phi Incognito-Spaces en agent-Spaces over.

Zodra alle pagina's van een Split View voor archivering in aanmerking komen, archiveert Phi ze als één item. Sommige tijdelijke pagina's, waaronder de pagina Nieuw tabblad, sluiten zonder dat er een item in het archief komt.

### Een gearchiveerd tabblad terugzetten {#restore-an-archived-tab}

Open de Geschiedenis (`phi://history`) in hetzelfde Profiel en selecteer **Gearchiveerd**. Klik met de rechtermuisknop op een item en kies **Zet terug**. Phi opent de pagina opnieuw in de oorspronkelijke Space. Als die Space is verwijderd, kies je een andere Space binnen hetzelfde Profiel. Zet je een Split View terug, dan krijgen alle deelvensters hun oorspronkelijke volgorde en grootte terug.

Meer over waar items leven, lees je in [Spaces en Profielen](/nl/spaces/). Hoe bladwijzers ter plekke openen en hoe vastgezette tabbladen zich gedragen, lees je in [Bladwijzers en vastgezette tabbladen](/nl/bookmarks/).
