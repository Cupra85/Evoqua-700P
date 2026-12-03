# Prüfbericht

## Version 0.1.6

45 Protokolltests liefen lokal mit simuliertem Modbus-Transport erfolgreich.
Der Schreibtest prüft alle 34 freigegebenen FLOAT-Adressen. Ein separater
Regressionstest liest alle elf Hysteresewerte und bestätigt für jeden, dass ein
Schreibaufruf bereits vor dem Verbindungsaufbau abgewiesen wird. Die Prüfung
der Metadaten und der Übersetzungen sowie die Python-Syntaxprüfung waren erfolgreich.
Die Home-Assistant- und GitHub-Actions-Ergebnisse unten gehören zu v0.1.5.

## Version 0.1.5

## Lokale Prüfungen

- 41 Protokolltests mit fragmentierten simulierten Datenströmen bestanden.
- Unabhängige Registerfixtures nach Evoqua v2-Anleitung, Abschnitt 4.6.
- Alle 45 RW-FLOAT-Adressen und exakte FC16-Nutzdaten geprüft.
- FC06 Start/Stopp, Erhalt anderer Funktionsbits, Schutz gegen gesetztes Befehlsbit.
- Frische Bereiche/Grenzwertpaare, ungültige Werte, NaN/Infinity, identische Zahlen,
  Schreibabstand und Verbindungsfreigabe geprüft.
- Abweichendes Rücklesen, falsches Echo, Modbus-Ausnahme, Timeout und Verlust der
  Bestätigung nach wirksamem Schreiben: kein automatischer Wiederholversuch.
- Abfragen senden ausschließlich FC03, auch nach einem Schreibfehler.
- Optionale Register, zusätzliche Kanäle, Alarme 5–8, Betriebsarten und Fehlercodes.
- JSON, Übersetzungsabdeckung, Kompilierung und IP-only-Formulare bestanden.

## GitHub-Prüfungen

Bestanden: 41 TCP-Protokolltests jeweils unter Python 3.13/3.14 sowie 12 Tests
mit Home Assistant 2026.11.3, Python 3.14.10 und simulierten Gerätedaten.
Die HA-Tests prüfen die vier Plattformen,
IP-only-Formulare, Migration, explizite Number-/Button-Bedienung und Fehlerweitergabe.
HACS und hassfest prüfen Paket und Metadaten ohne ausgeschaltete Prüfungen.
[Erfolgreicher Testlauf](https://github.com/Cupra85/Evoqua-700P/actions/runs/45688159362).
[HA-Testprotokoll](https://github.com/Cupra85/Evoqua-700P/actions/runs/45688159362/job/139466178189).
[Erfolgreiche HACS-/hassfest-Prüfung](https://github.com/Cupra85/Evoqua-700P/actions/runs/45688159331).

## Herkunft und Grenzen

Referenz: Evoqua Originalbetriebsanleitung ab Version 2.00, Ausgabe 11-0620,
WT.050.810.010.DD.IM.0620, Abschnitt 4.6, Seiten 30–37.
FLOAT-/Textreihenfolge zusätzlich anhand der Herstellerdiagramme in der englischen
Anleitung WT.050.810.010.DE.IM.0718, Seiten 47–48 abgeglichen.
Die vorhandenen Node-RED-Verbindungsparameter bestimmen Port, Unit-ID und Timeout.
Private IPs und vollständige Workflows sind nicht Teil des öffentlichen Projekts.

0.1.5 korrigiert die Messwertabfragen aus dem ursprünglichen Flow gemäß Anleitung:
einbasierte Handbuchregister und CDAB statt des um ein Register verschobenen ABCD.
Die Softwaretests prüfen diese Zuordnung mit simulierten Rohregistern.

Separater Betreibertest am Evoqua 700P mit Firmware v2.06 und Integration v0.1.5:
Geänderte Sollwerte, Xp/Tn und Alarmgrenzen waren am Gerätedisplay sichtbar.
Bei der Hysterese stimmten Schreibwert, Geräteanzeige und Rücklesewert in HA
überein (jeweils 0,2). Messkanal, Einheit und konfigurierter Messbereich wurden
nicht angegeben. Der Betreiber bestätigte auch die Funktion des Stoßchlorungsbefehls.

Die exakte Umrechnung der Hysteresegrenze 1–25 Anzeigedigits ist bei variablen
Messbereichen nicht per Modbus beschrieben. Roh-FLOAT in Geräteeinheit, positive
Spannenprüfung und exaktes Rücklesen; konkrete Digitgrenze am Gerät prüfen.
Der Start/Stopp-Befehl bestätigt nur den Modbus-Empfang, nicht den Prozessstart.
Iststatus und Geräteschutzfunktionen bleiben maßgeblich.
