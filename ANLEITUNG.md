# Wechsel für Codex

**Beta 0.1.0 · Windows 11 und Ubuntu 24.04 auf x86-64**

Wechsel überträgt den letzten lokalen Codex-Stand zwischen zwei eigenen Installationen über eine gemeinsame Datenpartition oder einen externen Datenträger. Du arbeitest mit jeweils einem System. Die App braucht weder einen separaten Server noch ein Cloud-Konto. Für Codex gelten weiterhin die jeweiligen Anmelde- und Netzwerkvoraussetzungen.

Die [Kurzanleitung](START.txt) enthält alle Schritte zum Einrichten und Wechseln. Das Programm ist ein unabhängiges Community-Projekt. Das interne Codex-Datenformat kann sich ändern. Die Beta ist für Tests mit gesicherten Profilen gedacht.

## Vor dem Start

- Sichere beide lokalen Profile bei vollständig beendetem Codex ausserhalb der gemeinsamen Ablage. Lege getrennte Kopien an und behalte diese, bis du Hin- und Rückweg geprüft hast.
- Verwende dieselbe Codex-Version und dasselbe Konto auf beiden Seiten. Anmeldedaten gibst du ausschliesslich in Codex ein. Die App gleicht Konten nicht ab.
- Das erste System braucht einen lokalen Verlauf. Auf dem zweiten System dürfen noch keine eigenen Chats vorhanden sein. Der erste Import kann die lokale Projektliste und die Eingabehistorie ersetzen.
- Wähle einen beständig erreichbaren lokalen Ordner. Binde das Laufwerk vor dem Start von Wechsel ein. Für Dual Boot beide Systeme vollständig herunterfahren oder neu starten. Lass den Datenträger bei einer Warnung zum Dateisystem unangetastet. Erzwinge keinen Schreibzugriff.
- Vermeide parallele Nutzung, Netzwerkfreigaben, Cloud- und Spiegelordner. Verwende keine zweite Profilautomatik für dasselbe Profil.
- Auf dem gemeinsamen Laufwerk Platz für zwei Generationen und auf beiden Systemlaufwerken für Entpacken und Sicherungen einplanen. Ältere lokale Sicherungen bleiben erhalten. Den freien Platz regelmässig kontrollieren.

## Was wird übertragen?

| Bereich | Verhalten |
| --- | --- |
| Lokale Codex-Chats | Sitzungen, Archiv, komprimierte Verläufe, Unteraufgaben, Index, vorhandene Verlaufs- und Metadatenbanken, Ziele |
| Begleitdateien | Anhänge, generierte Bilder, Visualisierungen und gespeicherte Änderungsstände in bekannten Profilordnern |
| Oberfläche | Lokale Projektliste, lokale Projektzuordnung und gespeicherte Eingabehistorie, sofern das erkannte Format vorliegt |
| Optionale Inhalte | Persönliche Skills, AGENTS-Dateien, Erinnerungen, Pets und ausgewählte Modell- und Speichereinstellungen. Die Auswahl gilt für beide Seiten. |
| Bleibt lokal | Anmeldung, Profil-Stammdatei `auth.json`, Plugins, System-Skills, Vertrauensregeln und übrige Einstellungen |
| Separat organisieren | Projektdateien, Programme, Modelle, aktive Aufgaben, externe Werkzeuge und Geräte |

Wechsel verändert keine Chattexte und keine eingebetteten Befehle. Bereits enthaltene Passwörter, vertrauliche Ausgaben oder private Anhänge können deshalb mit einem Verlauf übertragen werden. Persönliche Skills und Anweisungen nur aus einer vertrauenswürdigen Quelle übernehmen. Für Anmelde- und Konfigurationsdaten gelten die Hinweise zu [Codex-Anmeldungen](https://developers.openai.com/codex/auth/) und zur [Codex-Konfiguration](https://developers.openai.com/codex/config-reference/).

## Beispiel für gemeinsame Projekte

Ein Windows-Laufwerk ist unter Ubuntu als `/media/daten` eingebunden. Wähle im ersten Fenster unter Windows `E:\` und unter Ubuntu `/media/daten`. Wechsel legt darin selbst `Wechsel-Daten` an. Der Ordner für Projekte kann direkt daneben liegen.

| Windows | Ubuntu |
| --- | --- |
| `E:\Projekte\Beispiel` | `/media/daten/Projekte/Beispiel` |
| `E:\Wechsel-Daten` | `/media/daten/Wechsel-Daten` |

Der Benutzerordner wird relativ zum jeweiligen Benutzerordner übersetzt. Daten unter „Dokumente“ müssen auf dem anderen System separat vorhanden sein. Für Projekte ausserhalb beider Wurzeln lässt sich beim Einrichten je ein zusätzlicher Projektordner zuordnen. Wähle dieses Feld entweder auf beiden Seiten oder auf keiner. Fehlt eine Zuordnung, bricht die Übernahme ab. Lege keine Projekte in `Wechsel-Daten` ab.

## Sicherheit und Sicherungen

Der gemeinsame Ordner enthält mit [AES-GCM aus der Bibliothek cryptography](https://cryptography.io/en/latest/hazmat/primitives/aead/) verschlüsselte Blöcke und Verzeichnisse. Unveränderte Blöcke werden wiederverwendet. Die gemeinsame Ablage behält auch die vorige Generation. Dateigrössen, Anzahl der Blöcke und Änderungszeiten sind erkennbar. Die App selbst enthält keine Telemetrie und fordert keine Netzwerkverbindung an.

Die lokale Verbindung enthält den Code im Klartext. Wer ihn und die Ablage besitzt, kann die Chats lesen und Daten in der Ablage ändern. Verwende nur deine eigenen Geräte, schütze die Benutzerkonten und sichere den Code getrennt. Nutze den Ordner der App und die persönlichen Sicherungen ausschliesslich lokal.

| Inhalt | Ort |
| --- | --- |
| Profil | `~/.codex` im jeweiligen Benutzerordner |
| App-Daten unter Windows | `%LOCALAPPDATA%\WechselApp` |
| App-Daten unter Ubuntu | `~/.local/state/wechsel-app` |
| Privater Code | `verbindung.json` in den App-Daten |
| Sicherung vor einem Import | `Sicherung-…/vorher` in den App-Daten |
| Übertragungsstand | `Wechsel-Daten` im ausgewählten gemeinsamen Ordner |

Die lokalen Sicherungen enthalten die zuvor ausgetauschten Ordner und Dateien. Sie sind keine vollständigen Sicherungen des Benutzerkontos. Sie können auch lokale Einstellungen enthalten und sind nicht durch die Verschlüsselung des gemeinsamen Ordners geschützt. Öffne keine SQLite-Datei direkt im gemeinsamen Ordner. Die App prüft Datenbanken und schreibt Pfade in Arbeitskopien um. Bei bereits bekannten Chats übernimmt sie vorhandene lokale Berechtigungsfelder. Bei erkannten Feldern werden neu importierte Chats zunächst auf Lesezugriff und Bestätigung auf Anfrage gesetzt. Prüfe die Berechtigungen vor dem ersten Auftrag in Codex.

## Wenn der Abgleich anhält

| Meldung oder Ursache | Vorgehen |
| --- | --- |
| Codex ist geöffnet | ChatGPT über das Symbol bei der Uhr ganz beenden. Auch CLI und Editoren mit Codex schliessen. |
| Speicherung auf dem anderen System offen | Zum zuletzt verwendeten System zurückkehren, Codex beenden und dort „Jetzt abgleichen“ wählen. |
| Fehlender Datenträger | Den ursprünglichen Ordner unter demselben Pfad wieder bereitstellen. |
| Fehler beim Entschlüsseln | Code und Ordner prüfen. Beide Profile sichern. Die Ablage nicht überschreiben. |
| Unterbrochene Übernahme | Codex geschlossen lassen. „Reparieren“ stellt den Zustand vor dem unterbrochenen Import wieder her. Danach erneut abgleichen. |
| Beide Seiten verändert | Beide Profile und die Ablage separat sichern. Es gibt keine automatische Zusammenführung und keinen Knopf zum Erzwingen des Überschreibens. |
| Abweichendes Schema, gelöschter Chat oder fehlende Datei | Die App stoppt vorsorglich. Vor einer neuen Einrichtung beide Profile separat sichern und die Ursache klären. Gelöschte Chats werden nicht automatisch auf der Gegenseite gelöscht. |

Um die Automatik zu beenden, entferne auf beiden Systemen das Häkchen für den Anmeldestart, schliesse die App nach dem letzten Abgleich und behalte die persönlichen Sicherungen. Ein Programmupdate ersetzt ausschliesslich die entpackte Anwendung. Vor einem Pfadwechsel den Autostart am bisherigen Ort deaktivieren.

## Kompatibilität und Testumfang

Diese Version ist auf die Struktur von Codex 0.179.0 mit `state_5.sqlite` und dem üblichen Profilpfad ausgelegt. Abweichendes SQLite-Verzeichnis, aktive Remote-Kopplung, symbolische Links in übertragenen Daten, unauflösbare Pfade und unbekannte Versionen der überwachten Datenbanken können die Übernahme verhindern. Die Prüfung kann nicht jede künftige Änderung erkennen. Nach Codex-Updates beide Seiten zuerst mit Kopien testen.

Die Tests verwenden künstliche Daten. Unter Windows 11 liefen 26 Tests, zwei Linux-spezifische Prüfungen wurden ausgelassen. Alle 28 liefen in Ubuntu 24.04 unter WSL. Ein zusätzlicher Durchlauf übertrug Testdaten zwischen beiden Laufzeiten hin und zurück. Die Startprogramme bestanden den integrierten Selbsttest. Die Ubuntu-Oberfläche wurde auf einem virtuellen Bildschirm geprüft. Ein vollständiger Dual-Boot-Wechsel und ein echtes Codex-Profil mit dieser eigenständigen Beta wurden nicht getestet. Die Programme sind nicht digital signiert.


## Nutzung

Wechsel ist zur eigenen Nutzung freigegeben. Die [Nutzungsbedingungen](NUTZUNG.md) und die Hinweise der mitgelieferten Komponenten liegen jedem Download bei. Bitte teile den Link zum GitHub-Projekt. Veröffentliche keinen Kopplungscode, keine Profildaten und keine Auszüge aus privaten Chats.
