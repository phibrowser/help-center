---
description: "Erfahre, wo Phi Browser deine Daten speichert, was es nicht erhebt, wie Erinnerungen und die Cloud-KI-Verarbeitung funktionieren, was Nutzungsstatistiken enthalten und wie du KI-Daten kontrollierst oder löschst."
---

# Datenschutz & deine Daten

Phi ist um eine Local-first-Architektur herum gebaut. Die Idee ist einfach: Phi kann dich gut kennen, ohne dass dein persönlicher Kontext zum Eigentum einer Cloud wird.

## Wo deine Daten liegen

Was Phi sich über dich merkt, deine [Erinnerungen](/de/memory/), wird lokal auf deinem Gerät gespeichert. Sie entstehen dort, während du surfst, und sollen bei dir bleiben, unter deiner Kontrolle.

## Was Phi nicht erhebt

Phi erhebt niemals:

- deine Erinnerungsdaten,
- deine KI-Interaktionen,
- deinen Browsing-Kontext.

Phi verkauft keine aus deinem Surfen abgeleiteten Daten und verwendet weder deine Erinnerungen noch deinen Browsing-Kontext oder deine KI-Interaktionen, um Modelle zu trainieren.

Eine Feinheit, die man kennen sollte: Zur Verarbeitung von Aufgaben können große Sprachmodelle von Anbietern wie Anthropic, OpenAI, Google oder SpaceXAI zum Einsatz kommen. Wenn du **Phi Cloud** verwendest, wird der Inhalt, den eine Anfrage zu ihrer Beantwortung braucht, an den Anbieter des Modells gesendet, das Phi Cloud nutzt, denn nur so kann ein Modell sie beantworten. Er passiert uns, ohne gespeichert zu werden, kommt unter unserem Konto an statt unter deinem und wird nie für Training verwendet. Mit [Private KI](/de/private-ai/) verlässt eine Aufgabe, die du auf ein Modell auf deinem Mac verlegst, deinen Mac gar nicht erst, und eine Aufgabe, die du einem eigenen KI-Anbieter gibst, geht an diesen Anbieter statt an Phi Cloud. Deine persönlichen Erinnerungen bleiben in beiden Fällen lokal und werden nie als Eigentum einer Cloud behandelt.

## Was Phi sendet {#what-phi-does-send}

Local-first heißt nicht stumm, und du sollst das hier lesen können, statt es in einem Netzwerkprotokoll zu entdecken.

- **Eine kleine anonyme Zählung, immer aktiv.** Phi zählt, wie viele Installationen es als Standardbrowser festgelegt haben, Spaces verwenden, Profile verwenden, und dass ein Absturz passiert ist. Nur Zählwerte, ohne etwas daran, das auf dich zurückweist.
- **Detaillierte Statistiken und Absturzberichte, solange der Schalter eingeschaltet ist.** Die Einstellung heißt **Hilf mit, die Funktionen und die Leistung von Phi zu verbessern** in den Einstellungen. Solange sie eingeschaltet ist, sendet Phi detaillierte Nutzungsstatistiken und Absturzberichte, die deine Kontokennung tragen, während du angemeldet bist. Schaltest du sie aus, wird beides nicht gesendet; nur die anonymen Zählungen oben laufen weiter.
- **Deine synchronisierten Daten, nur wenn du die Synchronisierung einrichtest.** Spaces, Lesezeichen, angeheftete Tabs, URL-Regeln, unterstützte Einstellungen und der Browserverlauf jedes Profils werden auf unseren Synchronisierungsdienst hochgeladen, damit deine anderen Macs sie abrufen können. Zuvor werden sie auf deinem Mac verschlüsselt, mit Schlüsseln, die nur deine Macs besitzen, sodass der Dienst Kopien speichert, die er nicht lesen kann. Wählst du beim Einrichten eines Mac **Daten deines Accounts verwenden**, löscht Phi zuerst die eigenen Phi-Daten dieses Mac und ersetzt sie durch die deines Kontos. Siehe [Synchronisierung](/de/sync/).

Absturzberichte gehen an Sentry und werden 90 Tage aufbewahrt. Ein Absturzbericht kann einen Speicherauszug des abgestürzten Prozesses enthalten, und darin können beiläufig Fragmente von Seiteninhalten oder von dir getipptem Text stecken. Wenn du das nicht senden möchtest, schalte den Schalter aus.

Es gibt keine Einstellung, die die anonyme Grundzählung abschaltet. Wenn du einen Browser willst, der gar nichts sendet, baue den Open-Source-Client selbst aus dem Quellcode.

Die [Datenschutzerklärung](https://phibrowser.com/privacy/) ist die vollständige und maßgebliche Fassung von alledem.

Du kannst außerdem eingrenzen, was deinen Mac überhaupt verlässt. Mit [Private KI](/de/private-ai/) laufen manche dieser Aufgaben vollständig auf deinem eigenen Rechner und brauchen deshalb von vornherein kein Cloud-Modell. Standardmäßig weicht eine Aufgabe, deren lokale Quelle nicht mehr antwortet, vorübergehend auf Phi Cloud aus. Soll sie stattdessen pausieren, wähle das unter [Wenn eine lokale Quelle nicht verfügbar ist](/de/private-ai/#when-a-local-source-is-unavailable).

## Nutzungsstatistiken {#usage-statistics}

Phi hat einen Telemetrie-Schalter: **Hilf mit, die Funktionen und die Leistung von Phi zu verbessern**. In den meisten Regionen ist das zugehörige Kontrollkästchen beim Einrichten von Phi bereits aktiviert. Liegt deine Region in Europa oder kann Phi deine Region nicht erkennen, ist es zunächst nicht aktiviert. Solange der Schalter eingeschaltet ist, sendet Phi detaillierte Nutzungsstatistiken und Absturzberichte an Phinomenon. Die oben beschriebenen kleinen anonymen Zählungen laufen in jedem Fall weiter.

Die Statistiken betreffen den Browser selbst: welche Funktionen genutzt werden und wie die App läuft. Sie enthalten nie die von dir besuchten Seiten, deren Inhalte, deine Erinnerungen oder deine KI-Konversationen.

Die anonymen Zählungen tragen keinerlei Kennung. Bei detaillierten Statistiken und Absturzberichten ist das anders: Während du angemeldet bist, tragen sie deine Kontokennung und lassen sich deshalb deinem Konto zuordnen. Schaltest du den Schalter aus, endet beides; nur die anonymen Zählungen laufen weiter.

Um die Einstellung zu ändern, öffne `phi://settings` und sieh im Abschnitt **Phi und ich** nach, direkt unter deiner Kontozeile. Legst du den Schalter um, erscheint daneben die Taste **Neu starten**, und die neue Wahl greift, sobald Phi neu gestartet ist.

## Die Kontrolle behalten

Erinnerungen sind keine Blackbox. Du kannst direkt in Phi **ansehen, verwalten und löschen**, was Phi sich merkt.

### Konto und Daten löschen

Das erledigst du selbst, in der App: **Einstellungen → Erweitert → Weitere Browsereinstellungen → dein Name unter „Phi und ich“ → Konto und Daten löschen**. Dabei werden das Konto und die damit gespeicherten Daten entfernt, auf deinem Mac und auf unseren Servern, und das lässt sich nicht rückgängig machen. Du musst niemandem eine E-Mail schreiben, um vergessen zu werden.

Hast du Phi bereits deinstalliert, installiere es erneut und melde dich mit demselben Konto an, um zu dieser Taste zu gelangen. Deinstallieren entfernt, was auf deinem Mac lag, schließt aber nicht das Konto. Wenn du dich nie angemeldet hast, gibt es kein Konto und auf unserer Seite nichts zu löschen.

### KI ausschalten {#turning-ai-off}

Wenn du einen schlichten Browser willst, kannst du alle KI-Funktionen unter **Einstellungen → Phi & KI** deaktivieren. Wird die KI ausgeschaltet, werden deine KI-Konversationen geschlossen und alle externen Datenverbindungen (External Data Connectors) getrennt.

Deine Erinnerungen werden durch diesen Schalter nicht gelöscht und bleiben auf deinem Gerät. Willst du auch löschen, was Phi sich merkt, verwende die Löschoption auf der Seite „Erinnerungen“; diese Löschung ist endgültig und lässt sich nicht rückgängig machen.

## Privat surfen

Für Sitzungen, die auch auf deinem Mac nichts hinterlassen sollen, öffne einen [Inkognito-Space](/de/incognito/) über das Menü **Ablage**. Verlauf, Cookies und Websitedaten liegen nur im Arbeitsspeicher, KI-Funktionen bleiben komplett außen vor, und mit dem Schließen wird die Sitzung zerstört.

## Open Source

Phis macOS-Client ist Open Source unter Apache-2.0, sein Verhalten lässt sich also überprüfen, statt rein auf Vertrauen zu beruhen. Um genau zu sein, was das abdeckt: Offen ist der Client, den wir schreiben, und er bettet eine Chromium-Engine ein, die als vorgefertigtes Framework ausgeliefert wird. Chromium ist selbst ein Open-Source-Projekt, aber unseren Client zu lesen ist nicht dasselbe, wie jede Zeile gelesen zu haben, die auf deinem Mac läuft.
