# Änderungen

## 0.1.7

- Bei Firmware 1.31 bis 1.99 bleiben nur Lesefunktionen verfügbar. Zahlenfelder und Stoßchlorung setzen Firmware 2.00 oder neuer voraus. Der Client prüft die Version vor jedem Schreibbefehl.

## 0.1.6

- Alle elf Hysteresewerte bleiben lesbar. Ihre Schreibfelder entfallen, bis die Skalierung über die Messbereiche belegt ist. 34 Zahlenfelder und der Start/Stopp-Button für Stoßchlorung bleiben verfügbar.
- Hardwaretest mit Integration v0.1.5 und Firmware v2.06 im Prüfbericht und in der README dokumentiert.
- Gradzeichen werden in den Einheiten aller Messkanäle korrigiert, auch bei Grenzwerten und Einheitensensoren.
- Entitätsnamen, Betriebsarten und Fehlermeldungen folgen der HA-Systemsprache. Deutsch, Englisch, Französisch und Japanisch sind verfügbar.
- Das README zeigt das Logo mit 128 × 128 Pixeln.

## 0.1.5

- Vollständige funktionale R-/RW-Tabelle der v2-Anleitung ergänzt, einschließlich Gesamtchlor, Leitfähigkeit, Flockung, Analogeingängen und Alarm 5–8.
- 45 Number-Bedienelemente für dokumentierte RW-FLOATs sowie Stoßchlorung Start/Stopp als Button.
- FC16/FC06 mit Register-Whitelist, frischer Grenzprüfung, Rücklesen, Schreibsperre, Schutz gegen unveränderte Werte und ohne automatische Wiederholung.
- Hysterese in Geräteeinheiten, ohne angenommene Umrechnung variabler Anzeigedigits; dokumentierte Validierungsgrenze.
- Messwertadressen und FLOAT-Reihenfolge gegenüber 0.1.4 anhand der Anleitung korrigiert; Einheiten werden vom Gerät gelesen.
- Alle vier Betriebsarten, fünf Fehlercodes und rohe Statuswörter; optionale Register können separat nicht verfügbar sein.
- Einrichtung weiterhin nur mit IP-Adresse. 41 Protokolltests und erweiterte HA-Tests.
- Vollständige Registerübersicht in REGISTERS.md; keine Schreibtests an einer echten Anlage.

## 0.1.4

- Einrichtung und Neukonfiguration fragen ausschließlich die IP-Adresse ab.
- Leseprofil aus dem bestehenden Node-RED-Flow für Firmware V2.06 übernommen.
- Unterschiedliche Adressierung und Byte-Reihenfolgen je Registergruppe berücksichtigt.
- Frei einstellbare Systemnamen wie „Pool“ zugelassen.
- Sollwerte, Dosierleistungen, Reglerparameter, Grenzwerte, Eingänge, Alarme,
  Relaiszustände, Betriebsart, Fehler und Geräteinformationen als Sensoren ergänzt.
- Vorhandene Einträge auf das feste Profil migriert; gespeicherte IP bleibt erhalten.
- 27 Protokolltests und zusätzliche Home-Assistant-Tests für Formular und Plattformen.
- Gerätezeit ohne anlagenspezifischen +10-Stunden-Aufschlag; Relaisintervall 10 Sekunden.

## 0.1.3

- Evoqua-Logo für die Anzeige der Integration hinzugefügt.
- Offizielle Prüfungen mit HACS und Home Assistant hassfest ergänzt.
- Metadaten für die Aufnahme in den Marketplace-Katalog vorbereitet.

## 0.1.2

- Erstveröffentlichung auf GitHub mit Konfiguration über IP-Adresse.
- Ausschließlich lesende Modbus-TCP-Auslesung der ausgewählten Messkanäle.
- Deutsche und englische Übersetzungen sowie Diagnoseprogramm.
- 17 Protokolltests unter Python 3.13 und 3.14 bestanden.
