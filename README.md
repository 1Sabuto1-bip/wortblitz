# Wortblitz – Lesetraining für Klasse 2 bis 4

Eine statische, datensparsame Web-App mit sieben Übungen:

- **Blitzwort:** 20 Wörter mit vier Schwierigkeitsstufen. Anzeigedauer und Auswahlmenge steigen von vier auf sechs Wörter.
- **Lesekette:** Zehn Wörter nacheinander aus jeweils zwölf Möglichkeiten erkennen. Ein Fehler setzt die Kette zurück; Fehlversuche werden ausgewertet.
- **Satzblitz:** Wörter nacheinander kurz sehen, wiedererkennen und fünf vollständige Sätze ordnen. Drei Stufen steuern die Satzlänge.
- **Richtig oder erfunden?:** Echte Wörter von lauttreuen Fantasiewörtern unterscheiden.
- **Silbenschwingen:** Unter zehn möglichst breit dargestellten Wörtern mit dem Finger alle Silbenbögen verbunden in einem Zug zeichnen. Die äußeren Enden dürfen versetzt sein; die inneren Hochpunkte müssen an der tatsächlichen Silbengrenze liegen (mit Toleranz innerhalb eines Buchstabens). Drei Stufen steuern die Wortlänge; alle Vokale werden blau markiert.
- **Anlaut-Geheimwort:** Bildsymbole drehen sich wie Spielautomatenwalzen und stoppen der Reihe nach. Nach dem lauten Lesen deckt das Kind die Lösung auf und bewertet sich selbst. Wählbar sind 3, 4 oder 5 Lautbilder; `au`, `ei`, `eu`, `sch` usw. belegen jeweils nur ein Feld. Es gibt 41 Wörter mit drei und jeweils 40 Wörter mit vier und fünf Lautbildern. Die Kinder-App wählt zehn davon pro Runde; an der Tafel erscheinen alle Wörter einer Länge ohne Wiederholung, bevor die Liste neu gemischt wird.
- **Schreiben:** Die vier eingescannten Karten D/d, C/c, B/b und P/p stehen als Vorlage bereit. Kinder fahren den großen Buchstaben mit dem Finger vom markierten Startpunkt aus in Zugreihenfolge nach. Erst nach drei richtigen vollständigen Schreibwegen hintereinander folgt die nächste Buchstabenform; ein Fehler beginnt die Dreierfolge neu. Die Erkennung prüft den Weg und seine Richtung mit einer fingerfreundlichen Toleranz. Die freie Schrift in Liniatur ist als nächster Ausbauschritt vorgesehen.

Auf der Startseite mit der Namenseingabe führt **Tafelversion** in einen eigenen Bereich ohne Kinderprofil. Dort ist zunächst **Anlaut-Geheimwort** verfügbar: besonders große Bildkarten, Auswahl von 3/4/5 Lautbildern, optionale Lösungsanzeige und beliebig viele weitere Wörter. Weitere Tafelspiele können später im selben Bereich ergänzt werden. Auch aus der Kinder-Startseite ist die Tafelversion erreichbar. Die Tafelrunde verändert weder Punkte noch Kinderstatistik.

In der Tafelversion kannst du unter **Anlaute auswählen** zwischen **Alle Anlaute** (Voreinstellung) und **Selbst auswählen** wechseln. Bei **Selbst auswählen** startest du mit einer leeren Auswahl und tippst die gewünschten Bildlaute an; ein Haken kennzeichnet jeden ausgewählten Laut. Die Auswahl zeigt nur Geheimwörter, deren sämtliche Lautbilder freigegeben sind. Die App zeigt vor dem Start die Anzahl passender Wörter und verhindert einen Start ohne passende Wörter. Auch die sich drehenden Bilder verwenden nur die ausgewählten Anlaute. Bei nur einem passenden Wort darf es sich in der nächsten Runde wiederholen. Die Auswahl gilt bis zum Neuladen der Seite; nach einem Neuladen sind wieder alle 34 Anlaute aktiv.

Die 34 verwendeten Lautbilder sind ausschließlich aus der zuletzt bereitgestellten Bildvorlage ausgeschnitten und für die Anzeige auf Tablets und an der Tafel vergrößert. **O** zeigt den Holzofen. Die Vorlage enthält keinen eindeutig passenden Gegenstand für **J**; der Schulranzen wird deshalb nicht als J-Bild angezeigt. Alle 50 Einzelmotive sind außerdem als separates ZIP verfügbar.

Zu Beginn gibt jedes Kind seinen Namen und seine Klassenstufe (2, 3 oder 4) ein. Alle Wortspiele greifen anschließend auf einen passenden Grundwortschatz und die zusätzlichen Wörter dieser Klassenstufe zu. Name, Klasse, Gesamtpunkte, Tagesfortschritt und Toneinstellung werden ausschließlich lokal im Browser des jeweiligen Tablets gespeichert. Der Reset-Knopf löscht nur dieses Kinderprofil; Adminzugang und gemeinsame Wortlisten bleiben erhalten. Eigene Wörter liegen nach Klassen getrennt in `words.json` und werden von allen Tablets regelmäßig neu geladen.

## Veröffentlichung mit GitHub Pages

1. Ein neues GitHub-Repository anlegen.
2. Alle Dateien aus diesem Ordner in das Repository hochladen.
3. Unter **Settings → Pages** bei **Source** „Deploy from a branch“ wählen.
4. Den Branch `main` und den Ordner `/ (root)` auswählen und speichern.
5. Den anschließend angezeigten GitHub-Pages-Link in Relution oder auf den iPads als WebLink hinterlegen.

Nach dem ersten vollständigen Laden werden die benötigten Dateien zwischengespeichert. Dadurch funktioniert die App anschließend auch bei einer unterbrochenen Internetverbindung.

Die Anlautsymbole stammen aus einer Buchvorlage. Vor einer öffentlichen Veröffentlichung der Bilddateien über GitHub Pages die Bildrechte für diesen Einsatz klären. Für den Betrieb muss der Ordner `anlaute/` mit hochgeladen werden.

Die Rubrik Schreiben verwendet die vier bereitgestellten Scans als kleine Referenzkarten. Der Ordner `writing-cards/` und die Datei `writing.js` müssen zusammen mit der App veröffentlicht werden.

## Geheimwörter direkt auf GitHub ergänzen

Das Lexikon liegt vollständig in `secret-words.csv` im Hauptordner des Repositories. Öffne diese Datei auf GitHub, klicke auf das Stiftsymbol **Edit this file**, ergänze unten eine Zeile und speichere mit **Commit changes**. Du musst dafür `app.js` nicht bearbeiten.

Jede Zeile hat drei Spalten, getrennt durch Semikolon: `Laute;Wort;Symbole`. Die Bildkürzel in der dritten Spalte werden mit Bindestrichen getrennt:

```csv
3;Haus;h-au-s
4;Schule;sch-u-l-e
5;Blume;b-l-u-m-e
```

Die Zahl bezeichnet die **Anzahl der Bilder**, nicht die Zahl der Buchstaben. `au`, `ei`, `eu`, `sch`, `ch`, `sp`, `st`, `qu`, `oe` (Ö) und `ue` (Ü) sind jeweils ein Bild. Erlaubt sind nur Kürzel, für die eine Bilddatei im Ordner `anlaute/` vorhanden ist. Ein Wort darf pro Länge nur einmal vorkommen; die aneinandergereihten Kürzel müssen genau seine Schreibweise ergeben. Leere Zeilen oder Zeilen, die mit `#` beginnen, werden ignoriert. Ungültige Zeilen überspringt die App; mindestens zehn gültige Wörter pro Länge müssen bleiben.

Nach dem Speichern braucht GitHub Pages üblicherweise kurz für die Veröffentlichung. Eine neue Kinder- oder Tafelrunde lädt die CSV neu. Läuft die App ohne Internet, wird die zuletzt zwischengespeicherte Liste genutzt. Das Admin-Wortlexikon `words.json` für die anderen Spiele bleibt unabhängig davon.

## Adminzugang einmalig einrichten

1. Bei GitHub unter **Settings → Developer settings → Personal access tokens → Fine-grained tokens** einen neuen Schlüssel erstellen.
2. Als Repository ausschließlich das Wortblitz-Repository auswählen.
3. Unter **Repository permissions** nur **Contents: Read and write** freigeben.
4. Die veröffentlichte Wortblitz-App auf dem Lehrergerät öffnen und oben auf das Schloss tippen.
5. GitHub-Benutzername, Repository, Branch `main`, Zugriffsschlüssel und eine eigene PIN eintragen.

Der Zugriffsschlüssel wird auf dem Lehrergerät mit der PIN verschlüsselt gespeichert. Er wird nicht in das Repository oder auf die Kindergeräte übertragen. Neue Wörter werden über den Adminbereich nach Klassenstufe in `words.json` gespeichert. GitHub Pages benötigt anschließend meist ungefähr ein bis zwei Minuten, bis die Änderung auf allen Tablets abrufbar ist. Die App prüft die gemeinsamen Wortlisten automatisch jede Minute.

## Wörter per CSV importieren

Im Adminbereich zuerst die Klassenstufe wählen und anschließend eine CSV-Datei hochladen. Zwei Formate werden unterstützt:

- Eine Spalte `Wort`: Alle Wörter werden der im Adminbereich gewählten Klasse zugeordnet.
- Zwei Spalten `Klasse;Wort`: Die Datei kann Wörter für Klasse 2, 3 und 4 gleichzeitig enthalten.

Eine passende Beispieldatei lässt sich im Adminbereich über **CSV-Vorlage** herunterladen. Komma, Semikolon und Tabulator werden als Trennzeichen erkannt. Doppelte Wörter und ungültige Zeilen werden übersprungen. Das bisherige Format mit `customWords` wird weiterhin gelesen und beim nächsten Speichern automatisch der Klasse 3 zugeordnet.

Wenn der Zugriffsschlüssel abläuft oder das Lehrergerät gewechselt wird, kann die Verbindung im Adminbereich neu eingerichtet werden. Die bereits gespeicherten Wörter bleiben dabei erhalten.
