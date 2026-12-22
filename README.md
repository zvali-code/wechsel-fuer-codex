# Wechsel für Codex

**Lokale Codex-Chats zwischen Windows und Ubuntu mitnehmen.** Auf beiden Systemen arbeitest du mit deinem eigenen Konto. Ein gemeinsamer Datenträger genügt für die Übergabe. Die App benötigt keinen zusätzlichen Server.

> **Beta 0.1.0** · Unabhängiges Community-Projekt · Oberfläche auf Deutsch
>
> Sichere vor dem Einrichten beide lokalen Profile. Das zweite System darf noch keine eigenen Codex-Chats enthalten. Getrennte Verläufe lassen sich nicht zusammenführen.

## Downloads

| System | Programm | Start |
| --- | --- | --- |
| Windows 11 · x64 | [Windows-ZIP herunterladen](https://github.com/wrz8vvws9h-a11y/wechsel-fuer-codex/releases/download/v0.1.0/Wechsel-0.1.0-Windows-x64.zip) | Entpacken und **Wechsel.exe** öffnen |
| Ubuntu 24.04 · x64 | [Ubuntu-Archiv herunterladen](https://github.com/wrz8vvws9h-a11y/wechsel-fuer-codex/releases/download/v0.1.0/Wechsel-0.1.0-Ubuntu-x64.tar.gz) | Lokal entpacken und **Wechsel** starten |

[Kurzanleitung](START.txt) · [Ausführliche Anleitung](ANLEITUNG.md) · [SHA-256-Prüfsummen](SHA256SUMS.txt) · [Nutzung](NUTZUNG.md)

Beide Pakete enthalten die benötigte Python-Laufzeit. Die Programme sind nicht signiert. Verwende die Downloads oben. Die von GitHub erzeugten Quellarchive enthalten nur die Dokumentation.

![Startfenster von Wechsel mit den Optionen Ablage einrichten und Mit Code verbinden](Vorschau.png)

## So funktioniert der Wechsel

1. **Auf dem System mit deinen Chats** ChatGPT, Codex und zugehörige Editoren beenden. „Ablage einrichten“ wählen, einen gemeinsamen Ordner angeben und den Kopplungscode separat aufbewahren.
2. **Auf dem zweiten System** denselben Ordner einbinden, „Mit Code verbinden“ wählen und den Code eingeben. Erst nach der grünen Bestätigung Codex öffnen.
3. **Im Alltag** Wechsel beim Anmelden starten und geöffnet oder minimiert lassen. Vor jedem Systemwechsel ChatGPT ganz beenden und „Wechsel möglich“ abwarten.

Die App verschlüsselt die gemeinsame Ablage, behält vor einer Übernahme eine lokale Sicherung und stoppt bei widersprüchlichen Änderungen. Projektpfade werden zugeordnet. Die Projektdateien selbst müssen separat auf beiden Systemen verfügbar sein.

## Grenzen der Beta

Ausgelegt auf die Profilstruktur von Codex 0.179.0. Die Tests verwenden künstliche Profile. Ein echter Dual-Boot-Wechsel mit dieser Version steht noch aus. Verwende nur eigene, vertrauenswürdige Systeme und lasse keine zweite Profilautomatik parallel laufen.

## Rückmeldungen und Datenschutz

Für einen Fehlerbericht genügen Betriebssystem, Codex-Version, der letzte Schritt und eine bereinigte Fehlermeldung. Poste bitte keine Chats, Screenshots mit privaten Inhalten, Anmeldeinformationen, Kopplungscodes oder Profilordner.

Das Programm ist [zur eigenen Nutzung](NUTZUNG.md) freigegeben. Der Quellcode der App bleibt privat.
