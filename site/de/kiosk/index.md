---
description: "Erfahre, wann sich ein Kiosk-Fenster eignet, wie du das Profil wechselst, eine Seite in einen Space verschiebst, Links in Kiosk öffnen lässt und eine automatisch archivierte Seite wiederherstellst."
---

# Kiosk

Ein Kiosk ist ein leichtgewichtiges Fenster für eine einzelne Seite. Damit öffnest du einen Link abseits deiner Tabs und deiner Seitenleiste, siehst ihn dir an und entscheidest, ob er in einen deiner Spaces gehört.

Verwende einen Kiosk für Links, die nützlich sein könnten, sich aber noch keinen festen Platz verdient haben. Ein Artikel aus Mail, ein Dokument aus Nachrichten oder ein Link, den du prüfen willst, ohne deine aktuelle Arbeit zu unterbrechen: All das kann in seinem eigenen Fenster bleiben. Schließe den Kiosk, wenn du fertig bist, oder bewege die Seite in einen Space, wenn du sie behalten willst.

Ein Kiosk ist vorübergehend und kehrt nach einem Neustart von Phi nicht zurück.

## Eine Seite in Kiosk öffnen

Drei übliche Wege, einen zu öffnen:

| Wo der Link ist                                    | Was du tust                                                                         |
| -------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Auf einer Seite in Phi                             | Klicke den Link mit der rechten Maustaste an und wähle **In Kiosk öffnen**.         |
| Auf einer Seite in Phi, mit aktiviertem Kurzbefehl | Halte Befehlstaste und Wahltaste gedrückt und klicke dann auf den Link.             |
| In einer anderen App                               | Schalte **Externe Links in Kiosk öffnen** unter **Einstellungen → Navigation** ein. |

Ein Kiosk, der von einer Seite in Phi aus geöffnet wird, verwendet das Profil dieser Seite. Ein Link aus einer anderen App verwendet dein zuletzt benutztes Profil.

## Kiosk aus jeder App öffnen {#open-kiosk-from-any-app}

Drücke **⌘⌥N**, um ein neues Kiosk-Fenster zu öffnen. Um diesen Kurzbefehl zu verwenden, während eine andere App aktiv ist, öffne **Einstellungen → Navigation → Kiosk** und schalte **Kiosk öffnen, wenn ⌘⌥N in einer beliebigen App gedrückt wird** ein.

Um die Tastenkombination zu ändern, öffne **Einstellungen → Tastaturkurzbefehle**, suche unter **Ablage** nach **Neues Kiosk-Fenster** und lege deinen gewünschten Kurzbefehl fest. Der Schalter unter Navigation zeigt den von dir gewählten Kurzbefehl an.

## Passende Links mit URL-Regeln öffnen

Verwende eine URL-Regel, wenn Links zu einer Website sich immer in Kiosk öffnen sollen.

1. Öffne **Einstellungen → Navigation**.
2. Klicke unter **URL-Regeln** auf **URL-Regeln verwalten…**.
3. Füge eine Regel für die Domain oder URL hinzu, die passen soll.
4. Wähle **Kiosk** als Ziel.

Links, auf die die Regel passt, öffnen sich jetzt in einem Kiosk-Fenster. Das eignet sich gut für Websites, die außerhalb deiner Spaces bleiben sollen, solange du die Seite nicht später doch dorthin bewegst.

## Profile wechseln

Das aktuelle Profil wird links in der Adressleiste angezeigt.

1. Klicke auf den Profilnamen.
2. Wähle im Menü ein anderes Profil.

Phi öffnet die aktuelle Seite erneut mit dem gewählten Profil. Das Konto, das du auf der Website siehst, kann sich dabei ändern, denn jedes Profil hat eigene Cookies und eigene angemeldete Sitzungen. Alles, was du auf der Seite noch nicht abgeschickt hast, etwa Text in einem Formular, kann beim Neuladen verloren gehen.

## Die Seite in einem Space öffnen

Das Bedienelement **Öffnen in [Space]** sitzt rechts in der Symbolleiste des Kiosk.

- Klicke auf den Hauptteil des Bedienelements oder drücke **⌘O**, um die Seite in den Space zu bewegen, der in der Symbolleiste angezeigt wird.
- Klicke auf den Pfeil oder drücke **⌘⇧O**, um das Menü zu öffnen und einen anderen Space auszuwählen.

Das sind die Standardkurzbefehle. Um sie zu ändern, öffne **Einstellungen → Tastaturkurzbefehle → Kiosk & Peek** und suche nach **Kiosk oder Peek im aktuellen Space öffnen** und **Kiosk-Menü „Öffnen in“ anzeigen**.

Die Seite wird zu einem regulären Tab im ausgewählten Space. Beim Bewegen in einen anderen Space wird die Seite möglicherweise neu geladen; schicke Eingaben also vorher ab oder sichere deine Arbeit.

## Festlegen, wann sich Kiosk öffnet

Öffne **Einstellungen → Navigation** und suche dort den Abschnitt **Kiosk**.

- **Externe Links in Kiosk öffnen** schickt Links aus Apps wie Mail und Nachrichten in eigene Kiosk-Fenster. Schalte es aus, um solche Links in einem regulären Phi-Fenster zu öffnen.
- **Kiosk öffnen, wenn Links mit gedrücktem ⌘⌥ angeklickt werden** lässt dich Befehlstaste und Wahltaste gedrückt halten, während du in Phi auf einen Link klickst. Schalte es aus, wenn diese Geste keinen Kiosk öffnen soll.

Diese Schalter entfernen nicht den Eintrag **In Kiosk öffnen** aus dem Kontextmenü eines Links.

## Inaktive Kiosk-Fenster automatisch archivieren {#automatically-archive-inactive-kiosk-windows}

Öffne **Einstellungen → Navigation → Kiosk** und wähle unter **Inaktive Kiosk-Fenster archivieren nach** eine Dauer von **1 Stunde**, **6 Stunden** oder **12 Stunden**. Die Voreinstellung ist **Aus**. Die Einstellung gilt für alle Profile, unabhängig von der [Archivierung von Tabs](/de/tab-management/#automatically-archive-inactive-tabs).

Die Frist beginnt, wenn du das Kiosk-Fenster verlässt. Solange es Audio wiedergibt, das Mikrofon oder die Kamera verwendet oder den Bildschirm teilt, bleibt es geöffnet. Ist das Fenster lange genug inaktiv, schließt Phi es und speichert die Seite im Verlauf des zugehörigen Profils.

Um die Seite wieder zu öffnen, öffne im selben Profil den Verlauf, wähle **Archiviert** und im Filtermenü **Kiosk**. Klicke mit der rechten Maustaste auf den Eintrag und wähle **Wiederherstellen**. Die Seite öffnet sich als normaler Tab in einem Space.

## Nächste Schritte

- [Spaces & Profile](/de/spaces/), wie Arbeitsbereiche und Browserdaten zusammenspielen.
- [Peek-Ansicht](/de/peek/), wie du einen Link als Vorschau ansiehst, ohne die Seite zu verlassen, die du gerade liest.
- [Inkognito-Spaces](/de/incognito/), wie du surfst, ohne Verlauf, Cookies oder Websitedaten zu behalten.
