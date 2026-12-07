# BoardLab – Leiterplatten ansehen, prüfen, entwerfen und bestellen

BoardLab ist eine Windows-Anwendung für Leiterplatten: KiCad-, Altium- und EasyEDA-Platinen öffnen, in 3D ansehen, prüfen, simulieren, selbst entwerfen und fertig zum Bestellen machen – mit einem Assistenten, der auf Wunsch ganz offline auf deinem Rechner läuft.

Dieses Repository enthält **nur die Installer und die Änderungsliste**. Installierte BoardLab-Anwendungen finden neue Versionen hier von selbst.

## Herunterladen und installieren

1. Unter **[Releases](../../releases/latest)** die Datei `BoardLab-Setup-<Version>.exe` laden.
2. Doppelklick. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“, weil der Installer nicht signiert ist: **Weitere Informationen → Trotzdem ausführen**.
3. Fertig. Ab jetzt meldet BoardLab beim Start, wenn es eine neue Version gibt, zeigt die Änderungen und installiert sie auf Wunsch mit einem Klick.

![Update-Fenster mit Änderungen der neuen Version](bilder/update-offer.jpg)

## Was BoardLab kann

| Platine öffnen und ansehen | Layout bearbeiten |
|---|---|
| ![Startbildschirm](bilder/start.jpg) | ![Layout-Editor](bilder/layout.jpg) |

| Schaltplan | Verlegen und Prüfen |
|---|---|
| ![Schaltplan-Editor](bilder/schematic.jpg) | ![Leiterbahnen verlegen](bilder/route.jpg) |

- **Öffnen:** KiCad (`.kicad_pcb`), Altium (`.PcbDoc`), EasyEDA Standard und Pro, eigene `.boardlab`-Projekte. Speichern auch als KiCad-Platine.
- **Ansehen:** 3D mit echten Bauteilen, Ober- und Unterseite, Lagen einzeln.
- **Entwerfen:** Schaltplan mit fertigen Bausteinen, Layout mit Leiterbahnen nur in 0°/45°/90°, Autorouter, Netzklassen und Regeln.
- **Prüfen und Simulieren:** Regelprüfung (DRC), Entwurfsprüfung, Strom, Thermik, EMV-Hinweise, Messen – jeder Befund mit einem Klick an der Stelle.
- **Bestellen:** Gerber, Bohrdaten, Prüfnetzliste (IPC-D-356A), Gerber-Jobdatei, Stückliste und Bestückungsliste für JLCPCB – alles nach dem Erzeugen gegen das Layout gegengeprüft.

![Bestellampel mit Preis und Verfügbarkeit](bilder/order.jpg)

## Assistent – mit Claude oder ganz offline

| Wissen und Anlernen | Gegliederte Antwort auf eine Entscheidungsfrage |
|---|---|
| ![Wissen des Assistenten](bilder/assistant-wissen.jpg) | ![Antwort mit Empfehlung, Warum, Alternativen](bilder/assistant-wissen-chat.jpg) |

- Sag in Worten, was gebaut oder geprüft werden soll – der Assistent arbeitet direkt am offenen Projekt, jede Änderung lässt sich mit Strg+Z zurücknehmen.
- **Claude** über ein bestehendes Claude-Abo (ohne API-Schlüssel), oder **lokal** mit einem freien Modell auf deinem Rechner: ohne Internet, ohne Kosten. BoardLab prüft die Grafikkarte und richtet alles mit einem Klick ein – auch auf kleineren Karten (z. B. 6 GB: Qwen3 4B).
- **Fachwissen:** 24 Themen zu Bauteilen, Schaltungen, Layout, EMV, Thermik und Fertigung, dazu eigene Unterlagen (PDF-Datenblätter) und Korrekturen. Das lokale Modell lässt sich kurz, gründlich oder im Dauerlauf anlernen; das Gelernte übersteht Updates.

![Lokale KI einrichten: Rechner prüfen, Modell vorschlagen](bilder/assistant-local.jpg)

## Hinweise

- Läuft unter Windows 10/11 (64 Bit).
- Projekte und Einstellungen bleiben auf deinem Rechner. Mit lokaler KI verlässt nichts den Rechner.
- Quellcode, Anleitung zum Bauen und Stand der Entwicklung: [aknodebugs/BoardLab](https://github.com/aknodebugs/BoardLab). Fragen und Fehler bitte dort als [Issue](https://github.com/aknodebugs/BoardLab/issues).
- Lizenz: © 2026 aknodebugs, alle Rechte vorbehalten; Installieren, Ausprobieren und Begutachten (auch in Lehre und Prüfung) sind erlaubt – Einzelheiten in der [LICENSE](https://github.com/aknodebugs/BoardLab/blob/main/LICENSE). Der Installer enthält einen Auszug der KiCad-Bibliotheken (CC-BY-SA 4.0 mit Ausnahme) und die Lizenzen der gebündelten Open-Source-Pakete.
