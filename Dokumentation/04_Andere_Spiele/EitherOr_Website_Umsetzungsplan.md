# Umsetzungsplan: Either Or als Website

## Ziel

Eine browserbasierte Mehrspieler-Website für **Either Or (Entweder oder)**. Bis zu 24 Teilnehmende treten in einem gemeinsamen Spiel mit geheimen Entscheidungen, vier Minispielen und einem öffentlich sichtbaren Punktestand gegeneinander an. Die Website soll auf Desktop und Smartphone funktionieren und ohne Installation nutzbar sein.

Als technische Referenz dient [König und Bettler](https://mirko-kobolla.github.io/Kartenspiel-Knack/koenig-und-bettler/index.html). Dessen PeerJS-Ablauf ist grundsätzlich passend: Eine Person eröffnet einen Raum, die anderen treten mit einem Raum-Code bei, und der Host verwaltet den gemeinsamen Spielzustand.

## Was die Referenz technisch vormacht

- Die Website ist statisch auslieferbar und bindet PeerJS im Browser ein.
- Der Host erstellt einen Peer mit einer Raum-ID; beitretende Clients verbinden sich mit dieser ID.
- Nach dem Verbindungsaufbau melden Clients Name und Wiederverbindungs-Token (`HELLO`); der Host bestätigt die Teilnahme (`WELCOME`).
- Der Host ist autoritativ: Er prüft Aktionen, aktualisiert den Spielzustand und verteilt pro Client einen passenden Zustandsabzug (`STATE_SYNC`).
- Clients senden Aktionen an den Host, statt den gemeinsamen Punktestand selbst zu ändern.
- Die Referenz behandelt Verbindungsabbrüche, erneute Verbindungsversuche und einen Host-Wechsel. Für Either Or sollte Host-Wechsel zunächst als spätere Erweiterung eingeplant werden.

## Vorgeschlagene Architektur

### Unabhängigkeit von WaagenSpiel

Either Or soll ein eigenständig start- und spielbares Webprojekt im selben Repository sein, keine Erweiterung der bestehenden WaagenSpiel-Anwendung:

- Der Webclient liegt in einem eigenen Ordner, vorgeschlagen: `Web/EitherOr/`, mit eigenem Einstiegspunkt (`index.html`), Styles, Skripten und Ressourcen.
- Er wird weder in das WaagenSpiel-.NET-Projekt eingebunden noch benötigt er dessen Programmcode, Startprozess oder lokale Spieldaten. Änderungen an einem Spiel dürfen den Build oder Start des anderen nicht voraussetzen.
- Die Website wird unabhängig veröffentlicht. Bei aktiviertem GitHub Pages ist ein eigener Pfad wie `/WaagenSpiel/either-or/` möglich; alternativ kann sie separat gehostet werden. Die konkrete URL hängt von der Repository-Pages-Konfiguration ab.
- Beide Spiele können gleichzeitig in verschiedenen Tabs oder auf verschiedenen Geräten laufen. Ein Neustart oder Verbindungsabbruch in einem Spiel darf den Zustand des anderen nicht verändern.
- Browser-Speicher (z. B. Wiederbeitritt-Tokens) erhält eigene `either-or`-Schlüssel, getrennt von WaagenSpiel.

### PeerJS-Raum

- **Host-Spieler:** eröffnet den Raum, verwaltet Lobby und Spielablauf und ist während der Partie die maßgebliche Instanz für Regeln, Timer, Entscheidungen und Punkte.
- **Teilnehmende:** verbinden sich über einen kurzen Raum-Code und erhalten ausschließlich die für sie bestimmten geheimen Daten sowie den öffentlichen Spielstand.
- **Nachrichten:** versionierte, typisierte Either-Or-Nachrichten für Beitritt, Zustandsabgleich, Entscheidungen, Minispiel-Aktionen, Host-Steuerung und Fehler. Der Handshake kennzeichnet das Spiel und die Protokollversion; fremde oder inkompatible Nachrichten werden abgelehnt.
- **Raum-Code:** lesbarer, für Either Or reservierter Code (z. B. mit Präfix `EO-`), der auf eine eindeutige Peer-ID abgebildet wird. Kollisionen müssen erkannt und beim Erstellen erneut versucht werden.
- **Wiederbeitritt:** ein lokaler, zufälliger Spieler-Token ermöglicht die Zuordnung nach einem Reload oder kurzen Verbindungsabbruch. Der Host synchronisiert anschließend den aktuellen Zustand.
- **Spielerlimit:** maximal 24 Teilnehmende; Beitritt nach Spielstart ist standardmäßig gesperrt, außer es wird später eine klare Regel dafür festgelegt.

### Spielzustand und Geheimhaltung

Der Host verwaltet einen expliziten Phasenautomaten, zum Beispiel:

`LOBBY → REVEAL → DISCUSSION → CHOICE → RESOLUTION → MINIGAME → SCOREBOARD → FINAL`

Die tatsächlichen Phasen werden je nach Aufgabe ergänzt. Jede Aktion wird hostseitig im Host-Client geprüft (Spieler ist verbunden, richtige Phase, noch nicht abgegeben, Eingabe im erlaubten Format). Entscheidungen werden bis zum Abgabeschluss nur dem Host übermittelt und nicht an andere Spieler verteilt. Nach der Auflösung werden die dafür vorgesehenen Ergebnisse offengelegt.

Jeder Client erhält eine gefilterte Ansicht des Zustands:

- **Öffentlich:** Spielernamen, Verbindungsstatus, Phase, Timer, aufgedeckte Regeln, Punktestand und veröffentlichte Ergebnisse.
- **Privat:** eigene noch geheime Wahl, eigene individuelle Minispiel-Daten und gegebenenfalls dem Host vorbehaltene Konfiguration.
- **Nur Host:** nicht aufgedeckte Entscheidungen anderer Spieler und administrative Steuerungsmöglichkeiten.

PeerJS bietet in dieser Architektur keine vertrauenswürdige, unabhängige Spielinstanz: Der Host-Browser ist maßgeblich und könnte manipuliert werden. Für ein Freundes-/Partyspiel ohne Backend ist das einfach und entspricht der Referenz. Manipulationssichere Ranglisten oder ein dauerhaft verlässlicher Jackpot würden später einen zentralen Server erfordern.

### Frontend

- Lobby mit Raum-Code, Spielerübersicht, Verbindungsstatus und Startkontrolle.
- Spielansicht mit aktuell enthüllter Aufgabe, verbleibender Zeit, Eingabe und Abgabestatus.
- Öffentlicher Punktestand, der nach jeder Punkteänderung aktualisiert wird.
- Host-Steuerung zum Starten, Phasenfortschritt und Auflösen; Aktionen mit Auswirkungen auf die ganze Gruppe nur mit deutlicher Bestätigung.
- Responsive Darstellung, Tastaturbedienbarkeit, verständliche Status- und Fehlermeldungen.
- Regeln/Spielhilfe als jederzeit erreichbarer Bereich.

## Fachliche Module

1. **Lobby und Spielerverwaltung:** Raum erstellen/beitreten, Namen, 24er-Limit, Verbindungsstatus, Start.
2. **Entscheidungs-Engine:** Regeln einer Entscheidung enthüllen, Timer starten, geheime Wahl annehmen, Abgaben zählen und Ergebnis regelbasiert auflösen.
3. **Punkte-Engine:** Änderungen zentral berechnen und protokollieren; Punktestand öffentlich anzeigen. Regeln wie „nicht unter 0“ müssen als Spielerzustand bzw. aktiver Vorteil berücksichtigt werden.
4. **Minispiele:** jedes Minispiel als eigenes Modul mit klar definierten Eingaben, Phasen, Timer, Wertung und Abbruch-/Gleichstandsregeln.
5. **Spielhistorie und Abschluss:** Ereignisprotokoll, finale Rangliste und später festzulegende Belohnungen.

## Vorgehen in Etappen

### Etappe 0 – Regeln festlegen (vor der vollständigen Implementierung)

Die aktuelle Regeldatei beschreibt 10 Entscheidungen, enthält aber bisher nur Entscheidungen 1–7. Zusätzlich sind einzelne Schwellenwerte und Verweise nicht durchgehend einheitlich. Vor der Programmierung der betroffenen Auflösungen sollten folgende Punkte entschieden und in einer konsistenten Regelübersicht festgehalten werden:

- Entscheidungen 8–10 und die endgültige Reihenfolge aller 10 Entscheidungen und vier Minispiele.
- Preisgeld-Mission: Die aktuelle detaillierte Regel nennt mindestens 13 von 24 für Gemeinwohl; ältere Formulierungen nennen andere Schwellen. Außerdem sind Preisgeld-Token, Top-5-Gewinn und Auszahlung an Eigeninteresse-Spieler eindeutig abzugrenzen.
- Entscheidung 2/3: Team- oder Einzelmodus wird vor Count the Rectangles gewählt; nach dem Spiel folgt die Punkteverteilung. Frühere Textstellen verweisen teils auf andere Entscheidungsnummern.
- Count the Rectangles: Bildung der 3er-Teams, Kapitänsbestimmung, Umgang mit nicht durch drei teilbarer Spielerzahl und genaue Verteilung der +7/-4 Punkte.
- Count the Cubes: Was passiert mit der letzten Person, wenn das Spiel endet, sobald Platz 23 richtig geantwortet hat? Wie werden Nichtantworten und Gleichstände gewertet?
- Rechenturm: verfügbare Bausteine und Zielzahl, Rechenreihenfolge, Turmhöhe, Bietgleichstände, Ausführungszeit und Ende der Runde.
- Memory Poker: Dauer der Merkphase und Auswahlzeit, Poker-Hand-Rangfolge inklusive Gleichständen, genaue Duellreihenfolge, Ausscheiden und Spielende sowie Wechsel-/Herausforderungsregeln.
- Entscheidung 6/7: genaue Zeitbasis und Effekt, wenn der gewählte Modus die nötige Mehrheit verfehlt oder beide Schwellen erreicht werden.
- Bedeutung von „Piece“, Wohnbereich/Gefängnis und die konkrete finale Belohnungs- und Ausscheidungslogik.

Solange eine Regel offen ist, sollte sie im Datenmodell konfigurierbar bzw. in der Oberfläche als nicht implementiert gekennzeichnet sein – nicht stillschweigend durch eine angenommene Regel ersetzt werden.

### Etappe 1 – Projektgerüst und PeerJS-Lobby

- Eigenständiges statisches Webprojekt unter `Web/EitherOr/` mit eigenem Einstiegspunkt und klar getrennten Bereichen für Oberfläche, Spielzustand, Peer-Kommunikation und Minispiele anlegen.
- PeerJS-Raum erstellen und per Code beitreten lassen.
- Host- und Client-Verbindung, Spielerlimit, Reconnect-Token, Wiederverbindung und gefilterten Zustandsabgleich umsetzen.
- Verbindungsstatus sichtbar machen und verständliche Fehlerfälle für ungültigen Code, volle Lobby und fehlendes PeerJS behandeln.

**Abnahme:** Bis zu 24 Browser können derselben Lobby beitreten; Reload eines Teilnehmenden führt nach Wiederverbindung zum richtigen Spieler und zum aktuellen Lobby-Zustand. Either Or startet unabhängig vom WaagenSpiel-Projekt und nutzt eigene Raum- und Browser-Speicher-Namespaces.

### Etappe 2 – Gemeinsamer Spielablauf

- Phasenautomaten und Host-Steuerung implementieren.
- Eine erste Entscheidung vollständig abbilden: Regeln enthüllen, geheime Wahl abgeben, Abgabeschluss, Auflösung und Punkteveröffentlichung.
- Punktelogik, Rundung/Gleichstände und Ereignisprotokoll mit Tests absichern.
- Lobby-Start und Abbruch/Wiederaufnahme durch Verbindungsverlust definieren.

**Abnahme:** Alle Clients sehen denselben öffentlichen Zustand; kein Client kann direkt den Punktestand oder die Wahl eines anderen Spielers ändern bzw. einsehen.

### Etappe 3 – Entscheidungen und Abstimmungen

- Alle zehn Entscheidungen als datengetriebene Regeln modellieren, sobald Etappe 0 abgeschlossen ist.
- Unterschiedliche Gruppenentscheidungen und Mehrheitsbedingungen unterstützen.
- Wahlen bis zur gemeinsamen Auflösung geheim halten; Abgaben, Enthüllung und Ergebnis nachvollziehbar darstellen.
- Schutz gegen doppelte, verspätete oder phasenfremde Abgaben testen.

### Etappe 4 – Minispiele einzeln ergänzen

In dieser Reihenfolge jeweils ein Minispiel samt eigenen Tests und UI integrieren:

1. **Count the Cubes:** Anzeige der Würfelstruktur, Zahleneingabe, 20-Sekunden-Sperre bei falscher Antwort und Geschwindigkeitsrang.
2. **Count the Rectangles:** Gitterrunden, parallele Antworten, Sperre nach falscher Antwort, zweimaliger Rundensieg, Team-/Einzelwertung und Entscheidungs-3-Auflösung.
3. **Rechenturm:** Gebotsphase, Gleichstandsregel, Bau-/Zeitphase, Ergebnisprüfung und Punktestand bis zum Ziel von vier Punkten.
4. **Memory Poker:** 4×4-Merkfeld, verdeckte Auswahl, Gemeinschaftskarten, Pokerwertung und die festgelegte Ausscheidungs-/Duellstruktur.

**Abnahme:** Jede Phase lässt sich mit mehreren Test-Clients durchspielen; Punkte und nächste Phase bleiben nach Wiederverbindung konsistent.

### Etappe 5 – Abschluss, Qualität und Veröffentlichung

- Finale Rangliste und bestätigte Belohnungsregeln implementieren.
- Mobile Bedienung, Barrierefreiheit, Lade-/Offline-Zustände und PeerJS-Fehlermeldungen prüfen.
- Tests für Regel- und Grenzfälle sowie Mehrspieler-Durchläufe mit bis zu 24 Verbindungen durchführen.
- Statische Veröffentlichung (zum Beispiel als eigener Pfad auf GitHub Pages) einrichten, ohne die bestehende WaagenSpiel-Anwendung oder deren Veröffentlichung zu ersetzen; PeerJS-Verbindungen in der veröffentlichten Umgebung testen.
- Beide Spiele unabhängig starten und gleichzeitig in getrennten Tabs testen; sicherstellen, dass Räume, Nachrichten und gespeicherte Spielzustände nicht vermischt werden.
- Hosting-Ausfall, Host-Reload und vollständigen Host-Verlust dokumentieren; Host-Übergabe nur ergänzen, wenn der Spielzustand sicher und vollständig übertragen werden kann.

## Teststrategie

- **Unit-Tests:** Mehrheitsentscheidungen, Punktänderungen, Mindestpunktzahl, Pokerwertung, Rectangle-Zählung, Teamaufteilung und Phasenübergänge.
- **Protokolltests:** ungültige Nachrichten, doppelte Eingaben, falsche Phase, wiederholte Verbindungen und ungültige Spieler-IDs.
- **Mehrspieler-Tests:** Lobby mit mehreren Browsern, geheime Entscheidungen, gleichzeitige Eingaben, Disconnect/Reconnect und Zustandsabgleich.
- **Manuelle Abnahme:** ein vollständiges Spiel mit 24 Teilnehmenden bzw. simulierten Clients sowie mobile Ansicht.

## Voraussichtliche MVP-Grenze

Ein sinnvoller erster spielbarer Stand umfasst eine PeerJS-Lobby, 24 Teilnehmende, Wiederbeitritt, Host-gesteuerte Phasen, Punktestand und mindestens eine vollständige geheime Entscheidung. Danach folgen die restlichen Entscheidungen und Minispiele schrittweise. Die finale Belohnungsmechanik, nicht dokumentierte Entscheidungen und Host-Migration sollten erst nach Klärung ihrer Regeln bzw. Verlässlichkeit eingebaut werden.
